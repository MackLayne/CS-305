# CS-305

Artemis Financial Vulnerability Assessment

Project Overview

Artemis Financial is a financial consulting company that develops personalized financial plans for customers, including savings, retirement investments, and insurance. Because the company handles sensitive financial and personal information, protecting its software and customer data is essential.

The purpose of this project was to conduct a vulnerability assessment of Artemis Financial's existing software application, identify potential security weaknesses, and develop recommendations to reduce security risks. The assessment focused on application security, RESTful API security, cryptography, client/server communication, input validation, code quality, and third-party software dependencies.

Reflection

Client and Software Requirements

Artemis Financial was my client for this project. The company needed assistance identifying vulnerabilities within its existing software and improving the security of its application. Since the application handles sensitive financial and personal information, the primary requirements involved protecting customer data, maintaining secure communication between clients and the server, and reducing the risk of unauthorized access, data exposure, and other security threats.

Identifying Vulnerabilities and the Importance of Secure Coding

One thing I did well during this project was examining the application from multiple security perspectives rather than focusing on only one type of vulnerability. I performed a manual assessment of the source code and identified issues involving hardcoded database credentials, missing authentication and authorization, insufficient financial transaction validation, exposure of customer account information, and insecure error handling.

I also used OWASP Dependency-Check to perform a static analysis of the application's third-party dependencies. The scan identified 13 vulnerable dependencies out of 23 unique dependencies, with 290 reported vulnerability entries. I organized the findings by severity and developed recommendations to address the most significant risks.

Secure coding is important because software vulnerabilities can expose sensitive customer information, create opportunities for unauthorized access, and result in financial and reputational damage. For a financial consulting company like Artemis Financial, protecting customer information is essential to maintaining trust and reliable business operations. Secure software development helps reduce these risks while supporting the company's long-term success.

Challenges and Learning Experiences

One of the most challenging parts of the vulnerability assessment was interpreting the results from OWASP Dependency-Check and understanding how individual vulnerabilities could affect the application. Some dependencies contained multiple reported CVEs, and determining the potential impact of those findings required additional research.

I also found the manual code review helpful because it allowed me to identify security weaknesses that were not limited to third-party dependencies. Examining individual Java classes and methods helped me understand how seemingly small coding decisions, such as exposing account information or accepting unvalidated financial transactions, can create larger security risks.

Increasing Layers of Security

I developed a mitigation plan that addressed multiple layers of application security. My recommendations included removing hardcoded database credentials, implementing Spring Security for authentication and authorization, validating financial transactions, protecting customer account information, improving error handling, and configuring encrypted database communication through TLS.

I also recommended replacing the evaluation of untrusted user input as Spring Expression Language (SpEL) expressions with safer input-handling practices to reduce the risk of expression injection.

In the future, I would continue using OWASP Dependency-Check, the National Vulnerability Database (NVD), and OWASP security guidelines to assess vulnerabilities. I would prioritize remediation based on vulnerability severity, exploitability, potential business impact, and compatibility with the existing application.

Ensuring Functionality and Security

During the assessment, I reviewed the application's source code and used static vulnerability scanning to identify potential security weaknesses without relying exclusively on manual inspection. I also considered how recommended security improvements could affect the application's existing functionality.

To verify future security improvements, I would rebuild and test the application after implementing changes, perform functional testing to ensure existing features still work, and run OWASP Dependency-Check again to identify any remaining or newly introduced vulnerabilities. This combination of testing and vulnerability scanning would help ensure that security improvements do not negatively affect application functionality.

Resources, Tools, and Coding Practices

Some of the most useful tools and resources I used during this project included Java, Spring Boot, Maven, OWASP Dependency-Check, the National Vulnerability Database, and OWASP security documentation.

I also gained experience reviewing Java source code, evaluating third-party dependencies, researching CVEs, categorizing vulnerabilities by severity, and developing mitigation recommendations.

These resources and practices will be useful in future development projects because they provide a structured approach to identifying security weaknesses, evaluating potential risks, and making informed decisions about software security.

Showcasing My Work to Future Employers

I would showcase my completed Artemis Financial Vulnerability Assessment Report as an example of my ability to evaluate an existing software application, identify security vulnerabilities, research potential threats, and communicate technical findings through a structured assessment.

This project demonstrates my understanding of secure software development, vulnerability analysis, dependency management, risk assessment, and mitigation planning. It also shows my ability to use industry-recognized security tools and translate technical findings into practical recommendations that support an organization's security goals.
