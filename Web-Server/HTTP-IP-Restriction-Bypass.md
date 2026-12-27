# HTTP — IP Restriction Bypass | Root-Me

<img src="images/wsi-logo.jpg" width="150" alt="Web Security Insights logo">

## Maloy Roy Orko

> [!NOTE]
> **Credit to: Maloy Roy Orko | [Web Security Insights](https://www.websecurityinsights.my.id/)**
>
> **Challenge solved and evidence collected by Maloy Roy Orko. Write-up prepared with AI assistance.**

| Challenge information | Details |
| --- | --- |
| Platform | Root-Me |
| Category | Web-Server |
| Challenge | [HTTP - IP restriction bypass](https://www.root-me.org/en/Challenges/Web-Server/HTTP-IP-restriction-bypass#validation_challenge) |
| Application | Secured Intranet |
| Date | 27 December 2026 |
| Tools | Web browser, Burp Suite Professional, Repeater |
| Weakness | Reliance on an untrusted client IP for authentication |
| CWE | [CWE-291](https://cwe.mitre.org/data/definitions/291.html) |
| Result | Restricted intranet response received; validation flag recovered |

## 1. Initial observations

The challenge starts with an intranet login form. The page explains that the client's IP address does not belong to the LAN and that authentication is therefore required.

![Initial intranet page](images/http-ip-01-intranet-login.png)

*Figure 1 — The normal external-user experience. The original screenshot already conceals my IP address.*

The message establishes an apparent access policy: external clients must authenticate, while the application distinguishes clients associated with its internal network. It was therefore important to understand which information the application used to classify a request.

## 2. Understanding proxy headers and the trust boundary

A web application may sit behind reverse proxies or load balancers. In that architecture, the immediate network peer of the application can be a proxy rather than the original browser.

Forwarding metadata such as the HTTP `X-Forwarded-For` header is commonly used to preserve information about the original client. This information has security value only when it comes from a known, correctly configured intermediary. An arbitrary client can provide HTTP header values, so a value received in a header is not automatically authoritative.

There are two different concepts here:

| Network information | Meaning |
| --- | --- |
| Connection peer address | Address observed by the receiving network service. |
| Forwarded client address | Application-layer metadata passed through HTTP requests, which needs a verified proxy trust policy. |

The challenge involves the second type of information. The recorded requests alter HTTP metadata, not the source address of network packets. This distinction matters when identifying the root cause and recommending remediation.

## 3. Comparing the recorded requests

The Repeater captures show several unsuccessful attempts involving different client-address header names. In the first three captures, the application continued to classify the client as external and retained the login form.

![First unsuccessful comparison](images/http-ip-02-originating-ip.png)

*Figure 2 — The X-Originating-IP observation; the login restriction remains in effect.*

![Second unsuccessful comparison](images/http-ip-03-remote-ip.png)

*Figure 3 — The X-Remote-IP observation; the application still identifies the client as outside the LAN.*

![Third unsuccessful comparison](images/http-ip-04-remote-addr.png)

*Figure 4 — The X-Remote-Addr observation; the original access decision remains unchanged.*

These negative results are worth retaining. They establish that the earlier requests did not demonstrate access to the restricted content. A difference in a request by itself is not evidence that a protection mechanism has been bypassed.

The next capture contains a distinctive test marker reflected in the application's displayed IP information. Although the interface still denied LAN membership, the reflected marker demonstrated that the application was incorporating client-supplied forwarding metadata into its response.

![Forwarding metadata reflected in the response](images/http-ip-05-reflected-marker.png)

*Figure 5 — The application reflects the supplied marker as the reported IP, while retaining the login requirement.*

Reflection alone does not prove an authorization bypass. The access decision itself must be examined to determine whether the untrusted value has any security effect.

## 4. Result and evidence

The final recorded request received a different response: the login form was replaced by the intranet success message containing the validation password. The original HTTP capture reported 200 OK, and there were no request cookies or submitted login credentials in the shown request.

![Rendered intranet response](images/http-ip-06-success-rendered.png)

*Figure 6 — The restricted intranet response shown in Repeater's Render view; only the validation flag is concealed.*

![Raw intranet response](images/http-ip-07-success-raw.png)

*Figure 7 — The corresponding HTML response. The original challenge flag is covered.*

The important evidence is the change in application behavior. The earlier response required authentication, but the final response provided the restricted challenge data without showing an authenticated login. This establishes that the application's use of client-address information affected its access decision.

The exercise was completed within Root-Me's training environment. The validation password is omitted from this public write-up.

## 5. Technical analysis

The central weakness illustrated by this challenge is **authentication bypass through reliance on an untrusted IP address (CWE-291)**.

The problem is not that the application has an IP restriction or that a reverse proxy uses forwarding headers. Both are legitimate mechanisms when properly configured. The problem is that a security decision appears to depend on information that can be supplied by the client rather than established by a trusted network boundary.

| Security control | Expected behavior | Observed behavior |
| --- | --- | --- |
| Client IP determination | Derive the effective client address from trusted network or proxy context. | Client-supplied forwarding information is reflected in the application. |
| IP restriction | Apply the network policy to a verified address. | The captured responses show a change in the access decision. |
| Authentication | Independently verify the identity of callers requesting protected data. | The final recorded response contains restricted challenge information without submitted credentials. |

The captures support this explanation at the application behavior level. They do not expose the server-side source code, the exact reverse-proxy topology, or the full policy configuration. A professional security assessment should avoid inventing these internal details.

## 6. Potential real-world impact

In a production environment, a similar trust-boundary failure could expose internal pages that were assumed to be reachable only from trusted networks. The possible impact would depend on the data and operations available through the affected application.

The lab demonstrates access to a restricted response. It does not establish that other accounts, administrative functions, internal systems or production records were accessible. In a VAPT report, actual impact should be distinguished from hypothetical downstream effects.

## 7. Remediation and verification

- Require independent authentication and authorization for protected resources, even when network restrictions are also present.
- Configure explicit trusted reverse proxies and accept forwarded client-address information only from those intermediaries.
- At the trusted edge, discard or normalize untrusted inbound forwarding headers according to the deployment's proxy policy.
- Prevent direct internet access to application origins intended to be reachable only through the trusted proxy.
- Validate and normalize addresses consistently, including IPv4 and IPv6; use a fail-closed policy for malformed or ambiguous metadata.
- Enforce network restrictions at an appropriate firewall or gateway layer as an additional control, not as the sole proof of user identity.
- Maintain access logs that distinguish the connection peer from the verified client address.
- Add negative regression tests that compare requests from trusted and untrusted networks. Verify that client-controlled metadata cannot alter an authentication decision or cause restricted information to be disclosed.

## 8. What I learned

The most useful part of this challenge was comparing both failed and successful responses. An application may display an IP address from request metadata without proving that the address belongs to the requester. The security question is whether that untrusted information subsequently influences authentication or authorization.

For a professional assessment, I would document the original access policy, the recorded request and response differences, the demonstrated result, and the trust-boundary remediation. This produces a finding that is useful to the development and infrastructure teams rather than just a description of an interesting header.

## References

- [Root-Me — HTTP IP restriction bypass](https://www.root-me.org/en/Challenges/Web-Server/HTTP-IP-restriction-bypass#validation_challenge)
- [MITRE — CWE-291: Reliance on IP Address for Authentication](https://cwe.mitre.org/data/definitions/291.html)
- [MDN — X-Forwarded-For header and security considerations](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/X-Forwarded-For)
- [Root-Me — Guidance for writing solutions](https://blog.root-me.org/posts/10_commandments_solution/)

Thanks to Root-Me and the challenge creator for maintaining this educational environment.

**Credit to: Maloy Roy Orko | [Web Security Insights](https://www.websecurityinsights.my.id/)**
