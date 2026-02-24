# CS305-Software-Security-Portfolio
SNHU CS-305 Software Security Portfolio – Artemis Financial Project

**Student:** Max Goudy  
**Artifact:** Practices for Secure Software Report (Project Two)

## Selected Artifact
[Artemis_Financial_Secure_Software_Report_MaxGoudy.pdf](Artemis_Financial_Secure_Software_Report_MaxGoudy.pdf)

## Reflection

Working on the Artemis Financial project, I focused on applying careful, step-by-step approaches to improve the security of their web application. Artemis Financial is a ficitonal financial consulting company that provides personalized investment and retirement planning services to clients. The company needed me to address important security issues in their web-based application that handles sensitive financial data, specifically around secure communications and ensuring data integrity during transmission.

I put significant effort into properly implementing the SHA-256 checksum functionality and configuring HTTPS with a self-signed certificate. I took time to understand why hashing is used for integrity verification while TLS handles confidentiality, and followed current NIST recommendations. Coding securely matters a great deal in this field because a single vulnerability can lead to data breaches, loss of client trust, and serious financial and legal consequences for the company. Strong security practices help protect both the clients’ information and the organization’s long-term success.

The most challenging part for me was working with certificate generation and the keystore configuration using the Java keytool utility, which required careful attention to detail. In contrast, performing the OWASP Dependency-Check scan and reviewing the results was especially useful because it gave me clear visibility into potential risks and helped confirm that my changes did not add new vulnerabilities.

I increased the layers of security through a defense-in-depth strategy by enabling HTTPS/TLS encrypted communications on port 8443 and adding a /hash REST endpoint that returns SHA-256 digests for integrity checking. In future projects, I would rely on tools such as OWASP Dependency-Check combined with OWASP Cheat Sheets to assess vulnerabilities and select appropriate mitigation techniques.

To verify that the refactored code remained both functional and secure, I conducted multiple rounds of testing: I started the application to confirm it only accepted HTTPS connections, accessed the new endpoint, validated the hash output against an independent SHA-256 calculator, and performed a complete manual code review looking for syntax, logic, and security issues. I also re-ran OWASP Dependency-Check to ensure no new vulnerabilities were introduced.

The key resources I used included Java’s built-in MessageDigest class, Oracle’s keytool, Maven with OWASP Dependency-Check, and documentation from NIST (FIPS 180-4) and OWASP. These are standard industry tools and practices that I plan to continue using in upcoming assignments.

This project provided me with a great opporunity for concrete work I could show future employers — specifically the completed secure software report and the refactored application demonstrating proper implementation of cryptographic controls, secure transport configuration, and thorough validation testing.