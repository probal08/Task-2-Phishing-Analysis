# Task 2 – Phishing Email Analysis

## Objective
To analyze a suspicious email and identify phishing indicators by examining:
- The email body content
- The sender address
- Email headers
- Social engineering tactics

## Files in This Repository

- `phishing_email.txt`  
  Sample phishing email body pretending to be from "Bank of India".

- `email_headers.txt`  
  Simulated raw email headers used for analysis (includes spoofed sender, SPF fail, etc.).

- `phishing_report.md`  
  Detailed report listing all phishing indicators, header analysis, and recommended actions.

- `screenshots/`  
  Contains screenshots of the files/analysis opened in the editor/terminal.

## Tools Used

- Kali Linux (text editor: nano)
- Basic manual email and header analysis
- Awareness of SPF and spoofing concepts

## Summary of Findings

- Sender address and domains do not match a legitimate bank.
- Reply-To address uses a free Gmail account.
- Suspicious URL (`boi-security-verify.com`) looks like a fake banking site.
- Urgent and threatening language is used to pressure the user.
- Email headers show SPF failure and an untrusted sending server.
- The email attempts to steal banking credentials via a fake login page.

## Conclusion

This task improved understanding of:
- How phishing emails are crafted
- How to spot technical and psychological indicators of phishing
- Why it is important to carefully verify sender identity and links before taking action
