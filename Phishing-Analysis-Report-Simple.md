# Phishing Email Analysis Report

**Sample type:** Synthetic training email (not a real attack)
**Tool used:** MXToolbox, Analyze Headers

## 1. Objective
To check whether an email claiming to be from Microsoft is suspicious, using an online email header analyzer.

## 2. Email Details
- **Subject:** [URGENT] Your Microsoft 365 password expires today. Action required
- **Displayed sender:** "Microsoft Security" it-support@microsoft-security[.]example
- **Reply-To:** attacker@evil[.]example[.]com
- **Receiver:** victim@example[.]com

## 3. What I Did
1. Opened the .eml file in Notepad (without clicking any link or attachment).
2. Copied the email header.
3. Pasted it into MXToolbox, under Analyze Headers.
4. Reviewed the results and took screenshots.

## 4. Findings

| What I found | Why it is suspicious |
|---|---|
| Sender domain is `microsoft-security[.]example`, not `microsoft.com` | A fake lookalike name that tries to look official |
| Reply-To is a different address (`evil[.]example[.]com`) | Replies would go to the attacker, not Microsoft |
| Email was sent from `mail.suspicious-sender[.]example` | Not a Microsoft server |
| The tool shows a red mark in the Blacklist column for the sending server | The tool flagged the server |
| Subject says "[URGENT]" and "Action required" | Pressure to make people act quickly |

## 5. Conclusion
The email says it is from Microsoft, but the header shows it came from an unrelated server and uses a fake sender domain and a different reply address. Together with the urgent wording, these signs show it is very likely a **phishing email**.

## 6. Notes
- This is a synthetic sample, so the domains are not real.
- The header I analyzed had no SPF, DKIM, or DMARC lines, so the tool showed no results for them.
