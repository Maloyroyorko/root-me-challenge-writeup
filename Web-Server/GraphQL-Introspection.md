# GraphQL Introspection — Root-Me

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
| Challenge | [GraphQL Introspection](https://www.root-me.org/en/Challenges/Web-Server/GraphQL-Introspection) |
| Application | RocketsLand 1 |
| Date | 27 December 2026 |
| Tools | Burp Suite Professional, Repeater, InQL |
| Result | Challenge flag recovered |

## 1. Initial observations

The exercise starts with a simple web application that displays rocket information according to a selected country. At first glance, there is not much to investigate on the page itself. The interesting part of the challenge is the API behind it: the interface presents a small subset of the data that the server can actually return.

![RocketsLand application](images/graphql-rocketsland-full.png)

*Figure 1 — The application and its country-selection interface.*

## 2. Understanding the normal API behavior

I examined the application's request and response in Burp Suite. The request used HTTP POST with a JSON body containing a GraphQL query. The response was JSON, and the server identified its framework as Express through the response headers.

The ordinary query selected the rocket's name, country, active status and identifier. For France, the recorded response contained one result: Diamant, with active status represented as the integer zero and an identifier of one.

![Baseline API request and response](images/graphql-normal-request-full.png)

*Figure 2 — A normal GraphQL transaction captured in Repeater.*

This established the application's expected behavior. The frontend renders a subset of the response, while GraphQL itself lets a client specify which declared fields it wishes to receive. This is a feature, not a vulnerability on its own.

Unlike a typical REST API, where different paths often represent different resources, a GraphQL service can expose many operations through one HTTP endpoint. The schema defines the available types, fields and arguments; resolvers are responsible for retrieving their values.

## 3. Schema introspection and the security boundary

GraphQL introspection allows clients and developer tools to inspect the structure of an API. Its metadata describes the available types, fields and arguments. This is useful for documentation, editor completion and client development.

In this exercise, reviewing the schema in InQL revealed an additional operation that was not represented in the site's visible interface. Its argument was a non-null integer, meaning a valid integer value was required. The operation returned a structured record, including a value outside the ordinary rocket listing.

![GraphQL schema review](images/graphql-inql-schema-full.png)

*Figure 3 — InQL displaying the schema information captured during the lab.*

The important observation was the difference between what the interface offered and what the server actually exposed. Hiding a feature in the frontend does not enforce access control on its underlying resolver.

## 4. Result and evidence

The recorded API response confirmed that the additional operation returned the challenge's success message and flag. The result was not simply a schema description: it contained an actual data value returned by the server.

![Successful lab response](images/graphql-success-flag-hidden.png)

*Figure 4 — Successful response in Repeater, with the flag redacted.*

The HTTP status was 200 OK, but the meaningful evidence was in the response body. GraphQL can return application-level errors with HTTP 200; status codes alone are therefore insufficient to determine whether a query succeeded.

The exercise was completed within Root-Me's training environment. This write-up covers only the supplied Root-Me lab evidence. The flag is not published, in accordance with Root-Me's guidance for challenge solutions.

## 5. Technical analysis

The central weakness illustrated by this exercise is **unintended data exposure through a GraphQL operation**. Introspection made the API's structure visible, but it was the server's ability to return information beyond the intended interface that made the issue meaningful.

There are three distinct layers to consider:

| Layer | Security responsibility |
| --- | --- |
| Client interface | Present functionality to users; never act as the sole authorization mechanism. |
| GraphQL schema | Define the operations and data structure available to clients. |
| Resolver and data layer | Enforce authentication, authorization and data-access policy before returning information. |

Introspection is not automatically a security vulnerability. A public API can intentionally expose its schema while protecting private data correctly. Conversely, disabling introspection does not repair an authorization flaw. An operation may still be available even if it is absent from client documentation.

The evidence demonstrates that additional data was returned in the training application. It does not establish the server's source-code implementation, a particular authorization design, or access to other users' information. Those would require independent evidence in a real assessment.

## 6. Potential real-world impact

In a production GraphQL service, a similar design could reveal internal business operations or expose sensitive records if the corresponding access checks are absent. The actual severity depends on the sensitivity of the data, the caller's permissions and the scope of the exposure.

I would distinguish schema visibility from a confirmed confidentiality issue when documenting this in a VAPT report. The former may be an informational observation; the latter requires evidence of data being returned outside the intended access policy.

## 7. Remediation and verification

- Enforce authorization at the resolver or shared business-logic layer for every sensitive operation and field.
- Define access rules for individual objects as well as operation-level permissions.
- Remove unnecessary internal operations and fields from public schemas.
- Restrict introspection to appropriate environments or roles when public schema discovery is not required.
- Consider persisted operations or operation allowlists where the application architecture supports them.
- Apply query complexity limits, timeouts and rate controls to protect server resources.
- Return appropriate application-level errors without disclosing sensitive internals.
- Add regression tests for anonymous, low-privilege and authorized users, verifying that sensitive data is returned only to permitted callers.

## 8. What I learned

The biggest takeaway from this challenge is that a web application's visible features do not necessarily represent its entire API. Understanding the schema is valuable, but understanding the authorization boundary is more important. In a professional assessment, I would document the expected access policy, the observed response, the actual impact and the relevant server-side remediation separately.

## References

- [Root-Me — GraphQL Introspection](https://www.root-me.org/en/Challenges/Web-Server/GraphQL-Introspection)
- [GraphQL — Introspection](https://graphql.org/learn/introspection/)
- [GraphQL — Authorization](https://graphql.org/learn/authorization/)
- [GraphQL — Security](https://graphql.org/learn/security/)
- [Root-Me — Guidance for writing solutions](https://blog.root-me.org/posts/10_commandments_solution/)

Thanks to Root-Me and the challenge creator for maintaining this educational environment.

**Credit to: Maloy Roy Orko | [Web Security Insights](https://www.websecurityinsights.my.id/)**
