# Task 2: Analyze a Phishing Email Sample

**Cyber Security Internship, Elevate Labs**

## Objective
Identify phishing characteristics in a suspicious email sample.

## Tools Used
- Kali Linux terminal (`nano`, `grep`, `sha256sum`)
- Saved email file in text format (`phishing_sample.eml`)

## Sample Used
`phishing_sample.eml` is a short sample phishing email saved as a text file. It uses reserved example domains (`example.com`, `example.net`), so no real company, person or live website is involved. SHA-256 of the file is recorded below so the exact sample can be verified.

```
ff21115754ce35348d1c601e64e991d7914aef993eb48866ed3c5f50ade03e5f
```

## Method
1. Created a working folder `~/Task2_Phishing` and saved the email as `phishing_sample.eml`.
2. Extracted the `From`, `To` and `Subject` fields with `grep`.
3. Searched the body for urgent or threatening keywords with `grep -iE`.
4. Extracted every URL with `grep -Eo 'https?://[^ ]+'`.
5. Checked for attachments and for spelling or grammar errors by reading the full email.
6. Recorded a SHA-256 hash of the sample.

All commands and their output are in `analysis_commands.txt`. Screenshots are in `screenshots/`.

## Phishing Indicators Found

| # | Indicator | Evidence in the email | Why it is suspicious |
|---|-----------|-----------------------|----------------------|
| 1 | Generic sender name | `Security Alert <security@example.net>` | Anyone can set a display name. It names no real organisation. |
| 2 | Sender domain does not match the link domain | Sender is `@example.net`, link goes to `example.com` | A genuine organisation sends mail and hosts its links on its own domain. |
| 3 | Urgent subject line | `URGENT - Your Account Will Be Suspended` | Creates panic so the reader acts without thinking. |
| 4 | Threatening language | "Your account will be suspended today", "Failure to verify may result in account suspension" | A threat plus a deadline is a standard pressure tactic. |
| 5 | Generic greeting | "Dear Customer," | Real providers normally use your name. |
| 6 | Vague claim | "We detected unusual activity on your account" | No account name, date, location or detail. It does not say which account. |
| 7 | Request to verify identity through a link | "Please verify your identity: http://example.com/verify" | Legitimate services do not ask you to verify identity through an emailed link. |
| 8 | Insecure link | `http://` not `https://` | No encryption. A login page over HTTP is a red flag. |
| 9 | Unsigned, impersonal signature | "Security Team" | No name, department, phone number or company. |

## Checks That Did Not Apply
- **Attachments:** none. The email carries no files.
- **Spelling and grammar:** no obvious errors. The text is clean, which shows that good grammar does not prove an email is safe.
- **Mismatched displayed link vs real link:** this is a plain-text email, so the link is shown exactly as written. There is no hidden HTML link to hover over.
- **Full header analysis (Received, SPF, DKIM, DMARC, Return-Path):** the sample contains only `From`, `To` and `Subject`. It has no routing headers, so an online header analyzer has nothing to check. On a real email I would copy the full raw headers into a free tool such as Google Admin Toolbox Messageheader or MXToolbox Email Header Analyzer and compare `From`, `Return-Path` and `Reply-To`, and look at the SPF, DKIM and DMARC results.

## Summary
The email is a phishing attempt. It combines an urgent and threatening subject, a generic greeting and sender, a vague claim of unusual activity, a deadline of "today", and a request to click an unencrypted link to verify identity. The sender domain also differs from the link domain. Together these are classic social engineering signs. The right action is not to click, report it, and delete it.

## Interview Questions
**1. What is phishing?**
A social engineering attack where an attacker pretends to be a trusted source, usually by email, to trick the victim into giving away credentials or personal data, or into installing malware.

**2. How to identify a phishing email?**
Check the sender address and domain, look for urgency or threats, generic greetings, mismatched or shortened links, unexpected attachments, requests for passwords or payment, and spelling errors.

**3. What is email spoofing?**
Forging the `From` address so the email appears to come from someone else. It works because the basic email protocol does not verify the sender by itself.

**4. Why are phishing emails dangerous?**
They lead to stolen credentials, financial loss, malware or ransomware infection, and a way into a whole organisation.

**5. How can you verify the sender's authenticity?**
Check the full headers for SPF, DKIM and DMARC results, compare `From` with `Return-Path` and `Reply-To`, and contact the organisation through its official website or phone number, not through the email.

**6. What tools can analyze email headers?**
Google Admin Toolbox Messageheader, MXToolbox Email Header Analyzer, and the message source view in an email client.

**7. What actions should be taken on suspected phishing emails?**
Do not click links or open attachments. Do not reply. Report it to the IT or security team or use the report-phishing button. Then delete it. If you already clicked or entered a password, change the password and report it immediately.

**8. How do attackers use social engineering in phishing?**
They exploit fear, urgency, authority and trust: for example, a fake account suspension, a fake boss, or a fake prize. The aim is to make the victim act before thinking.

## Files
- `README.md`: this report
- `phishing_sample.eml`: the email analysed
- `analysis_commands.txt`: commands run and their output
- `screenshots/`: terminal evidence
