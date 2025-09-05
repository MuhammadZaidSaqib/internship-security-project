# Web Application Security Hardening – Internship Project

This repository contains my internship project where I performed a **3-week security hardening exercise** on OWASP Juice Shop, a deliberately vulnerable Node.js application.

## 📌 Project Overview
- **Week 1 – Security Assessment**
  - Set up OWASP Juice Shop locally
  - Performed vulnerability scanning with OWASP ZAP
  - Manually tested for XSS and SQL Injection
  - Documented weak password storage and misconfigurations

- **Week 2 – Implementing Security Measures**
  - Added input validation with `validator.js`
  - Secured password storage using `bcrypt`
  - Implemented JWT-based authentication with `jsonwebtoken`
  - Enabled secure HTTP headers with `helmet`

- **Week 3 – Advanced Security & Reporting**
  - Ran penetration testing with `nmap`
  - Configured logging with `winston` (console + security.log file)
  - Created a Security Checklist of best practices
  - Compiled a detailed internship report (Word file)

## 🛠️ Tools & Libraries Used
- OWASP Juice Shop
- OWASP ZAP
- Nmap
- Node.js / Express
- validator, bcrypt, jsonwebtoken, helmet, winston

## 📂 Report
The full detailed report of all tasks is available in:
[docs/Cybersecurity_Internship_Report_With_TOC.docx](./docs/Cybersecurity_Internship_Report_With_TOC.docx)

## 🚀 How to Run
```bash
git clone https://github.com/yourusername/internship-security-project.git
cd internship-security-project
npm install
npm start
