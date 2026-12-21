# Ivan | Security Operations

**Warsaw, Poland · Open to SOC Analyst (L1) roles**

I investigate Windows alerts and suspicious emails. In my home lab, I reproduce suspicious activity, trace it through the logs, and retest Wazuh rules to see what an analyst would actually receive.

## Featured project · [Active Directory detection lab](https://github.com/Ivaniuw/active-directory-attack-detect)

During a Kerberoasting simulation, Wazuh received and decoded Windows event **4769**, but the dashboard showed no alert. I traced the gap to a built-in rule that assigned level 0 to remote requests. I wrote rule `100150` and repeated the simulation. The retest produced **49 level-12 alerts**.

Password spraying presented the opposite problem. After I tuned the suppression window on rule `100140`, the same lab scenario generated **one alert instead of 123**.

[Review the Wazuh rules](https://github.com/Ivaniuw/active-directory-attack-detect/blob/HEAD/rules/local_rules.xml) · [Compare detection results](https://github.com/Ivaniuw/active-directory-attack-detect#detections)

## Selected investigations and tools

### [Windows alert triage](https://github.com/Ivaniuw/soc-homelab)

I monitored a Windows 11 endpoint with Sysmon and Wazuh. Of seven high-severity alerts I investigated, six were false positives and one correctly identified benign activity. I documented the findings and tuned a recurring false positive from level 15 to level 3.

### [Phishing investigation · Report in Polish](https://github.com/Ivaniuw/soc-writeups/blob/HEAD/analiza-phishingu-google-cloud-storage.md)

I examined a real phishing email that used Google Cloud Storage. I checked the SPF and DKIM results, investigated a spoofed HELO hostname, and traced the redirect chain to document how the campaign concealed its destination.

### [Phishing Analyzer · Python](https://github.com/Ivaniuw/phishing-analyzer)

I built a tool that turns a reported `.eml` file into a Markdown ticket. It compares sender identities, extracts and defangs indicators, and hashes attachments without opening them. Python rules determine the verdict and map findings to MITRE ATT&CK. An optional local model drafts the analyst summary.

[Browse the 19 tests](https://github.com/Ivaniuw/phishing-analyzer/tree/HEAD/tests) · [Read more SOC write-ups](https://github.com/Ivaniuw/soc-writeups)
