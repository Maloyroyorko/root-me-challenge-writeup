# HTML — Source Code | Root-Me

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
| Challenge | [HTML - Source code](https://www.root-me.org/en/Challenges/Web-Server/HTML-Source-code) |
| Application | Login v0.00001 |
| Date | 27 December 2026 |
| Tools | Web browser, View Page Source |
| Weakness | Sensitive information in HTML comments |
| CWE | [CWE-615](https://cwe.mitre.org/data/definitions/615.html) |
| Result | Challenge flag recovered |

## 1. Initial observations

This challenge involves a simple login page containing a password field and a login button. The application appears straightforward, but the interesting security issue is not in the visible login form. It is in the HTML document delivered to the browser.

Because the browser needs the HTML to render the page, anything included in that document is already available to the client. I focused on inspecting the material that the page exposes rather than guessing the password.

## 2. Reviewing the page source

The source reveals ordinary HTML, a stylesheet reference, an iframe and two comment blocks. It also shows the markup for the login form:

```html
<form>
    Password&nbsp;<input type="password" value="" name="password"/><br/>
    <input type="submit" value="login" />
</form>
```

The password field has an empty default value. The `type="password"` attribute masks characters as they are typed into the input, but it does not provide encryption or protect information embedded elsewhere in the document.

![Original source-code view](images/html-source-01-source-view.png)

*Figure 1 — Source code showing the login form and a second comment block near the bottom of the document.*

## 3. Reviewing hidden content

The second HTML comment attracted attention because it appeared almost empty in the initial view. The original source contained a large amount of horizontal whitespace, placing the meaningful text far to the right of the initial viewport.

When the hidden content was visible, it contained an explanatory message followed by the password in plaintext. This password was the challenge flag.

![Exposed information in HTML source](images/html-source-02-exposed-comment.png)

*Figure 2 — The comment containing the plaintext password. Only the flag itself is covered.*

For clarity, the relevant structure is shown here with the actual flag omitted:

```html
<!--
    It's really too easy !
    password : [REDACTED]
-->
```

HTML comments use the opening delimiter `<!--` and the closing delimiter `-->`. Browsers do not render their contents as ordinary page text, but they remain part of the HTML response and can be inspected. The whitespace in this exercise only changes how easily the text can be seen; it does not provide confidentiality.

## 4. Result and evidence

The password was recovered from the source code, rather than generated or guessed. The following screenshot shows the login form with the password masked by the browser.

![Login form with masked password](images/html-source-03-login.png)

*Figure 3 — The login input populated with a masked value.*

The flag was identified in the supplied source. A successful server-side login response is not shown in the provided screenshots, so the evidence here is the disclosure itself and the populated login form.

## 5. Technical analysis

The core weakness is **inclusion of sensitive information in source code comments (CWE-615)**. The application exposes a secret in its HTML response before any access control decision is demonstrated. The browser intentionally hides comments from the rendered page, but hiding information visually is not the same as protecting it.

| Component | Observation | Security implication |
| --- | --- | --- |
| HTML password input | The typed value is visually masked. | Masking only affects display, not transmission or storage. |
| HTML comment | The secret is present in the delivered document. | A client accessing the page can read the value. |
| Horizontal whitespace | The comment text initially sits outside the viewport. | Obscurity cannot enforce an access boundary. |
| Authentication logic | The server-side implementation is not included in the evidence. | No conclusion can be drawn about its implementation beyond the observed disclosure. |

The issue is not XSS, SQL injection or password brute forcing. It is a confidentiality failure: sensitive data has been delivered to a client that should not need the secret to render the page.

## 6. Potential real-world impact

In a production application, similar mistakes could expose credentials, API tokens, internal configuration details or unpublished application information. The impact of the disclosure would depend on what the exposed value controls and whether it is valid.

A real VAPT finding should distinguish the presence of sensitive information from any subsequently demonstrated access. Even if use of the credentials has not been established, an exposed credential should be treated as compromised.

## 7. Remediation and verification

- Never include passwords, authentication secrets or API credentials in client-facing HTML or JavaScript, including comments.
- Store credentials and application secrets securely on the server, and use appropriate password hashing for stored user passwords.
- Perform authentication and access-control decisions on the server.
- Remove any accidentally exposed secret from published files and rotate or revoke the original value.
- Review generated HTML, frontend assets and build artifacts before deployment for accidental secret disclosures.
- Use HTTPS for authentication and submit credentials using an appropriate request body rather than a URL.
- Verify the fix by checking that the public response no longer includes the exposed value and that the old secret has been invalidated.

## 8. What I learned

This exercise is a reminder that source inspection is an essential part of a web application assessment. Even a page that appears to contain nothing but a basic form may deliver more information than its interface suggests. The right security boundary is what the server actually transmits and permits, not what the browser chooses to display.

## References

- [Root-Me — HTML - Source code](https://www.root-me.org/en/Challenges/Web-Server/HTML-Source-code)
- [MITRE — CWE-615: Inclusion of Sensitive Information in Source Code Comments](https://cwe.mitre.org/data/definitions/615.html)
- [MDN — HTML comments](https://developer.mozilla.org/en-US/docs/Web/HTML/Guides/Comments)
- [Root-Me — Guidance for writing solutions](https://blog.root-me.org/posts/10_commandments_solution/)

Thanks to Root-Me and the challenge creator for providing this training exercise.

**Credit to: Maloy Roy Orko | [Web Security Insights](https://www.websecurityinsights.my.id/)**
