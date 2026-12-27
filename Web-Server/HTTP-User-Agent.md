# HTTP — User-agent | Root-Me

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
| Challenge | [HTTP - User-agent](https://www.root-me.org/en/Challenges/Web-Server/HTTP-User-agent#validation_challenge) |
| Challenge author | g0uZ |
| Points | 10 |
| Date | 27 December 2026 |
| Tools | Web browser, Burp Suite Professional, Proxy |
| Weakness | Authentication decisions based on client-controlled metadata |
| CWE | [CWE-290: Authentication Bypass by Spoofing](https://cwe.mitre.org/data/definitions/290.html) |
| Result | Challenge solved; validation confirmed |

## 1. Initial observations

The initial page does not display a conventional login form. Instead, it reports that the current browser has the wrong user-agent and is not the expected administrator browser.

![Initial browser response](images/http-user-agent-01-rejected.png)

*Figure 1 — The original browser request is rejected by the application's user-agent check.*

This message provided a useful clue about the application's access decision. It suggested that the server was distinguishing clients according to information supplied in an HTTP request, rather than verifying a conventional authenticated user identity.

## 2. Understanding the User-Agent header

The HTTP `User-Agent` header normally describes the software making a request. Servers can use this information to understand client capabilities, provide compatible content or record analytics.

A user-agent string might represent a browser, HTTP library, operating system or other client software. It is metadata supplied by the client rather than an authenticated assertion of identity. An application should not assume that a request was made by a trusted administrator simply because a particular product name appears in that string.

## 3. HTTP request analysis

I inspected the browser request in Burp Suite's Proxy. The captured exchange uses the GET method and contains ordinary HTTP headers, including the application-specific user-agent value shown in the evidence.

![Captured HTTP request](images/http-user-agent-02-request.png)

*Figure 2 — The captured request in Burp Suite, including the user-agent field being evaluated by the lab.*

The following excerpt describes the request structure. Nonessential headers are omitted for readability, while the exact recorded user-agent is visible in Figure 2.

```http
GET /web-serveur/ch2/ HTTP/1.1
Host: challenge01.root-me.org
User-Agent: [captured lab value]
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8
Accept-Language: en-US,en;q=0.9
Accept-Encoding: gzip, deflate, br
Connection: keep-alive
Upgrade-Insecure-Requests: 1
```

| Request component | Purpose |
| --- | --- |
| GET /web-serveur/ch2/ | Identifies the application resource being requested. |
| Host | Specifies the server and virtual host to which the request belongs. |
| User-Agent | Identifies the claimed client software. This is the security-relevant field in the lab. |
| Accept | Lists the media types the client can receive. |
| Accept-Language | Indicates the client's language preferences. |
| Accept-Encoding | Lists supported response compression encodings. |
| Connection | Relates to HTTP connection reuse. |
| Upgrade-Insecure-Requests | Expresses the client's preference for secure navigation where supported. |

The Inspector in the capture shows no request cookies, body parameters or query parameters. The supplied evidence therefore points to the user-agent header and the application's handling of it, rather than a submitted password or an authenticated session.

## 4. Result and evidence

The subsequent browser response displays a welcome message and the challenge password. It no longer shows the original wrong-user-agent error.

![Successful response](images/http-user-agent-03-success.png)

*Figure 3 — The application accepts the recorded request; only the challenge password is concealed.*

The comparison establishes that the application's behavior changed between the two observed requests. The second response contains the restricted challenge data. No raw HTTP response status or response headers were supplied, so I have not assigned an unverified status code to this exchange.

![Root-Me validation](images/http-user-agent-04-validation.png)

*Figure 4 — Root-Me's validation screen confirms that the challenge points were awarded.*

**Challenge status: solved by Maloy Roy Orko.** The validation password is not published.

## 5. Technical analysis

The core weakness is relying on a client-controlled header as evidence of administrator identity. This can be classified as **authentication bypass by spoofing (CWE-290)**.

A secure authentication mechanism must establish identity through information that the server can independently verify. A user-agent value has no cryptographic proof of its origin, is not a user credential and does not establish permission to access protected data.

| Security stage | Correct responsibility | Observation in the lab |
| --- | --- | --- |
| Client identification | Identify software characteristics for compatibility or logging. | The application inspects the claimed browser identity. |
| Authentication | Verify the identity of the requester using trusted credentials. | The recorded access decision depends on untrusted client metadata. |
| Authorization | Confirm that the verified requester has permission to access the resource. | The final response exposes the challenge password without a displayed login requirement. |

The precise server-side implementation is not available in the screenshots. The conclusion is based on the initial rejection, the captured request and the successful browser response rather than an assumption about the application's source code.

## 6. Potential real-world impact

If a production application uses client-supplied metadata as the sole means of verifying trusted users, its authentication and access-control policy can become unreliable. Protected information may be returned to an unverified caller, depending on the application and its permissions.

In this lab, the demonstrated impact is disclosure of the challenge password. The evidence does not establish access to any production account, database or unrelated system.

## 7. Remediation and verification

- Never use the User-Agent value as the sole authentication factor or as proof of an administrator role.
- Require secure authentication using server-validated credentials, sessions or appropriate cryptographically verified tokens.
- Enforce authorization for protected resources on the server, independent of client-supplied metadata.
- Treat user-agent strings as untrusted input for logging or compatibility purposes.
- Restrict administrative functions using appropriate identity, role and network controls as defense in depth.
- Verify that anonymous and low-privilege requests remain denied regardless of their advertised client software, while legitimately authorized users retain their intended access.

## 8. What I learned

This challenge demonstrates why identification and authentication must be treated as different concepts. A browser can describe itself with an HTTP header, but that description is not proof that the requester owns an administrator account.

The most important evidence in this case is the original rejection, the captured request and the final success response. In a VAPT report, I would use those observations to document the missing trust boundary and the server-side controls required to fix it.

## References

- [Root-Me — HTTP User-agent](https://www.root-me.org/en/Challenges/Web-Server/HTTP-User-agent#validation_challenge)
- [IETF RFC 9110 — HTTP Semantics, User-Agent](https://www.rfc-editor.org/rfc/rfc9110.html#name-user-agent)
- [MITRE — CWE-290: Authentication Bypass by Spoofing](https://cwe.mitre.org/data/definitions/290.html)
- [Root-Me — Guidance for writing solutions](https://blog.root-me.org/posts/10_commandments_solution/)

Special thanks to g0uZ for creating the challenge and Root-Me for maintaining the platform.

**Solved by: Maloy Roy Orko**  
**Credit to: Maloy Roy Orko | [Web Security Insights](https://www.websecurityinsights.my.id/)**
