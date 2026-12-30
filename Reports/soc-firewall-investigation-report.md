\# SOC Firewall Investigation Report



\*\*Project:\*\* Splunk SOC Analyst – Firewall Log Investigation  

\*\*Analyst:\*\* Amrin Hafeji  

\*\*Investigation Date:\*\* 30 December 2026  

\*\*Tool:\*\* Splunk Enterprise  

\*\*Log Source:\*\* Firewall Logs



\## 1. Objective



The objective of this investigation was to analyse firewall logs using Splunk, identify suspicious network activity, investigate potentially malicious URLs, and examine allowed and blocked network connections.



\## 2. Environment and Tools



\- Splunk Enterprise

\- Search \& Reporting

\- Search Processing Language (SPL)

\- Firewall Logs

\- Kali Linux



\## 3. Investigation Findings



\### Finding 1: Potential Phishing URL



| Field | Details |

|---|---|

| Source IP | 10.20.2.25 |

| Destination IP | 45.148.10.131 |

| URL | https://m1crosoftsupport.co/login |

| Destination Port | 443 |

| Protocol | TCP |

| Action | Allowed |

| Rule | Allow-Internet |



\*\*Analysis:\*\*



The domain resembles Microsoft but uses the number `1` instead of the letter `i`. This is a potential typosquatting or phishing indicator.



The firewall allowed the connection. Further investigation is required to determine whether the user entered credentials or downloaded anything.



\### Finding 2: Blocked Shortened URL



| Field | Details |

|---|---|

| Source IP | 10.20.2.17 |

| Destination IP | 67.199.248.11 |

| URL | http://bit.ly/3sHkX3da12340 |

| Destination Port | 80 |

| Protocol | TCP |

| Action | Blocked |

| Rule | Blocked Websites |



\*\*Analysis:\*\*



The device attempted to access a shortened URL. The firewall blocked the connection using its configured security rule.



The destination behind the shortened URL has not been verified.



\## 4. Firewall Traffic Summary



Initial Action summary:



| Action | Events |

|---|---:|

| Allowed | 41 |

| Blocked | 1 |

| Total | 42 |



\*\*Data validation note:\*\* A later source-IP aggregation showed 44 allowed and 1 blocked event. This differs from the initial summary. The discrepancy must be checked before publishing final dataset-wide counts.



\## 5. Investigation Timeline



\- 13:24:31 – Device 10.20.2.17 accessed Google.

\- 13:26:53 – Device 10.20.2.17 attempted to access a shortened URL; firewall blocked it.

\- 13:29:06 – Device 10.20.2.25 accessed a potential Microsoft-lookalike login URL; firewall allowed it.

\- 13:30:07 – Device 10.20.2.25 accessed Google.



\## 6. Recommended SOC Actions



1\. Investigate the suspicious domain using approved threat-intelligence tools.

2\. Review endpoint security logs for device 10.20.2.25.

3\. Check browser history and DNS logs.

4\. Determine whether credentials were submitted.

5\. Investigate the shortened URL safely using approved security tools.

6\. Monitor both devices for further suspicious activity.

7\. Follow the organisation's incident response procedure.



\## 7. Skills Demonstrated



\- Splunk SIEM monitoring

\- SPL query writing

\- Firewall log analysis

\- Source and destination IP investigation

\- Allowed and blocked traffic analysis

\- Suspicious URL identification

\- Phishing investigation

\- Security incident documentation



\## 8. Final Conclusion



The investigation identified two noteworthy network events:



\- A potential phishing or typosquatting URL accessed by device 10.20.2.25, with the connection allowed.

\- A shortened URL connection attempted by device 10.20.2.17, with the connection blocked.



These findings indicate suspicious activity requiring further investigation. The available firewall logs do not establish successful phishing, credential theft, malware infection, or device compromise.



\*\*Investigation Status:\*\* Suspicious activity identified – further investigation required.



\*\*Project Type:\*\* Hands-on SOC Analyst Lab

