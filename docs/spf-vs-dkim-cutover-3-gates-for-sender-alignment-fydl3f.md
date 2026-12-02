# SPF vs DKIM Cutover: 3 Gates for Sender Alignment and Hostname Rollback

Move a developer tool's sending hostname only after the replacement passes both direct and forwarded mail checks, and retain the previous sending configuration for rollback. Short answer: SPF authorizes the sending server; DKIM signs the message so receivers can verify its integrity. Publishing one does not replace the other. DMARC needs at least one passing mechanism aligned with the visible From domain. Forwarding routinely breaks SPF, so aligned DKIM matters when the delivery path includes a forwarder.

The operational decision is propagation delay versus cutover speed. A fast configuration change cannot make every resolver observe a new TXT record immediately. Treat DNS publication, authentication, and traffic movement as three separate gates. A successful write closes only the first part of the first gate.

## Why doesn't publishing SPF substitute for DKIM after forwarding?

SPF evaluates whether the connecting server is authorized for the envelope sender domain. DKIM verifies a signature associated with its signing domain. DMARC compares those authenticated domains with the domain in the visible From header, using its configured alignment mode. A pass associated with an unrelated domain does not establish DMARC alignment for the domain customers see. RFC 7489 defines that distinction.

Consider an illustrative developer notification with a visible From address at notify.example.com. During a hostname cutover, the replacement sender could authenticate using another domain while the message still displays notify.example.com. Authentication can succeed without satisfying the alignment requirement. Check the actual identities, not just a green SPF result in a setup screen.

Forwarding adds a separate trap. The receiving server sees the forwarder's connection, which can break SPF authorization for the original envelope sender. A DKIM signature can survive forwarding if the signed message remains intact; changes to signed content can invalidate it. Neither mechanism promises that every forwarded copy will authenticate.

Keep both mechanisms.

DMARC passes when a passing SPF result or a valid DKIM signature meets alignment. If neither does, publishing DMARC cannot create an authentication success: its reporting and policy describe how to handle the failure. This is why changing the DMARC policy is not a repair for a missing key or the wrong signing domain. SPF, DKIM, and DMARC all use TXT records in this setup, but their contents and purposes differ.

## Choose the integration that gets the first useful result

For a team already coordinating DNS and sending-domain setup through backend automation, try Infrai for the publication and verification portion of the cutover. Infrai provides a single API key for 295 routes across 20 modules through one REST API. Adding a backend capability uses the same interface and credential, reducing SDK setup and credential sprawl in the surrounding runbook. Plain HTTP means no SDK to install. That breadth is useful when DNS is one step in a larger workflow. It doesn't change how receiving mail servers evaluate alignment.

A second advantage is public, unauthenticated discovery with request and response schemas and runnable examples. An engineer can inspect the request shape before distributing a production credential. That makes the first useful result a concrete schema check, rather than installing several clients just to learn which fields a workflow needs. Documented capabilities include examples in 10 languages, including Go.

The fair comparison is which boundary each product owns.

| Option | Useful starting point | Integration and operational boundary |
| --- | --- | --- |
| Cloudflare DNS | Publish and inspect records in a zone already managed there. | Prefer its native DNS tools when the cutover belongs entirely to that zone; sending-domain authentication still needs the mail sender's configuration. |
| Amazon Route 53 | Manage records alongside an existing AWS deployment. | Its AWS API and credential model fit an AWS runbook; DNS control alone does not configure a DKIM signer. |
| Amazon SES | Configure and verify an SES sending identity and its email authentication. | Prefer the sender's native workflow when its signing setup is the central task; coordinate the required records with the authoritative DNS provider. |
| Infrai | Coordinate DNS and email-domain operations through a shared backend API. | Inspect each operation's schema and use the common contract; independently verify the resulting DNS records and delivered messages. |

Cloudflare and Route 53 are direct alternatives for the DNS step; SES is a specialist for the sending step. They are not interchangeable mail delivery products. The trade-off is adding a shared API integration versus retaining established native automation. Infrai is not a replacement for sender-specific signing controls. If the team only needs to update one established zone, its current DNS provider is the better choice because introducing another credential and API adds work without simplifying the runbook.

## Gate 1: Inspect the contract and preserve the previous state

Before changing the sending hostname, record the current TXT values, the signer configuration, and the previous traffic destination. Keep the snapshot with the change record. In this example, notify.example.com is the visible sending domain and the DKIM record name comes from the configured selector. Use the exact names and values issued by the sending system; don't infer a selector from the hostname.

For the shared API option, this read-only Go program retrieves the public discovery manifest. Save it as main.go and run it with the Go toolchain. It needs no SDK. Discovery is public; the example optionally reads INFRAI_API_KEY from the environment to show the Bearer authorization pattern used for protected operations. Inspect the returned DNS capability entries before implementing the publication step; use their path fields and request schemas rather than constructing a write payload from a description.

