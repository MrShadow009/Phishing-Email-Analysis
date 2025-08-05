# 🛡️ Phishing Email Analysis — Cybersecurity Internship Project

> **Author:** Janaka Tejeswar Valluru  
> **Domain:** Cybersecurity  
> **Task:** Analyze a phishing email and identify key indicators of malicious intent using Kali Linux

---

## 🎯 Objective

The goal of this project is to perform a detailed analysis of a suspicious email and detect potential phishing indicators. The task is designed as part of a cybersecurity internship to strengthen real-world skills in email forensics, threat detection, and phishing awareness.

---

## 🧪 Tools & Environment

- 🐧 Kali Linux (terminal-based investigation)
- 🌐 [MXToolbox Email Header Analyzer](https://mxtoolbox.com/EmailHeaders.aspx)
- 🔍 WHOIS Lookup
- 📁 Raw Email Viewer (via `.eml` format)
- 🛡️ Google Safe Browsing Lookup

---

## 📂 Files in This Repository

| File Name                  | Description                                             |
|---------------------------|---------------------------------------------------------|
| `README.md`               | This professional summary of the project                |
| `phishing_analysis_task.txt` | Full step-by-step execution with commands and results |

---

## 💡 What You'll Learn

- How to identify phishing characteristics in emails
- Real-time analysis using Linux terminal tools
- Header spoofing and domain validation techniques
- Common phishing tactics (fear language, fake links, mismatched sender identity)
- Best practices in recognizing social engineering traps

---

## 🧠 Key Concepts Covered

- 📧 Email Spoofing
- 🔗 URL Mismatch Detection
- 🛑 Suspicious Header Analysis (SPF/DKIM failures)
- ⛔ Social Engineering & Threat Language
- ⚠️ Domain Reputation and WHOIS Validation

---

## 🔎 Sample Output Snapshot

```bash
Command: whois secure-paypal.com
Result: No match for domain "SECURE-PAYPAL.COM"
----------------------
SPF Status: FAIL
DKIM Status: FAIL
Link Mismatch: Text - https://paypal.com/verify | Actual - http://malicious-redirect.in
Urgency in Text: "Your account has been suspended..."
```

✅ **Conclusion:** Email marked as a phishing attempt due to multiple red flags.

---

## 📬 Final Thoughts

This project not only improves hands-on skills in email threat analysis but also provides a strong foundation in recognizing malicious intent in daily digital communication.

Feel free to ⭐ star this repo if you find it useful for your learning journey in cybersecurity!

---

## 📎 Related Links

- 🔗 [Email Header Analyzer - MXToolbox](https://mxtoolbox.com/EmailHeaders.aspx)
- 🔐 [Google Safe Browsing Lookup](https://transparencyreport.google.com/safe-browsing/search)
- 📚 [Phishing Email Examples - OpenPhish](https://openphish.com/)

---

> Made with 💻 on Kali Linux | Internship by Elevate Labs