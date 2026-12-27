# PHP — Command Injection | Root-Me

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
| Challenge | [PHP - Command injection](https://www.root-me.org/en/Challenges/Web-Server/PHP-Command-injection#validation_challenge) |
| Challenge author | sambecks |
| Application | Ping service v1 |
| Points | 10 |
| Date | 27 December 2026 |
| Tools | Web browser, Burp Suite Professional, Repeater |
| Weakness | OS command injection |
| CWE | [CWE-78](https://cwe.mitre.org/data/definitions/78.html) |
| Result | Unintended command execution and lab file disclosure demonstrated; challenge validated |

## 1. Initial observations

The challenge provides a simple PHP-based ping service. A user enters an IP address, submits the form and receives the ping output. The normal response includes individual ICMP replies, packet-loss statistics and round-trip times.

![Normal ping service](images/php-command-01-normal-ping.png)

*Figure 1 — The normal application interface and ping output.*

The fact that the browser displays output resembling the operating system's ping utility raised a question about the server-side implementation. The IP input should represent data for a single diagnostic operation, not additional instructions for the operating system.

## 2. Understanding the normal HTTP request

I inspected the normal transaction in Burp Suite. The request sends an IP address using a form-encoded POST body.

```http
POST /web-serveur/ch54/index.php HTTP/1.1
Host: challenge01.root-me.org
Content-Type: application/x-www-form-urlencoded
Content-Length: 10
Origin: http://challenge01.root-me.org
Referer: http://challenge01.root-me.org/web-serveur/ch54/index.php
Connection: keep-alive

ip=8.8.8.8
```

![Normal HTTP request and response](images/php-command-02-normal-http.png)

*Figure 2 — The unmodified POST request and the corresponding normal ping output.*

| Request component | Purpose |
| --- | --- |
| POST | Submits the form data to the application's PHP handler. |
| Content-Type | Specifies form-encoded data. |
| Content-Length | Describes the number of bytes in the submitted request body. |
| Host | Identifies the receiving HTTP server. |
| Origin and Referer | Describe the request's web context, not the trustworthiness of the submitted input. |
| ip | Carries the user-controlled diagnostic destination. |

The response contains the form and the utility's output inside an HTML preformatted block. This preserves spacing and line breaks, making the command output readable in the browser. The security-relevant input is the POST parameter, not the browser-preference headers.

## 3. Observed command execution beyond the intended operation

A later capture shows output that cannot be explained by the ping operation alone. In addition to normal connectivity results, the response includes a file listing and the identity and groups of the operating-system account executing the application.

![Additional operating-system output](images/php-command-03-command-output.png)

*Figure 3 — The recorded lab response includes output beyond the intended ping operation.*

This is substantive evidence of OS command injection, rather than an unusual ping response or merely reflected text. The process identity in the output is the dedicated lab account, not the root account. It is important to make that distinction when assessing impact: an application-level command execution flaw does not automatically establish system-wide administrative privileges.

## 4. Source-code analysis

The challenge asks the participant to read the PHP source. The recorded Repeater response contains the application's PHP implementation, including the input handling, its shell execution function, and the output returned to the browser.

![Captured PHP source code](images/php-command-04-source-evidence.png)

*Figure 4 — The original captured source showing how the diagnostic request is processed.*

The source reveals these security-relevant points:

| Component | Observed behavior | Security implication |
| --- | --- | --- |
| Input | The server accesses the submitted IP parameter. | The value originates from the client and is untrusted. |
| Input checking | The handler checks whether the field is set and nonempty. | Presence checks do not establish that the value is a valid IP address. |
| Shell execution | The input is included in a string interpreted by a shell. | The distinction between data and executable instructions is lost. |
| Timeout | Execution is bounded by a timeout. | Resource limits can improve reliability but cannot prevent injection. |
| Output | Execution output is returned to the browser. | Unexpected output can expose local system information. |

The problem is the unsafe flow of externally influenced data into an operating-system command interpreter. The application should constrain the input to an IP address and use a fixed diagnostic operation, without allowing the value to change the operation's meaning.

## 5. Result and validation evidence

The final captured response includes a value from the lab's validation-password file following the ping output. The supplied request and response evidence demonstrates disclosure of that file within the permissions of the application process.

![Lab file-disclosure evidence](images/php-command-05-success.png)

*Figure 5 — The original Repeater evidence, with the validation flag concealed in both the response pane and the selection inspector.*

![Root-Me validation confirmation](images/php-command-06-validation.png)

*Figure 6 — Root-Me's validation page confirms the challenge points were awarded.*

**Challenge status: solved by Maloy Roy Orko.** The flag is intentionally omitted from this public write-up.

## 6. Technical analysis and impact

The observed weakness is **OS command injection (CWE-78)**. The source-code evidence and the additional output establish the underlying data-to-command control failure, not just a suspected vulnerability.

The evidence shows three distinct consequences in the training environment:

- Execution of operations outside the application's intended ping functionality.
- Disclosure of local application source and environment information.
- Disclosure of a lab file accessible to the application's operating-system account.

For a real production service, the severity of OS command injection would depend on the process permissions, filesystem access, network isolation and other deployment controls. Potential consequences may include confidentiality loss, integrity violations and service disruption.

The lab screenshots do not establish access to unrelated accounts, unrestricted system privileges, persistence or other production infrastructure. This analysis is limited to the supplied training evidence.

## 7. Remediation and verification

- Avoid shell interpretation altogether when implementing network diagnostic features. Prefer a safe networking library or a dedicated service with a narrow interface.
- If an external utility is necessary, use a fixed executable and a process API that accepts arguments separately rather than constructing a command string.
- Validate the entire input as a canonical IPv4 or IPv6 address on the server and reject unexpected syntax.
- Keep diagnostic arguments, packet counts and timeouts fixed by server policy, not by the caller.
- Run the application under a dedicated least-privilege account, with restrictive filesystem permissions and network access.
- Return only the expected diagnostic result. Avoid exposing raw error messages, source code or internal process information.
- Keep resource limits and rate limits as additional controls. They do not replace input validation or the removal of shell interpretation.
- Add regression tests to verify that valid addresses produce only the expected diagnostic behavior, malformed input is rejected and unrelated local data cannot appear in the response.

## 8. What I learned

This exercise demonstrates how a small diagnostic feature can create a significant security problem when untrusted input crosses an operating-system execution boundary.

The most valuable evidence is the combination of baseline behavior, unexpected process output and the actual source-code implementation. In a professional assessment, that combination makes it possible to distinguish a confirmed command injection issue from a speculative input-validation finding and give developers a targeted remediation recommendation.

## References

- [Root-Me — PHP Command injection](https://www.root-me.org/en/Challenges/Web-Server/PHP-Command-injection#validation_challenge)
- [MITRE — CWE-78: Improper Neutralization of Special Elements used in an OS Command](https://cwe.mitre.org/data/definitions/78.html)
- [OWASP — OS Command Injection Defense Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/OS_Command_Injection_Defense_Cheat_Sheet.html)
- [Root-Me — Guidance for writing solutions](https://blog.root-me.org/posts/10_commandments_solution/)

Special thanks to sambecks for creating the challenge and Root-Me for maintaining the platform.

**Solved by: Maloy Roy Orko**  
**Credit to: Maloy Roy Orko | [Web Security Insights](https://www.websecurityinsights.my.id/)**
