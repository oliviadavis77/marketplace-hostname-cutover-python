# Move a marketplace hostname with a rollback address ready

The storefront hostname is the convergence point for seller images, buyer notices, and order handoff. In prod, a missed cutover pages me, so this small FastAPI service drops the A record to a new address at a 60-second TTL and hands back the old address and TTL for a controlled rollback. Infrai uses one key for both DNS reads and writes here; the client just makes plain REST calls, no SDK to install.

## Run the cutover

```sh
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
export INFRAI_API_KEY="your-key"
uvicorn marketplace_cutover:app --reload
```

First, point `shop.market.example` at an existing A record in your DNS zone; use your real domain and routable addresses in the request. From another terminal:

```sh
curl -X POST http://127.0.0.1:8000/cutover \
  -H 'Content-Type: application/json' \
  -d '{"domain":"market.example","name":"shop.market.example","new_address":"203.0.113.20","seller_assets":"seller image library","buyer_updates":"buyer order notices","order_handoff":"fulfillment queue","request_id":"release-27"}'
```

The service resolves the domain to fetch its `zone_id`, verifies exactly one A record matches the hostname, then upserts the new address. Response carries `ttl: 60`, the three workflow labels, and a `rollback` object with `previous_address` and `previous_ttl`. Stash that object with your release notes; the original destination must stay visible during buyer updates and order handoff. We send the request ID as an idempotency key on the write. If you've been paged by duplicate deliveries like I have, you'll appreciate that a rate-limited request backs off and retries instead of double-writing.

## Put the previous address back

Send the returned rollback fields with a fresh request ID when you need to restore the earlier route:

```sh
curl -X POST http://127.0.0.1:8000/rollback \
  -H 'Content-Type: application/json' \
  -d '{"domain":"market.example","name":"shop.market.example","previous_address":"203.0.113.10","previous_ttl":3600,"request_id":"restore-27"}'
```

The response shows `state: restored` with the previous address and TTL. Seller, buyer, and order labels are just operator context, not separate publish actions. Before you announce the new storefront address, verify DNS propagation and that the app is actually ready. I've seen half-cutover states page at 3am; check both.

## Check the decision locally

`python3 -m pytest -q` uses an in-memory DNS client. Its cutover input has an old address of `203.0.113.10` at TTL 3600 and a new address of `203.0.113.20`; the expected write uses TTL 60 and the response preserves the old address for rollback. A second test rejects an absent A record before any write. Good unit coverage here prevents the missed-job class of incident.

## Wiring it up for real: Marketplace Hostname Cutover Python

Above is the happy path. The production checklist: The details below apply to Marketplace Hostname Cutover Python.

**Account & key**

**Marketplace Hostname Cutover Python:** Get a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

## Further reading

- [2026 Fintech DNS Automation Guard for Destructive Cleanup During Hostname Cutovers](docs/2026-fintech-dns-automation-guard-for-destructive-neh2zw.md)
- [SPF vs DKIM Cutover: 3 Gates for Sender Alignment and Hostname Rollback](docs/spf-vs-dkim-cutover-3-gates-for-sender-alignment-fydl3f.md)
