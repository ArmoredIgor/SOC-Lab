# SOC-Lab

## Objective

The SOC Lab project aims to establish a controlled environment to monitor and analyze real-time alerts. The primary focus was to identify and document critical events such as suspicious emails and attachments and to create detailed case reports based on your observations to help your team understand the full scope of alerts and malicious activity. 

### Skills Learned


- Advanced understanding of SIEM concepts and practical application.
- Proficiency in analyzing and interpreting alert logs.
- Enhanced knowledge of network protocols and security vulnerabilities.
- Development of critical thinking and problem-solving skills in cybersecurity.

### Tools Used


- Security Information and Event Management (SIEM) system for log ingestion and analysis.
- Email: Email logs containing message metadata and conversation history, providing insights into internal and external communications within the company.
- Webserver (ModSecurity Audit Log): Web application firewall (WAF) logs from the company webserver, capturing HTTP request details, potential attacks, and rule violations.

## Steps
 STEP 1: Use TryHackMe Alert Page
 
 <img width="2514" height="1276" alt="Screenshot 2026-08-02 145312" src="https://github.com/user-attachments/assets/5c32ce9f-c5b1-46a0-af7e-fea89dc1e438" />

 STEP 2: Assign Alert

 <img width="2504" height="1282" alt="Screenshot 2026-08-02 145426" src="https://github.com/user-attachments/assets/e65b5b95-9b13-40dc-899b-941a4b6939b9" />
Here i assigned the phishing alert to myself 

STEP 3: Check Link in email

<img width="2509" height="1281" alt="Screenshot 2026-08-02 145712" src="https://github.com/user-attachments/assets/a3c30b11-1153-4c9b-953f-8b8c24fc263f" />

Here i used TryDetectThis to see if the link is malicious and the link came back as clean

STEP 4: Check Splunk

<img width="2519" height="1278" alt="Screenshot 2026-08-02 145750" src="https://github.com/user-attachments/assets/04bae9f7-e874-418b-819f-af10a3e4bec5" />

Here i used splunk to check the logs to see if the user clicked on the link in the email and i saw that they did not.

STEP 5: Write the report

<img width="2510" height="1278" alt="Screenshot 2026-08-02 145857" src="https://github.com/user-attachments/assets/a13ce0d6-b399-4637-ac73-cae20909ef8b" />

Here i wrote up a report about my findings and how and why i decided that it was a false positive.

What i learned:
I learned how to navigate an alert system interface, and how to check alerts, assign them to myself and how to verify if the alert was a true or false positive. I also learned what it would be like to be SOC analyst. 

