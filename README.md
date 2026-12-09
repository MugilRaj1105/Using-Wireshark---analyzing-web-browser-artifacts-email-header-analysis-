[# Using-Wireshark---analyzing-web-browser-artifacts-email-header-analysis
## AIM:
To use Wireshark to analyze web browser activities and inspect email headers from captured network traffic.
## Architecture Diagram:
```mermaid
flowchart TD
    A[User System] --> B[Web Browser]
    A --> C[Email Client]
    B --> D[Network Traffic]
    C --> D
    D --> E[Wireshark Capture Engine]
    E --> F[Protocol Decoders HTTP SMTP IMAP POP]
    F --> G[Browser Artifacts URLs Cookies Auth]
    F --> H[Email Headers Source IP Server Timestamps]
    G --> I[Findings and Reports]
    H --> I
```
## DESIGN STEPS:
### Step 1:
- Install Wireshark and ensure correct network adapter selection.
- Enable packet capturing for your active interface (Wi-Fi/Ethernet).

### Step 2:
**Web Browser Artifact Analysis**
- Open a browser and visit websites with login forms (use dummy credentials).
- In Wireshark, filter traffic with:
    - ```http``` for normal HTTP requests
    - ```http.cookie``` for cookies
    - ```http.authbasic``` for basic authentication
- Identify:
    - URLs visited
    - GET/POST requests
    - Cookies & session IDs
    - Credentials (if plaintext HTTP is used)
### Step 3:
- Capture email traffic by sending/receiving emails (dummy mail server or provided PCAP).
- Use filters:
    - ```smtp``` (Simple Mail Transfer Protocol)
    - ```pop``` / ```imap``` (for received mail)
- Inspect email headers:
    - Source IP
    - Mail server hostname
    - Timestamps
    - Possible forged headers
## PROGRAM:
```mermaid
flowchart TD
    A[Start Wireshark Capture] --> B[Generate Traffic: Web Browsing & Emails]
    B --> C[Apply Protocol Filters: HTTP/SMTP/IMAP/POP]
    C --> D[Extract Browser Artifacts: URLs, Cookies, Credentials]
    C --> E[Analyze Email Headers: Source, Server, Metadata]
    D --> F[Save Findings]
    E --> F[Save Findings]
    F --> G[Generate Digital Forensic Report]
```

## OUTPUT:
Captured Web Activity and Email Header Information

### Packets Captured
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/2fa7ff6b-bb22-426e-998c-311a952d1e56" />


###  HTTPS Traffic Filering

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/c9cd2825-ab5b-46d9-b214-be9b1f5cf360" />

### TCP Stream Follow up
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/1d5d210e-9218-4bc6-a5aa-65675e199fe7" />

### DNS Query 
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/cd61f5cc-78c3-48c0-b3fb-0435405144be" />

### DNS Query Follow-up and responses
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/66282c36-ec83-4ce7-abec-2c6bd3462095" />


### SMTP Filtering
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/c3aa7480-90d0-40c9-9d5d-07bc400f0cb2" />


### IMAP Filtering
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/bfcd9ec7-2d4d-4c72-a34e-84c1b6c8f0e1" />

### POP3 Filtering
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/d9fb7c5e-cdb7-4347-bc6f-14a0ffe2bed2" />


## RESULT:
Web browser artifacts and email headers were successfully analyzed using Wireshark.

](https://github.com/MugilRaj1105/Network-traffic-capture-and-analysis-with-Wireshark-)
