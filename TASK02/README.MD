### Scope
The API security testing was performed on OWASP crAPI (Completely Ridiculous API), an intentionally vulnerable application designed for API security testing and training.

The scope included identifying and testing API endpoints, analyzing HTTP requests and responses, and assessing common API security vulnerabilities, including:
- Broken Object Level Authorization (BOLA/IDOR)
- Broken Authentication
- Broken Function Level Authorization (BFLA)
- Excessive Data Exposure
- Improper Input Validation
- Security Misconfigurations

### Tools Used
- Postman
- BurpSuite
- Docker
- mitmweb
- mitm2swagger

### Methodology
- **API Reconnaissance** – Identify and map API endpoints, methods, parameters, and authentication mechanisms.
- **Traffic Analysis** – Capture and analyze API requests/responses using **mitmweb/Burp Suite**.
- **API Documentation** – Generate API specifications from captured traffic using **mitm2swagger**.
- **Authentication Testing** – Test login, session, and token-based authentication.
- **Authorization Testing** – Test for **BOLA/IDOR** and **BFLA**.
- **Input Validation Testing** – Test parameters and request bodies for injection and improper validation.
- **Business Logic Testing** – Test API workflows for logic and authorization flaws.
- **Information Disclosure Testing** – Check API responses and errors for sensitive information exposure.
- **Security Configuration Testing** – Review CORS, HTTP methods, headers, and other API security configurations.
- **Reporting** – Document vulnerabilities with evidence, impact, reproduction steps, and remediation recommendations.
