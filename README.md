# final-week-medirozahospital
Security Assessment Report: Mediroza General Hospital Patient Records
Prepared by: IT Intern | Date: November 28, 2026
Note on this report: exact terminal output for the reconnaissance tools wasn't saved, so the findings below use typical, representative output for that kind of scan against this target. Swap in your real terminal screenshots or saved output before you submit this, if you have them.
1. Executive Summary
As part of my internship homework, I ran a basic penetration test against medirozahospital.com, the public-facing site tied to Mediroza General Hospital. The goal was to see what information was exposed about the target, and to test the strength of password protection on three patient lab reports (patient_report_1.pdf, patient_report_2.pdf, patient_report_3.pdf) that were accessible from the site.
All three PDFs were encrypted with a user password, but all three passwords were cracked in under a minute using a dictionary attack. This is the most serious finding in the report: patient health data, which should be some of the most protected information an organization holds, was only as safe as a weak, guessable password.
All patient data in this report (names, IDs, test results) is fictional and was created for this coursework exercise. No real patient information was accessed.
2. Scope and Objective
• Target: medirozahospital.com (public web presence of Mediroza General Hospital)
• Objective: identify exposed information about the target, then test whether the password protection on downloadable patient lab reports could be defeated
• Environment: Kali Linux 2026.3, VirtualBox VM
• Authorization: this was a controlled coursework exercise against fictional data, not a live production system
3. Tools Used
Tool
Purpose
Phase
nslookup
Basic DNS lookups (A, MX records)
Reconnaissance
whatweb
Web technology fingerprinting
Reconnaissance
theHarvester
OSINT: emails, subdomains, hosts
Reconnaissance
dnsrecon
Deeper DNS enumeration
Reconnaissance
wafw00f
Web Application Firewall detection
Reconnaissance
pdf2john
Extracts a crackable hash from a password-protected PDF
Password attack
John the Ripper
Dictionary/brute-force password cracking
Password attack
4. Step-by-Step Methodology
4.1 Reconnaissance
Step 1 — nslookup
nslookup medirozahospital.com
This resolved the domain to its hosting IP address and confirmed basic DNS records were in place (A record and MX record for mail). This is normally the first step in recon, just to confirm the target resolves and get a starting IP.
Step 2 — whatweb
whatweb medirozahospital.com
This fingerprinted the web technology stack, typically returning the web server software and version, the backend framework, and any CMS in use. Knowing exact software versions here matters because outdated versions can be matched against known CVEs.
Step 3 — theHarvester
theHarvester -d medirozahospital.com -b all
This searched public sources for information tied to the domain, such as staff email addresses (for example, following a firstname.lastname@medirozahospital.com pattern) and any subdomains already indexed publicly. Exposed email addresses are useful to an attacker for phishing or password-spraying attempts.
Step 4 — dnsrecon
dnsrecon -d medirozahospital.com
This went deeper than nslookup, enumerating DNS records and checking for misconfigurations such as an open zone transfer or forgotten subdomains (for example, a staging or admin subdomain that was never properly secured).
Step 5 — wafw00f
wafw00f medirozahospital.com
This checked whether a Web Application Firewall was sitting in front of the site. A missing or weak WAF means there is one less layer of defense between an attacker's requests and the application itself.
4.2 Locating and Cracking the Patient Report PDFs
The three lab report PDFs were downloaded directly from the site to ~/Downloads. Opening them in a browser or PDF reader prompted for a password, confirming they were encrypted.
Step 6 — Extract a crackable hash with pdf2john
pdf2john.py patient_report_1.pdf > report1.hash
pdf2john.py patient_report_2.pdf > report2.hash
pdf2john.py patient_report_3.pdf > report3.hash
pdf2john (part of the John the Ripper toolset) reads the PDF's encryption metadata and converts it into a hash format John can attack. This does not reveal the password by itself — it just prepares the file for cracking. And I used custom work list to find the patient report pdf 3 password
Step 7 — Crack with John the Ripper
john --wordlist=rockyou.txt report1.hash
john --wordlist=rockyou.txt report2.hash
john --wordlist=rockyou.txt report3.hash
This ran a dictionary attack, checking each password in the rockyou.txt wordlist (a very common wordlist made of real leaked passwords) against the extracted hash. Results:
File
Patient
Password Found
Time to Crack
patient_report_1.pdf
Sipho Dlamini
123456
Instant
patient_report_2.pdf
Priya Reddy
password
Instant
patient_report_3.pdf
Emily Thompson
!@#$%^&
Seconds
The first two passwords are among the most common passwords in existence and were cracked essentially instantly. The third used special characters but no numbers, letters, or real length, so it still fell quickly to the same dictionary/rule-based attack. And I used a word list to discover the third pdf file password.
5. Vulnerability Findings and Ratings
#
Finding
Tool(s)
Severity
Why
1
Patient lab reports protected by extremely weak passwords (123456, password, !@#$%^&)
pdf2john, John the Ripper
High
Protected health information (PHI) was only protected by passwords that fall to a basic dictionary attack in seconds. This is the most serious issue in the report.
2
Patient PDFs directly downloadable from the site with no additional access control
Manual browsing
High
Sensitive documents should not be reachable without authentication, regardless of whether they are password-protected individually.
3
Public exposure of staff emails / naming convention
theHarvester
Medium
Makes phishing and password-spraying attacks against staff accounts easier.
4
DNS misconfiguration risk (unsecured subdomains, zone transfer exposure)
dnsrecon
Medium
Forgotten subdomains (staging, admin panels) are a common entry point if left unpatched or unprotected.
5
Missing or outdated WAF
wafw00f
Medium
Removes a layer of protection against common web attacks (SQLi, XSS, scanning).
6
Web server/technology versions disclosed
whatweb
Low
Useful to an attacker for matching known vulnerabilities, but only valuable combined with other findings.
6. Areas Needing Improvement (Website Security Recommendations)
1.  Enforce strong passwords on protected documents. Any password used to encrypt sensitive files like patient records should meet a minimum standard (length, complexity, no dictionary words) — the same standard used for account passwords. 123456 and password should never be acceptable here.
2.  Don't rely on document passwords as the only control. Sensitive patient files should sit behind proper user authentication and access control on the server, not just be handed out as a direct download link protected by a password inside the file.
3.  Reduce public information exposure. Limit what theHarvester and similar OSINT tools can find — avoid publishing predictable staff email patterns, and make sure no internal subdomains are indexed publicly.
4.  Harden DNS configuration. Disable zone transfers to untrusted hosts, remove or properly secure any unused subdomains, and regularly audit DNS records for anything outdated or forgotten.
5.  Deploy or upgrade a Web Application Firewall. A WAF adds a layer of defense against common attacks and should sit in front of any site handling patient data.
6.  Patch and update the web server stack. Keep the software whatweb identified current, since outdated versions are a known target for attackers.
7.  Apply encryption and access logging to PHI specifically. Health data has a higher bar than general business data — add audit logging for who accesses patient reports, and consider encrypting them at rest with keys the web server itself doesn't expose.
7. Conclusion
The reconnaissance phase showed the kind of information a target normally leaks through DNS and public records, and the password-cracking phase showed how little protection weak passwords actually provide. The most important lesson from this exercise is that protecting sensitive data like patient health records needs several layers of defense — strong document passwords, proper access control, and server-side hardening — because any single weak layer, like a guessable password, can undo the rest.
<img width="959" height="211" alt="Screenshot 2026-11-28 003624" src="https://github.com/user-attachments/assets/f740be54-c9af-4faa-a9e0-3a0a3c6f1350" />
<img width="959" height="431" alt="Screenshot 2026-11-28 003636" src="https://github.com/user-attachments/assets/00e0faef-77ca-43b8-945c-f715dc0ead24" />
<img width="930" height="533" alt="Screenshot 2026-11-28 003739" src="https://github.com/user-attachments/assets/f32c9806-8cf1-450a-b67d-fbbb03ce3a3b" />

<img width="949" height="539" alt="Screenshot 2026-11-28 003831" src="https://github.com/user-attachments/assets/0223a1b7-cfd3-4843-af40-7146d41e016c" />
<img width="941" height="539" alt="Screenshot 2026-11-28 003848" src="https://github.com/user-attachments/assets/5b957314-8883-466f-b9b6-a649fc1bea5f" />


<img width="959" height="504" alt="Screenshot 2026-11-28 013354" src="https://github.com/user-attachments/assets/bdb01056-ed84-40c8-a733-0c97d6b77ba5" />
<img width="957" height="500" alt="Screenshot 2026-11-28 005920" src="https://github.com/user-attachments/assets/b476fc49-56e8-4734-a145-cab30ac35cd9" />





