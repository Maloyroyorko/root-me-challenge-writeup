# JWT — Introduction | Root-Me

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
| Challenge | [JWT - Introduction](https://www.root-me.org/en/Challenges/Web-Server/JWT-Introduction) |
| Date | 27 December 2026 |
| Tools | Burp Suite Professional, Repeater, JWT Editor |
| Weakness | Improper verification of JWT signatures |
| CWE | [CWE-347](https://cwe.mitre.org/data/definitions/347.html) |
| Result | Administrative response received; challenge flag recovered |

## 1. Initial observations

The challenge presents a login form with username and password fields, as well as an option to continue as a guest. For this exercise, the interesting part is how the application maintains a user's identity after a request reaches the server.

![Login form](images/jwt-introduction-01-login.png)

*Figure 1 — The application's login interface and guest login option.*

The HTTP evidence shows that the application carries a JSON Web Token in a cookie named `jwt`. A cookie is simply a way to transport data between the browser and server; its presence does not establish that the information inside it is trustworthy.

## 2. Understanding JWT structure

A JSON Web Token (JWT) is a compact format for communicating claims about a subject. It is commonly used to represent identity or authorization information. In a signed JWT using JWS compact serialization, the token contains three dot-separated segments:

| Segment | Purpose |
| --- | --- |
| Header | Metadata, including the algorithm identifier. |
| Payload | Claims, such as the subject or application-specific identity information. |
| Signature | Cryptographic integrity and authenticity protection for the encoded header and payload. |

The header and payload are typically Base64URL-encoded. Encoding makes the values convenient to transport; it is not encryption and does not make them confidential. A signature provides a means of detecting unauthorized changes, assuming the server uses an appropriate algorithm and the expected verification key.

The application must determine its accepted algorithms according to its own security policy. It should never treat an unverified token as proof of identity.

## 3. Reviewing the JWT evidence

I inspected the token associated with the lab request in Burp Suite's JWT editor. The recorded token declared the unsecured `none` algorithm, presented an administrative username claim and had no cryptographic signature.

![JWT editor and administrative response](images/jwt-introduction-02-token-evidence.png)

*Figure 2 — The JWT editor and the administrative response recorded in Repeater. Only the challenge flag is redacted.*

An unsecured JWT is a representation defined by the JWT standards for limited contexts where integrity protection is provided elsewhere. It is not appropriate as an authentication credential when the application's access policy requires cryptographic proof of identity.

The security boundary in this challenge is the server's decision to trust an identity claim despite the lack of signature protection. Merely decoding a claim is not the same as verifying that a legitimate issuer issued it.

## 4. Result and evidence

The captured GET request carried the JWT cookie. The HTTP response returned a status of 200 OK and a page that displayed the administrative welcome message and the challenge flag.

![HTTP request and response](images/jwt-introduction-03-http-evidence.png)

*Figure 3 — The recorded application response containing the administrative welcome message and the redacted flag.*

The important result is the response content, not the status code alone. The server returned information associated with the administrator identity while the submitted token supplied no cryptographic signature. This is direct evidence of missing or ineffective signature verification in the training application.

The flag itself is deliberately excluded from the public write-up. The screenshots and supplied HTTP evidence are from Root-Me's authorized training environment; no other system was assessed.

## 5. Technical analysis

The primary issue is **improper verification of a cryptographic signature (CWE-347)**. A secure JWT-based authentication flow separates parsing, verification and authorization.

| Stage | Expected security behavior | Lab observation |
| --- | --- | --- |
| Token parsing | Read the token's structure without trusting its claims. | The token contains an application-specific identity claim. |
| Algorithm policy | Accept only algorithms explicitly approved by the server. | An unsecured algorithm was accepted in this authentication context. |
| Verification | Establish integrity and authenticity before using claims. | The request carried no signature but received an administrative response. |
| Authorization | Determine privileges using a verified identity and server-side policy. | The application presented the administrator-facing challenge data. |

The observed outcome concerns authenticity, not confidentiality of the token's contents. Decoding a JWT is normal; granting privileges on the basis of unverified data is the mistake. A long password, HTTPS or a visually hidden cookie cannot repair a missing signature check.

The server's implementation and JWT library are not included in the supplied evidence, so a specific function, dependency vulnerability or server-side configuration error cannot be conclusively identified. The demonstrated behavior is sufficient to establish the weakness in the lab.

## 6. Potential real-world impact

In a production application that trusts an unverified JWT, a caller may be incorrectly authenticated or assigned privileges that do not belong to them. Depending on what that identity can access, this could result in account impersonation, disclosure of protected data or unauthorized administrative actions.

The lab confirms access to an administrator-facing response. It does not establish that real user information, persistent state or other privileged functionality was accessed. Severity in a professional assessment would depend on that actual scope.

## 7. Remediation and verification

- Require valid cryptographic authentication for tokens used as session or access credentials.
- Configure the accepted signing algorithms and verification keys on the server; reject algorithms outside that policy.
- Validate the entire token before using any claim for identity or access decisions.
- Validate relevant issuer, audience, expiration and other application-specific claims as appropriate.
- Enforce authorization at the server-side resource or business-logic layer, independent of what the token claims.
- Use maintained JWT libraries and secure key management; avoid implementing token verification yourself.
- Protect session cookies with appropriate Secure, HttpOnly and SameSite settings, and deliver authentication traffic over HTTPS.
- Include negative regression tests for unsigned, malformed, invalidly signed and expired tokens. Confirm that protected data is never returned for rejected credentials and that valid credentials retain only their intended privileges.

## 8. What I learned

This challenge is a useful demonstration of why token integrity matters. A JWT is a transport format, not automatic proof of authentication. The security level depends on whether the server independently verifies the token and applies the correct access policy before trusting the information it contains.

In a VAPT report, I would document the observed authentication decision, the corresponding evidence, the actual scope of access and the recommended verification controls separately.

## References

- [Root-Me — JWT Introduction](https://www.root-me.org/en/Challenges/Web-Server/JWT-Introduction)
- [IETF RFC 7519 — JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519)
- [IETF RFC 8725 — JWT Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725.html)
- [MITRE — CWE-347: Improper Verification of Cryptographic Signature](https://cwe.mitre.org/data/definitions/347.html)
- [Root-Me — Guidance for writing solutions](https://blog.root-me.org/posts/10_commandments_solution/)

Thanks to Root-Me and the challenge creator for maintaining this educational environment.

**Credit to: Maloy Roy Orko | [Web Security Insights](https://www.websecurityinsights.my.id/)**
