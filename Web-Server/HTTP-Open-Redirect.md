# HTTP — Open Redirect | Root-Me

<img src="images/wsi-logo.jpg" width="150" alt="Web Security Insights logo">

## Maloy Roy Orko

> [!NOTE]
> **Solved by: Maloy Roy Orko**  
> **Credit to: Maloy Roy Orko | [Web Security Insights](https://www.websecurityinsights.my.id/)**
>
> **Challenge solved and evidence collected by Maloy Roy Orko. Write-up prepared with AI assistance.**

| Challenge information | Details |
| --- | --- |
| Platform | Root-Me |
| Category | Web-Server |
| Challenge | [HTTP - Open redirect](https://www.root-me.org/en/Challenges/Web-Server/HTTP-Open-redirect) |
| Challenge author | Swissky |
| Points | 10 |
| Date | 27 December 2026 |
| Tools | Web browser, Burp Suite Professional, Repeater, hash lookup and analysis |
| Weakness | URL redirection to an untrusted destination |
| CWE | [CWE-601](https://cwe.mitre.org/data/definitions/601.html) |
| Result | Challenge solved and validation confirmed |

## 1. Initial observations

The challenge presents a simple page with three buttons leading to Facebook, Twitter and Slack. At first, the application appears to offer a fixed set of social-network destinations. The goal of the lab is to understand whether that apparent restriction is enforced by the application.

![Social Networks interface](images/http-redirect-01-social-networks.png)

*Figure 1 — The original challenge interface and its three permitted-looking destinations.*

I observed the normal Twitter navigation. The browser first displayed the challenge URL containing the selected destination and a second query parameter, then reached X.

![Initial redirect request in the browser](images/http-redirect-02-normal-navigation.png)

*Figure 2 — The challenge URL during normal navigation.*

![Expected external destination](images/http-redirect-03-normal-destination.png)

*Figure 3 — The normal external destination, X.*

The second parameter was particularly interesting. The application was not simply passing a destination directly to the browser; there appeared to be an additional check associated with the requested URL.

## 2. HTTP request analysis

The captured application links use two query-string parameters: `url` and `h`. The former contains the requested destination, and the latter is a 32-character hexadecimal value.

Here is an abbreviated version of the actual unsuccessful request from my notes. The relevant request line and headers are preserved; routine browser headers are omitted for readability.

```http
GET /web-serveur/ch52/?url=https://evil.com&h=be8b09f7f1f66235a9c91986952483f0 HTTP/1.1
Host: challenge01.root-me.org
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8
Accept-Language: en-US,en;q=0.9
Accept-Encoding: gzip, deflate, br
Connection: keep-alive
Referer: http://challenge01.root-me.org/web-serveur/ch52/
Upgrade-Insecure-Requests: 1
```

| Component | Role in this transaction |
| --- | --- |
| GET request line | Identifies the resource and carries the query parameters in the URL. |
| url | Represents the requested redirect destination. |
| h | Carries a digest associated with the destination. |
| Host | Identifies the original HTTP server receiving the request, not the external destination. |
| Referer | Indicates the page from which the browser initiated the navigation. It is not authorization proof. |
| Accept / Accept-Encoding | Describe the response formats and encodings supported by the client. |
| Connection | Controls connection reuse; unrelated to destination authorization. |

The critical inputs are the two query parameters, not transport or browser-preference headers. In particular, the Host header does not change just because the query string contains a different destination.

### Response to the rejected request

```http
HTTP/1.1 200 OK
Server: nginx
Date: Sun, 27 Dec 2026 10:04:34 GMT
Content-Type: text/html; charset=UTF-8
Connection: keep-alive
Vary: Accept-Encoding
Content-Length: 1208

<p id='error'>Incorrect hash!</p>
<h1>Social Networks</h1>
```

![Rejected request and response in Repeater](images/http-redirect-04-incorrect-hash.png)

*Figure 4 — The supplied request is rejected with an Incorrect hash message.*

This response is an important negative result. Although the server returned HTTP 200, the application did not accept the requested navigation. The status code describes delivery of the HTML page; the response body describes the application-level decision.

## 3. Examining the hash check

I examined the publicly visible URL-and-digest pairs, then compared the first digest against the known Facebook destination. The recorded lookup returned the following association:

| Public link | Observed digest |
| --- | --- |
| https://facebook.com | `a023cfbf5f1c39bdf8407f28b60cd134` |

![Public link digest lookup](images/http-redirect-05-hash-lookup.png)

*Figure 5 — The captured lookup identifies a known URL corresponding to its digest.*

A 32-digit hexadecimal output is consistent with an MD5 digest. The known URL/digest association and subsequent recorded results support the conclusion that the application's check uses an ordinary unkeyed MD5 digest of its URL.

It is important to distinguish a hash lookup from decryption. Hash functions are one-way transformations; the lookup matched a known input and output rather than decrypting an encrypted value. There is no evidence in the captures of a secret key or authenticated signature.

A second mismatched URL and digest also produced the same visible error page.

![Second rejected observation](images/http-redirect-06-second-rejection.png)

*Figure 6 — A different mismatch is rejected by the application's hash check.*

The hash-analysis capture below documents the digest investigation that preceded the successful result.

![Digest analysis](images/http-redirect-07-digest-analysis.png)

*Figure 7 — The recorded hash analysis for the exercise's non-listed destination.*

The key security distinction is that the digest can establish consistency between the supplied URL and digest, but it cannot establish whether that destination was authorized by the application. With a public, unkeyed checksum, the expected digest is not proof of an approval decision.

## 4. Result and evidence

After the hash investigation, the application returned a challenge success message containing the validation flag. The recorded browser address contains a destination outside the three shown on the original Social Networks page.

![Challenge success response](images/http-redirect-08-success.png)

*Figure 8 — The success message for the non-listed destination. Only the exact flag is concealed.*

The original browser screenshot also shows that the external navigation was being initiated. No successful response headers containing a Location field were supplied, so I cannot establish the precise redirect mechanism or status code from this screenshot alone. The supplied evidence demonstrates the challenge's acceptance of a non-listed destination and the successful validation result.

![Challenge validation confirmation](images/http-redirect-09-validation.png)

*Figure 9 — Root-Me's validation page confirms the challenge points had already been awarded.*

**Challenge status: solved by Maloy Roy Orko.** The validation flag is not published.

## 5. Technical analysis

The core weakness is **URL redirection to an untrusted site (CWE-601)**. The application appears to expose a destination restricted by a digest check, but that check does not enforce the destination policy.

There are two separate security properties:

| Property | Interpretation in this exercise |
| --- | --- |
| Consistency | The URL and its digest correspond to each other. |
| Authorization | The application's redirect policy explicitly permits the destination. |

The observed design appears to verify the first property while failing to enforce the second. A plain hash algorithm, whether MD5 or a stronger modern unkeyed hash, cannot prove that a server approved a value. In addition, MD5 is unsuitable for modern cryptographic integrity applications that require collision resistance. The issue here does not require finding a hash collision: it concerns the absence of a trustworthy destination-authorization decision.

This is also different from server-side request forgery. The evidence concerns a browser being directed toward an external location, not the application server retrieving the external content on behalf of the user.

## 6. Potential real-world impact

An unvalidated redirect can expose users to untrusted external content when they initially follow a link that appears to belong to a legitimate application. In some contexts, unsafe redirects can also undermine carefully designed authentication or navigation flows.

The actual risk depends on the affected application's role, user expectations, and the sensitive flows that rely on the redirect. This lab only demonstrates acceptance of a non-listed destination and challenge completion. No real-user credentials, tokens or production systems are involved in the evidence.

## 7. Remediation and verification

- Avoid accepting arbitrary redirect URLs wherever the application only needs a predefined set of destinations.
- Use server-maintained destination identifiers mapped to approved URLs.
- Where external URLs are genuinely required, parse and normalize them using a well-tested URL parser and enforce a strict allowlist of approved schemes, hosts and ports.
- Reject ambiguous or malformed URLs and fail closed when a destination does not match the policy.
- Do not use an unkeyed digest as authorization. If authenticated redirect tokens are required, use a properly verified, server-issued keyed integrity mechanism bound to an already approved destination and expiration policy.
- Consider displaying an interstitial warning for permitted external navigation where appropriate.
- Add regression tests to verify valid navigation and to confirm that unexpected destinations are rejected independently of other request parameters.

## 8. What I learned

The most useful lesson from this challenge is that a check can appear cryptographic without actually providing the security property the application needs.

The initial error message suggested that the redirect was protected. Examining the existing URL-and-digest relationship helped demonstrate the difference between checking that two supplied values agree and verifying that the application has authorized the destination. Keeping the failed requests and the final validation screenshot makes that distinction clear in a professional assessment.

## References

- [Root-Me — HTTP Open Redirect](https://www.root-me.org/en/Challenges/Web-Server/HTTP-Open-redirect)
- [MITRE — CWE-601: URL Redirection to Untrusted Site](https://cwe.mitre.org/data/definitions/601.html)
- [OWASP — Unvalidated Redirects and Forwards Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Unvalidated_Redirects_and_Forwards_Cheat_Sheet.html)
- [Root-Me — Guidance for writing solutions](https://blog.root-me.org/posts/10_commandments_solution/)

Special thanks to Swissky for creating the challenge and Root-Me for maintaining this educational platform.

**Solved by: Maloy Roy Orko**  
**Credit to: Maloy Roy Orko | [Web Security Insights](https://www.websecurityinsights.my.id/)**