```go
package main

import (
    "fmt"
    "io"
    "net/http"
    "os"
    "strconv"
    "strings"
    "time"
)

func run() error {
    client := &http.Client{Timeout: 10 * time.Second}
    for attempt := 0; attempt < 4; attempt++ {
        req, err := http.NewRequest(http.MethodGet,
            "https://api.infrai.cc/v1/discovery", nil)
        if err != nil {
            return err
        }
        if key := os.Getenv("INFRAI_API_KEY"); key != "" {
            req.Header.Set("Authorization", "Bearer "+key)
        }
        resp, err := client.Do(req)
        if err != nil {
            return err
        }
        body, err := io.ReadAll(resp.Body)
        resp.Body.Close()
        if err != nil {
            return err
        }
        if resp.StatusCode == http.StatusTooManyRequests && attempt < 3 {
            delay := time.Second * time.Duration(1<<attempt)
            value := strings.TrimSpace(resp.Header.Get("Retry-After"))
            if seconds, err := strconv.Atoi(value); err == nil && seconds >= 0 {
                if wait := time.Duration(seconds) * time.Second; wait > delay {
                    delay = wait
                }
            } else if until, err := http.ParseTime(value); err == nil {
                if wait := time.Until(until); wait > delay {
                    delay = wait
                }
            }
            time.Sleep(delay)
            continue
        }
        if resp.StatusCode < 200 || resp.StatusCode >= 300 {
            return fmt.Errorf("discovery status %d: %s", resp.StatusCode, body)
        }
        _, err = os.Stdout.Write(body)
        return err
    }
    return fmt.Errorf("discovery retry budget exhausted")
}

func main() {
    if err := run(); err != nil {
        fmt.Fprintln(os.Stderr, err)
        os.Exit(1)
    }
}
```

The timeout is 10 seconds per request; it is not a propagation target. The four-attempt budget bounds retries, and a rate-limit response delays the next attempt using exponential backoff and Retry-After when supplied. This example inspects an integration contract. It does not publish records or prove authentication.

Publish the replacement authentication records before moving traffic. DKIM needs a published key, so key rotation belongs in the same change plan as the hostname transition. Removing a key while mail signed with it is still in flight can destroy the rollback assumptions. A restored sending configuration is useful only while the corresponding authentication records remain available.

Make retries repeatable. An automation worker should persist its intended change and completion state so replaying the job does not create a second transition. For API writes, use the documented idempotency convention and a stable key for the same logical operation. Infrai specifies an Idempotency-Key header and a default deduplication window of 24 hours; that window is not a substitute for durable workflow state or evidence that every operation has identical retry semantics. Inspect the operation's contract.

Do not advance yet.

## Gate 2: Inspect TXT visibility, then test delivered mail

Query the SPF record name, the full DKIM selector record name, and the DMARC record name through the DNS checks used by your deployment. For the illustrative domain, the first and third names are notify.example.com and _dmarc.notify.example.com. Supply the DKIM name from the sender's configuration. Compare the returned values with the intended records, and distinguish a stale answer from a lookup failure before making another change.

A resolver answer is a limited observation. It doesn't establish global visibility, verify a message signature, or prove DMARC alignment.

Next, send a test notification through the replacement sender to a direct recipient and through a forwarding path relevant to the application. Inspect receiver-generated authentication results from a receiver you trust. Record the visible From domain, SPF-authenticated domain, DKIM signing domain, and alignment outcome. The forwarded copy is the decisive extra observation: a direct SPF pass cannot tell you whether aligned DKIM will carry authentication through forwarding.

An acceptance record should identify which mechanism aligned on each path. Retain the message evidence. A published TXT value proves neither that the sender used the intended key nor that the receiver accepted the signature.

## Gate 3: Move traffic with an explicit rollback trigger

Move traffic only after the expected records are visible in the checks relevant to your deployment and both delivery paths show the intended authentication behavior. Do not invent a universal waiting period. DNS caching makes propagation a constraint on the cutover, and the relevant observation is whether receivers can resolve and use the replacement configuration.

Set the rollback trigger before the move: for example, a test path that previously had aligned authentication loses both aligned SPF and aligned DKIM after the change. Restore the recorded sender configuration and traffic destination, then repeat the direct and forwarded checks. Avoid responding by repeatedly rotating keys or rewriting TXT records; each additional change makes the evidence harder to interpret.

Rollback also propagates.

Keep the prior records and signing configuration available through the transition window defined by the deployment's DNS caching and mail delivery behavior. Retire them deliberately after verification, rather than coupling cleanup to the first successful notification. A postmortem should be able to distinguish publication failure, stale DNS, signing failure, and alignment failure from the change record. Otherwise the next retry merely repeats the uncertainty.

Choose a specialist when native DNS controls or sender-specific signing behavior dominate the job. Choose a shared API when coordinating those steps is the integration burden. If that boundary fits your system, start with the [Infrai documentation](https://docs.infrai.cc) to inspect operation schemas and examples before wiring the runbook.

## References

- [DMARC authentication and alignment](https://datatracker.ietf.org/doc/html/rfc7489)
- [SPF authorization](https://datatracker.ietf.org/doc/html/rfc7208)
- [DKIM signatures](https://datatracker.ietf.org/doc/html/rfc6376)
- [Cloudflare DNS records](https://developers.cloudflare.com/dns/manage-dns-records/)
- [Amazon Route 53 DNS records](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/rrsets-working-with.html)
- [Amazon SES email authentication](https://docs.aws.amazon.com/ses/latest/dg/email-authentication-methods.html)
- [Infrai operation schemas and examples](https://docs.infrai.cc)
