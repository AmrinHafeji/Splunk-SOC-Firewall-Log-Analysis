\# Splunk SOC Analyst Project – Firewall Log Analysis



\## Project Overview

This project demonstrates hands-on SOC Analyst skills using Splunk Enterprise. I analysed firewall logs to identify network activity, investigate suspicious URLs, and understand allowed and blocked traffic.



\## Project Objectives

\- Analyse firewall logs using Splunk.

\- Identify top source IP addresses.

\- Investigate suspicious network connections.

\- Analyse allowed and blocked firewall traffic.

\- Identify potential phishing indicators.

\- Prepare a SOC investigation report.



\## Tools \& Technologies

\- Splunk Enterprise

\- Splunk Search Processing Language (SPL)

\- Firewall Logs

\- Kali Linux

\- Networking Fundamentals

\- SOC Investigation Techniques



\## Investigation Summary



\### 1. Potential Phishing Indicator

\- Source IP: `10.20.2.25`

\- Destination IP: `45.148.10.131`

\- URL: `https://m1crosoftsupport.co/login`

\- Firewall Action: Allowed

\- Protocol: TCP

\- Port: 443



\*\*Finding:\*\* The domain resembles Microsoft but uses the number `1` instead of the letter `i`. It was identified as a potential phishing or typosquatting indicator.



\### 2. Blocked URL Investigation

\- Source IP: `10.20.2.17`

\- Destination IP: `67.199.248.11`

\- URL: `http://bit.ly/3sHkX3da12340`

\- Firewall Action: Blocked

\- Protocol: TCP

\- Port: 80



\*\*Finding:\*\* The firewall blocked the connection using the `Blocked Websites` rule.



\## SPL Queries

I practised 22 SPL queries, including:



\- Total event analysis

\- Events by sourcetype

\- Source IP analysis

\- Destination IP analysis

\- Firewall allowed and blocked traffic

\- Suspicious URL investigation

\- Network activity timeline

\- Blocked traffic investigation

\- Device comparison



See the complete queries in the `spl-queries/` folder.



\## Project Structure



```text

Splunk-SOC-Project/

│

├── README.md

├── screenshots/

├── spl-queries/

│   └── 01-to-22-spl-queries.md

│

└── reports/

&#x20;   └── 23-soc-firewall-investigation-report.md

```



\## Skills Practised

\- SIEM Monitoring

\- Splunk SPL

\- Firewall Log Analysis

\- Network Traffic Investigation

\- IP Address Analysis

\- Suspicious URL Identification

\- Phishing Investigation

\- SOC Documentation and Reporting



\## Final Conclusion

During this practical investigation, I identified a potential phishing URL that was allowed by the firewall and a shortened URL connection that was blocked.



The findings demonstrate how Splunk can help SOC Analysts investigate network events and identify suspicious activity.



\*\*Note:\*\* These are lab findings. The available firewall logs do not confirm a successful phishing attack or device compromise.



