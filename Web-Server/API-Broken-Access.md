# API - Broken Access | Root-Me

<img src="images/wsi-logo.jpg" width="150" alt="Web Security Insights logo">

## Maloy Roy Orko

> [!NOTE]
> **Solved by: Maloy Roy Orko**  
> **Credit to: Maloy Roy Orko | [Web Security Insights](https://www.websecurityinsights.my.id/)**
>
> **Challenge solved and evidence collected by Maloy Roy Orko. Write-up prepared with AI assistance.**

## Challenge Information

| Field | Details |
| --- | --- |
| Platform | Root-Me |
| Category | Web-Server |
| Challenge | [API - Broken Access](https://www.root-me.org/en/Challenges/Web-Server/API-Broken-Access) |
| Authors | Nishacid, Mika |
| Points | 15 |
| Date | 27 December 2026 |
| Tools | Browser, Swagger UI, Burp Suite Professional |
| Vulnerability | Broken Object Level Authorization (BOLA / IDOR) |
| Classification | [OWASP API1:2023](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/), [CWE-639](https://cwe.mitre.org/data/definitions/639.html) |
| Status | Successfully validated |

## 1. Initial observations

The challenge describes a private-note application built around an API. Its Swagger UI presents the Root-Me API (version 0.1) and exposes documentation including the signup and login operations, as well as the note-update operation. The documentation provides a useful view of expected request methods and JSON structures. Publishing API documentation is not itself an access-control vulnerability.

![Swagger API documentation](images/api-broken-access-01-swagger.png)

## 2. Authentication and session handling

I prepared a test account using the signup form and authenticated with it through the login operation. The screenshots show the same test account being used for both actions. Only the login response is shown, so no separate signup response is claimed.

![Signup form](images/api-broken-access-02-signup.png)

![Login form](images/api-broken-access-03-login.png)

The captured login request used the POST method with a JSON request body. This is an abbreviated, sanitized excerpt of the normal request:

```http
POST /api/login HTTP/1.1
Accept: application/json
Content-Type: application/json

{"username":"[test account]","password":"[redacted]"}
```

The server returned HTTP 200 and the following JSON message.

```json
{"message":"Logged in successfully"}
```

The response also included a session cookie marked HttpOnly and scoped to the root path. HttpOnly limits JavaScript access to the cookie; it does not determine whether the authenticated account may read a particular record. The request's Accept header describes the desired response media type, while Content-Type describes the format of the submitted data.

![Login traffic in Burp](images/api-broken-access-04-login-traffic.png)

![Swagger login success](images/api-broken-access-05-login-success.png)

## 3. Private-note functionality and baseline

The documented note update operation uses PUT and accepts a JSON object containing a note field. This indicates that notes are user-associated data; the challenge description also states that they are private. The evidence does not show an unauthorized note update.

![Note update documentation](images/api-broken-access-06-note-documentation.png)

The baseline user-information response returned a normal test account, its numeric user ID and an empty note. The authenticated request used the session cookie. This establishes what the account's own data looked like before the authorization finding.

![Baseline account response](images/api-broken-access-07-baseline.png)

## 4. Broken object-level authorization finding

The captured evidence contains a second successful read that returned a different user's record, belonging to the administrator rather than the authenticated test account. The result includes a private note containing the challenge validation flag. The session context remained that of the ordinary test account.

![Unauthorized record disclosure, with sensitive values removed](images/api-broken-access-08-disclosure.png)

A separate own-account response returned the original record and empty note, providing a comparison with the disclosed administrator record.

![Own-account comparison](images/api-broken-access-09-own-record.png)

| Observation | Own account | Other account |
| --- | --- | --- |
| Authentication | Test account session | Same test account session |
| HTTP result | 200 OK | 200 OK |
| Returned identity | Test account | Administrator |
| Note | Empty | Private note (flag withheld) |
| Security expectation | Allowed | Denied unless explicitly authorized |

This is evidence of a read-level authorization failure. HTTP 200 alone would not be proof: the important detail is that the response identifies a different account and includes its private information. The captured requests and responses are lab evidence, not instructions for testing any other service.

## 5. Root cause and impact

The evidence is consistent with a server-side object-access check being absent or ineffective. Authentication establishes which account is making the request; authorization must independently evaluate that account's permission to access the specific record. A user identifier supplied by a client must not establish that permission by itself.

This is **Broken Object Level Authorization** rather than a demonstrated authentication bypass or a demonstrated administrator login. The evidence confirms confidentiality loss in the training environment. It does not establish write access, deletion, account takeover, or the exact implementation defect because server source code was not reviewed.

Although some captured responses included a wildcard Access-Control-Allow-Origin header, the record disclosure itself occurred in authenticated HTTP traffic and cannot be attributed to CORS from these screenshots alone.

## 6. Challenge validation

The supplied Root-Me validation screenshot confirms that the challenge was completed and the 15 points awarded. The flag, test-account password, session values and sensitive access details have been withheld in the public evidence.

![Root-Me validation](images/api-broken-access-10-validation.png)

## 7. Remediation

- Enforce authorization on the server for every record read and write, using the authenticated identity, ownership and any explicit sharing or administrative policy.
- Scope data queries to records the requesting principal may access; do not rely on client-provided identifiers or hidden UI controls as an authorization boundary.
- Deny unauthorized access consistently, using an appropriate 403 or 404 response without leaking private object content.
- Apply the same policy to note updates and any other operations involving private records.
- Use TLS, secure session-cookie settings and appropriate cross-origin policy in production.
- Log denied access decisions without recording session tokens or private notes.

### Defensive verification criteria

In a controlled regression environment, seed two synthetic users with separate private notes. Verify that each identity can read its own data, that cross-account reads and writes are denied unless policy explicitly permits them, and that unauthorized responses never contain private fields. Repeat for unauthenticated and legitimately privileged identities.

## 8. Key takeaway

A valid session does not guarantee that a requested object belongs to the caller. API security requires an authorization decision for each object and operation, even when all requests come through a normal, documented API interface.

## References

- [Root-Me: API - Broken Access](https://www.root-me.org/en/Challenges/Web-Server/API-Broken-Access)
- [OWASP API Security Top 10: API1:2023 Broken Object Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/)
- [MITRE CWE-639: Authorization Bypass Through User-Controlled Key](https://cwe.mitre.org/data/definitions/639.html)

Thanks to Root-Me and challenge authors Nishacid and Mika for the learning environment.

---

**Solved by: Maloy Roy Orko**  
**Credit to: Maloy Roy Orko | [Web Security Insights](https://www.websecurityinsights.my.id/)**
