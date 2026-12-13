# Analyze Phishing Email Sample

A practical study of phishing email investigation and detection.

This project analyzes a suspicious email that pretends to be from Microsoft. It uses an online header analyzer to show why the email is likely phishing.

> **Note:** The email used here is a **synthetic training sample**. All domains use the reserved `.example` ending, so nothing in this project is live or harmful.

## Objective

To learn how to examine a suspicious email and identify common phishing signs using free tools, without clicking links or opening attachments.

## Tools Used

| Tool | Purpose |
|---|---|
| Notepad | Reading the raw email safely |
| MXToolbox (Analyze Headers) | Examining the sender, mail route, and headers |
| MXToolbox (Blacklist Check) | Checking whether the sending server is flagged |

## What Was Analyzed

- Sender address and domain
- Reply-To address
- Route the email took (relay information)
- Sending server reputation (blacklist check)
- Subject line and wording

## Key Findings

- The sender domain is a lookalike, not the real `microsoft.com`.
- The Reply-To address points to a different domain.
- The email came from an unrelated server.
- The tool flagged the sending server in its Blacklist column.
- The subject uses urgent pressure wording.

**Conclusion:** the email is very likely a phishing attempt.

## Project Structure

```
Analyze-Phishing-Email-Sample/
├── Phishing Analysis Report/
│   └── Report.md
├── Sample Email/
│   └── phishing email.eml
├── Screenshots/
│   ├── Analyze Headers.png
│   └── Blacklist email.png
└── README.md
```

| Folder / File | Contents |
|---|---|
| `Phishing Analysis Report/Report.md` | Full write-up of the investigation |
| `Sample Email/phishing email.eml` | The synthetic phishing sample |
| `Screenshots/Analyze Headers.png` | MXToolbox header analysis results |
| `Screenshots/Blacklist email.png` | MXToolbox blacklist result |

## How to Reproduce

1. Open the `.eml` file in **Notepad** (do not double-click it).
2. Copy the header section at the top of the file.
3. Go to MXToolbox, open **Analyze Headers**, and paste the header.
4. Review the relay information, headers found, and received header.
5. Compare the claimed sender with what the tool shows.

## Safety

- Never click links or open attachments in suspicious emails.
- Open sample emails in a text editor or a safe environment.
- Defang URLs when sharing them (for example `hxxp://site[.]example`).

## Limitations

- This is a synthetic sample, so no real delivery evidence exists.
- The analyzed header had no SPF, DKIM, or DMARC lines, so no results were shown for them.

## Conclusion

The email claims to be from Microsoft, but the header analysis shows it did not come from Microsoft. It uses a lookalike sender domain, sends replies to a different address, and was sent from an unrelated server that the tool flagged in its Blacklist column. Combined with the urgent wording in the subject line, these signs show the email is very likely a **phishing attempt**.
