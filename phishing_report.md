# Phishing Email Analysis Report

## 1. Basic Email Information

- **Subject:** Urgent: Your Bank of India account will be suspended!
- **Claimed sender name:** "Bank of India Support"
- **Claimed sender email:** noreply@boi-security.com
- **Reply-To address:** support.boi@gmail.com
- **Return-Path:** security@boi-security-verify.com

## 2. Phishing Indicators in the Email Body

1. **Urgent / Threatening Language**
   - Phrases like *"TEMPORARILY SUSPENDED within 24 hours"* and *"permanent closure and loss of access to your funds"* create panic and push the user to act quickly without thinking.

2. **Request for Sensitive Information**
   - The email asks the user to "login with your Online Banking ID and Password".
   - Legitimate banks usually never ask you to confirm credentials via email links.

3. **Suspicious Link**
   - Shown link: `https://boi-security-verify.com/login`
   - Does **not** look like an official Bank of India domain.
   - Attackers often register similar-looking domains to trick users.

4. **Generic Greeting**
   - Starts with "Dear Customer" instead of the user's real name.
   - Real banks typically use your registered name.

5. **High Pressure / Time Limit**
   - *"within 24 hours"* and *"Failure to verify will result in permanent closure"* are common phishing tactics to create urgency.

## 3. Phishing Indicators in Email Headers

1. **Mismatch Between Display Name and Email Address**
   - Display name: `"Bank of India Support"`
   - Actual email: `noreply@boi-security.com`
   - Legit Bank of India emails should come from an official domain like `@bankofindia.co.in` (example).

2. **Suspicious Reply-To Address**
   - Reply-To: `support.boi@gmail.com`
   - A real bank will not use a free Gmail account for official support.

3. **Return-Path Different From From Address**
   - `Return-Path: security@boi-security-verify.com`
   - `From: noreply@boi-security.com`
   - Multiple different domains are involved (`boi-security.com`, `boi-security-verify.com`), which is suspicious.

4. **Received-SPF: Fail**
   - Header shows:
     - `Received-SPF: Fail (domain of boi-security-verify.com does not designate 203.0.113.45 as permitted sender)`
   - This means SPF validation failed — the sending server is **not authorized** to send emails for that domain.

5. **Non-Bank Sending Server**
   - `Received: from ... mail.random-server.net (203.0.113.45)`
   - Not a recognizable Bank of India mail server.

## 4. Social Engineering Techniques Used

1. **Fear & Urgency**
   - Threat of account suspension and loss of funds to scare the user.

2. **Authority Impersonation**
   - Pretends to be a trusted entity: "Bank of India Security Team".

3. **Link-Based Credential Theft**
   - Encourages the user to click a link and enter login credentials on a fake website.

## 5. How to Verify Legitimacy

- Manually type the official bank website URL into the browser instead of clicking email links.
- Check if the sender address domain exactly matches the official bank domain.
- Look up the bank's customer care number from their official website and confirm.
- Use email header analysis tools (e.g., online header analyzers) to check SPF/DKIM/DMARC.

## 6. Recommended Actions

- Do **not** click the link or download any attachments.
- Mark the email as **Spam / Phishing** in the email client.
- Report the email to:
  - Your bank's official email ID (from their website)
  - Your organization's IT/security team (if applicable)
- Educate other users to identify similar emails.

## 7. Conclusion

This email clearly shows multiple phishing characteristics:
- Urgency and threats
- Fake/suspicious domains
- Mismatched sender and reply-to addresses
- SPF fail in headers
- Request for sensitive login information

It should be treated as a phishing attempt and reported immediately.
