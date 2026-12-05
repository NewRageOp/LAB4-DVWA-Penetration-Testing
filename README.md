\# LAB 4: Active Activity – Individual Web Penetration Testing



\## 1. Student Information



\*\*Name:\*\* MUHAMMAD NUR 'AZIM BIN MOHD ZAIDI



\*\*Class:\*\* VA-Ts. ADANI KAMAL



\*\*Practical:\*\* LAB 4 – Individual Web Penetration Testing



\## 2. Introduction



This practical was conducted to identify and test common web application vulnerabilities using Damn Vulnerable Web Application (DVWA). The testing was performed using Kali Linux as the attacker machine and DVWA as the vulnerable target application.



The main purpose of this practical was to understand how web vulnerabilities work, perform basic penetration testing and identify possible security risks.



\## 3. Target Setup (Victim)



\*\*Target Application:\*\* Damn Vulnerable Web Application (DVWA)



\*\*Target URL:\*\* http://127.0.0.1:4280



\*\*Deployment Method:\*\* Docker



\*\*Web Service:\*\* HTTP



\*\*Database:\*\* MariaDB



\*\*Security Level:\*\* Low



DVWA was downloaded from the official GitHub repository and installed using Docker Compose. Two containers were created, one for the DVWA web application and another for the MariaDB database.



The database was successfully initialised before the vulnerability testing started.



\## 4. Own Hosts (Attacker)



\*\*Operating System:\*\* Kali Linux



\*\*Hostname:\*\* kali



\*\*Network Interface:\*\* eth0



\*\*IPv4 Address:\*\* 192.168.0.16



\*\*Tools Used:\*\*

\- Kali Linux Terminal

\- Docker

\- Docker Compose

\- Firefox

\- DVWA



The Kali Linux machine was used to access and test the local DVWA application.



\## 5. Findings



\### Finding 1: SQL Injection (SQLi)



\*\*Affected Module:\*\* SQL Injection



\*\*Security Level:\*\* Low



\*\*Testing Payload:\*\*



`1' OR '1'='1' #`



\*\*Result:\*\*



The application returned multiple user records after the payload was submitted. This happened because the injected SQL condition changed the original query logic.



\*\*Root Cause:\*\*



The PHP source code directly inserted user input into the SQL query without using prepared statements.



\*\*Impact:\*\*



An attacker may be able to retrieve unauthorised information from the database.



\*\*Recommendation:\*\*



Use prepared statements and parameterised queries to prevent user input from changing SQL query logic.



\### Finding 2: Reflected Cross-Site Scripting (XSS)



\*\*Affected Module:\*\* XSS (Reflected)



\*\*Security Level:\*\* Low



\*\*Testing Payload:\*\*



`<script>alert('XSS Test')</script>`



\*\*Result:\*\*



The browser displayed a JavaScript alert after the payload was submitted. This confirmed that the application allowed the injected JavaScript to execute.



\*\*Root Cause:\*\*



The application displayed user input directly in the HTML response without proper output encoding.



\*\*Impact:\*\*



An attacker may execute unwanted JavaScript in another user's browser under certain conditions.



\*\*Recommendation:\*\*



Use proper HTML output encoding and validate user input before displaying it on the webpage.



\## 6. Limitations



1\. The testing was performed using DVWA at Low security level only.

2\. The assessment was limited to the selected web application.

3\. The testing was conducted in a local Docker environment.

4\. Only SQL Injection and Reflected XSS were tested and confirmed.

5\. Other vulnerabilities were not included in this assessment.



\## 7. Interpretation and Analysis



Based on the testing results, both SQL Injection and Reflected XSS were successfully demonstrated in DVWA.



SQL Injection happened because the application directly inserted user input into an SQL query. This allowed the query condition to be changed and multiple user records to be displayed.



For Reflected XSS, the application displayed the submitted input without proper output encoding. As a result, the browser executed the injected JavaScript.



These findings show that improper input handling can create security problems in web applications. Developers should use prepared statements for database queries and proper output encoding when displaying user input.



\## 8. Conclusion



In conclusion, this practical helped me understand how web application vulnerabilities can be identified and tested using DVWA.



I successfully demonstrated two vulnerabilities, which were SQL Injection and Reflected XSS. I also inspected the PHP source code to understand the causes of these vulnerabilities.



This practical improved my understanding of web application security and the importance of secure coding practices.



\## 9. References



\- DVWA Official GitHub Repository: https://github.com/digininja/DVWA

\- OWASP SQL Injection: https://owasp.org/www-community/attacks/SQL\_Injection

\- OWASP Cross-Site Scripting: https://owasp.org/www-community/attacks/xss/

