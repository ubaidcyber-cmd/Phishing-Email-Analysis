# Phishing Email Analysis: Microsoft Account-Closure Lure

> Analysis of a simulated credential-phishing email that impersonates Microsoft, covering indicators, IOCs, verdict and the SOC response.

![Email Security](https://img.shields.io/badge/Email_Security-Phishing_Analysis-0A66C2?style=flat-square)
![Blue Team](https://img.shields.io/badge/Blue_Team-SOC_Triage-1BA0D7?style=flat-square)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE_ATT%26CK-T1566-C0392B?style=flat-square)
![Status](https://img.shields.io/badge/Status-Completed-16C784?style=flat-square)

📄 **[Read the full analysis report (PDF)](Phishing_Email_Analysis_Report.pdf)**

---

## Executive summary

The email is **malicious: a credential-phishing attempt** that impersonates the Microsoft Security Team. It combines a lookalike sender domain, a link to a non-Microsoft site over plain HTTP, a 24-hour account-closure threat, a generic greeting and an HTML attachment. A user who follows the link or opens the attachment would likely be shown a fake Microsoft sign-in page.

| Item | Assessment |
|---|---|
| Verdict | Malicious: credential phishing |
| Confidence | High (five independent indicators) |
| Severity | High if a user clicks the link or opens the attachment |
| Impersonated brand | Microsoft |
| Sample | Simulated training email; no real organisation was targeted |

**Recommended action:** quarantine the message from all mailboxes, block the sender and link domains, and check whether any user clicked.

## The email

![Annotated phishing email with five numbered red flags](images/phishing-email-annotated.png)
*Figure 1: The sample email with each red flag numbered. All links and domains are defanged.*

| Field | Value (defanged) |
|---|---|
| From (display name) | Microsoft Security Team |
| From (address) | `security@micros0ft-support[.]com` |
| Subject | URGENT: Your account will be closed in 24 hours! |
| Date | 27 December 2026, 10:15 AM |
| Link | `hxxp://microsoft-verify-account[.]xyz/login` |
| Attachment | `Account_Verification_Form.html` |

## Analysis methodology

| Step | Check | What I looked for |
|:---:|---|---|
| 1 | Sender inspection | Does the display name match the real sending address? |
| 2 | Domain analysis | Lookalike characters; is the domain owned by the brand? |
| 3 | URL inspection | Protocol (HTTP or HTTPS), domain ownership, path such as `/login` |
| 4 | Content review | Urgency, threats, generic greetings and other social-engineering cues |
| 5 | Attachment assessment | File type and how it could be abused |

## Red flags

| # | Indicator | Evidence | Why it matters | Risk |
|:---:|---|---|---|:---:|
| 1 | Lookalike sender domain | `micros0ft-support[.]com` uses a zero instead of the letter "o" and is not `microsoft.com` | Typosquatting makes the sender look trustworthy at a glance | High |
| 2 | Malicious link | `hxxp://microsoft-verify-account[.]xyz/login`: plain HTTP, a `.xyz` domain Microsoft does not own, a `/login` path | Points to a page built to collect usernames and passwords | High |
| 3 | Urgency and threat | "URGENT" and "permanently closed within 24 hours" | Time pressure pushes people to act before they think | Medium |
| 4 | Generic greeting | "Dear Customer" | Real providers usually address account holders by name | Low |
| 5 | HTML attachment | `Account_Verification_Form.html` | An HTML file can open a local fake login form in the browser | High |

## Indicators of compromise (defanged)

| Type | Indicator |
|---|---|
| Sender address | `security@micros0ft-support[.]com` |
| Sender domain | `micros0ft-support[.]com` |
| URL | `hxxp://microsoft-verify-account[.]xyz/login` |
| URL domain | `microsoft-verify-account[.]xyz` |
| Attachment name | `Account_Verification_Form.html` |
| Subject | `URGENT: Your account will be closed in 24 hours!` |

## MITRE ATT&CK mapping

| Tactic | Technique | Evidence |
|---|---|---|
| Initial Access | [T1566.001: Phishing: Spearphishing Attachment](https://attack.mitre.org/techniques/T1566/001/) | HTML attachment posing as a verification form |
| Initial Access | [T1566.002: Phishing: Spearphishing Link](https://attack.mitre.org/techniques/T1566/002/) | Link to a fake verification page |
| Stealth | [T1684.001: Social Engineering: Impersonation](https://attack.mitre.org/techniques/T1684/001/) | Poses as the Microsoft Security Team from a lookalike domain |

> Mapped to ATT&CK v19 (April 2026), which split the old Defense Evasion tactic into Stealth and Defense Impairment.

## Recommended SOC response

1. **Quarantine:** search all mailboxes for the sender address and subject, and remove every copy.
2. **Block:** add `micros0ft-support[.]com` to the email gateway blocklist and `microsoft-verify-account[.]xyz` to the proxy and DNS blocklists.
3. **Check exposure:** search proxy and DNS logs for visits to the link domain, and find any user who opened the attachment.
4. **If credentials were entered:** reset the password, sign the user out of all sessions, confirm MFA is enabled and review recent sign-in activity.
5. **Close the loop:** thank the person who reported it and share a short awareness note with staff.

## User awareness tips

- Check the full sender address, not just the display name.
- Hover over links before clicking; the real destination should match the company's official domain.
- Treat urgent threats about account closure as a warning sign.
- Do not open unexpected attachments, especially `.html` files.
- Report suspicious emails to the security team instead of deleting them.

## Limitations and next steps

- **No header analysis.** The full message headers were not available, so SPF, DKIM, DMARC and the `Received` path were not checked. Next step: repeat the analysis on a raw `.eml` sample, starting with its headers.
- **Link and attachment not detonated.** Next step: check the domain's reputation (for example on VirusTotal or URLscan.io) and inspect the HTML attachment's source inside an isolated sandbox.

## Repository structure

```
.
├── README.md
├── Phishing_Email_Analysis_Report.pdf
└── images/
    └── phishing-email-annotated.png
```

## Author

**Ubaid Ur Raza** · BS Cyber Security Student | Aspiring SOC Analyst
[GitHub profile](https://github.com/ubaidcyber-cmd)
