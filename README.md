# CS 305 – Software Security

## Artemis Financial Project Reflection

### Client and Software Requirements

Artemis Financial is a financial services company that provides financial planning services to its clients. The company wanted to improve the security of its software application to better protect sensitive financial information. My responsibility was to identify existing security vulnerabilities, recommend appropriate mitigation techniques, and implement security enhancements that supported secure communication and data integrity.

### Identifying Vulnerabilities and the Importance of Secure Coding

One thing I did well was combining manual code reviews with automated vulnerability assessments. This allowed me to identify potential security concerns within the source code while also identifying known vulnerabilities within third-party dependencies. Coding securely is important because even a small vulnerability can expose sensitive information or compromise an entire application. Software security adds value to a company by protecting customer information, maintaining customer trust, reducing financial and reputational risks, and supporting business continuity.

### Challenges and Learning Experiences

One of the most challenging parts of the vulnerability assessment was interpreting the OWASP Dependency-Check reports and determining which vulnerabilities required mitigation. I also encountered difficulties updating the vulnerability database and configuring HTTPS communication. Working through these challenges helped me develop stronger troubleshooting skills and better understand the importance of reviewing security assessment results rather than relying solely on automated tools.

### Increasing Layers of Security

I increased the application's layers of security by implementing SHA-256 checksum verification, generating a self-signed certificate, configuring HTTPS communication, and using an environment variable to protect the keystore password. These measures addressed different areas of security rather than relying on a single security mechanism. In the future, I would continue using OWASP Dependency-Check, manual code reviews, the National Vulnerability Database, and industry-standard security guidelines to assess vulnerabilities and determine appropriate mitigation techniques based on their severity and potential impact.

### Functional and Security Testing

To ensure the application remained functional after refactoring, I manually reviewed the Java source code, HTTPS configuration, and Maven configuration. I successfully executed the application in Eclipse and verified that the checksum was generated and displayed through the HTTPS endpoint. I also performed a secondary dependency-check assessment and compared the results with the initial assessment. The reported vulnerability totals remained unchanged, supporting that the security enhancements did not introduce additional reported dependency vulnerabilities. However, existing vulnerabilities still require mitigation, and future assessments should use current vulnerability data.

### Resources, Tools, and Coding Practices

Throughout this course, I gained experience using Eclipse, Maven, OWASP Dependency-Check, Java Keytool, and Java's built-in MessageDigest library. I also developed a better understanding of cryptographic algorithms, certificate management, vulnerability suppression, secure credential management, and layered security. These tools and practices will be valuable in future coursework and throughout my career, particularly when evaluating software security and identifying potential risks before deployment.

### Demonstrating Skills to Future Employers

I would show future employers my completed Artemis Financial Practices for Secure Software Report because it demonstrates my ability to assess software vulnerabilities, implement security enhancements, troubleshoot technical issues, and verify application functionality. This project also demonstrates my ability to document technical findings and explain the reasoning behind security decisions. As someone pursuing a career in cybersecurity and systems administration, I believe these skills will be valuable when protecting organizational systems, identifying vulnerabilities, and maintaining secure software environments.
