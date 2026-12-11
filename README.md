# Phishing Email Analysis: PayPal Impersonation

**A SOC-style investigation of a suspicious "account suspension" email: header authentication, sender infrastructure, content red flags, verdict and response actions.**

![Email Security](https://img.shields.io/badge/Focus-Email_Security-ea4335?style=flat-square)
![SPF DKIM DMARC](https://img.shields.io/badge/Checked-SPF_%7C_DKIM_%7C_DMARC-1f6feb?style=flat-square)
![MITRE](https://img.shields.io/badge/MITRE-T1566.002-E20000?style=flat-square)

---

## Verdict

> **Malicious: credential-phishing attempt impersonating PayPal.** Recommended action: block sender domain, purge from mailboxes, report to the brand, notify users.

| | |
|---|---|
| **Files** | [`phishing_email.txt`](phishing_email.txt) (body) · [`email_headers.txt`](email_headers.txt) (headers) |
| **Tools** | MXToolbox Email Header Analyzer, manual header review, safe link inspection (hover, no clicks) |
| **Technique** | [T1566.002 Phishing: Spearphishing Link](https://attack.mitre.org/techniques/T1566/002/) |

## 1. Header analysis

```
Return-Path: <support@paypa1.com>
Received: from unknown (HELO mail.secure-paypa1.com) (197.210.45.123)
Authentication-Results: mx.example.com; spf=fail; dkim=fail; dmarc=fail
From: "PayPal Security" <support@paypa1.com>
Subject: Urgent Action Required: Account Suspension Notice
```

| Field | Observation | Meaning |
|---|---|---|
| SPF | **fail** | Sending IP 197.210.45.123 is not authorised for the domain |
| DKIM | **fail** | No valid signature; content could be forged or altered |
| DMARC | **fail** | Message fails the domain's alignment policy |
| From / Return-Path | `paypa1.com` (digit **1** instead of letter **l**) | Typosquatted look-alike domain |
| HELO | `mail.secure-paypa1.com`, host "unknown" | No reverse DNS; not PayPal infrastructure |
| Origin | 197.210.45.123, geolocated outside PayPal's mail network | Geographic and infrastructure mismatch |

## 2. Content analysis

| Indicator | Example | Why it's suspicious |
|---|---|---|
| Urgency / threat | "Your account will be suspended in 24 hours" | Pushes the reader to act before thinking |
| Deceptive link | "Verify Now" → `http://secure-paypa1.com/account-update` | Display text hides a look-alike domain, plain HTTP |
| Brand impersonation | Display name "PayPal Security" | Trust borrowed from a real brand |
| Grammar errors | "account is on suspended" | Unlikely in genuine corporate mail |

## 3. IOCs

| Type | Value |
|---|---|
| Domain | `paypa1.com`, `secure-paypa1.com` |
| URL | `http://secure-paypa1.com/account-update` |
| IP | `197.210.45.123` |
| Sender | `support@paypa1.com` |

## 4. Response actions

1. Do not click links, open attachments or reply.
2. Block the sender domain and URL at the email gateway and web proxy.
3. Search mail logs for other recipients and purge matching messages.
4. If anyone clicked: reset their credentials, enforce MFA, review sign-in logs.
5. Report to PayPal (`phishing@paypal.com`) and mark as phishing in the mail client.
6. Use the sample in security-awareness training.

## Key takeaways

- Three authentication failures together (SPF + DKIM + DMARC) are a strong signal on their own.
- Look-alike domains (`paypa1` vs `paypal`) are easy to miss in the display name; always read the actual address.
- Hovering over links without clicking is a safe first step; sandbox tools such as urlscan.io are the next.

---

**[Rajul Gupta](https://github.com/rajul97)** · Cyber Security Internship task, August 2025
