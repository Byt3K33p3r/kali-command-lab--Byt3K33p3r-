# OPERATION COMPASS

**Name:** Dharwyn Avy Adveno Calma
**GitHub username:** Byt3K33p3r 
**Environment used:** Practice Terminal

**Gateway IP:** 192.168.56.1

**scanme.nmap.org IP:** 45.33.32.156

**Open ports found:**
- 22/tcp – SSH
- 80/tcp – HTTP
- 9929/tcp – nping-echo
- 31337/tcp – tcpwrapped

**Decoded flag:**  
FLAG{Kali_Linux_Master}

**Decoded bonus message:**  
You can reset, refocus, readjust, and restart as many times as you need to keep moving forward.

**Problems met and fixes:**
1. Encountered command syntax errors and incorrect file paths. Fixed them by reviewing the commands and checking the correct directory using `pwd` and `ls`.
2. Some files needed proper permissions and organization. Fixed them using `chmod`, `mv`, and `cp`.

**Practice Terminal users:**  
Paste the complete contents of `final_report.txt` and `FINAL_REPORT_CLIENT.txt` below.

`final_report.txt`
=== OPERATION COMPASS FINAL REPORT ===
Analyst host: kali
Lab IP: 192.168.56.10 
Gateway: 192.168.56.1
Target: scanme.nmap.org
Target IP: 45.33.32.156
--- Open ports ---
22/tcp open ssh
80/tcp open http
9929/tcp open nping-echo
31337/tcp open tcpwrapped
--- HTTP headers ---
HTTP/1.1 200 OK
Date: Tue, 22 Dec 2026 07:07:01 GMT
Server: Apache/2.4.7 (Ubuntu)
Accept-Ranges: bytes
Vary: Accept-Encoding
--- Packets captured ---
20
--- Decoded flag ---
FLAG{Kali_Linux_Master}
=== END ===

`FINAL_REPORT_CLIENT.txt`
=== OPERATION COMPASS FINAL REPORT ===
Analyst host: kali
Lab IP: x.x.x.x 
Gateway: x.x.x.x
Target: scanme.nmap.org
Target IP: x.x.x.x
--- Open ports ---
22/tcp open ssh
80/tcp open http
9929/tcp open nping-echo
31337/tcp open tcpwrapped
--- HTTP headers ---
HTTP/1.1 200 OK
Date: Tue, 22 Dec 2026 07:07:01 GMT
Server: Apache/2.4.7 (Ubuntu)
Accept-Ranges: bytes
Vary: Accept-Encoding
--- Packets captured ---
20
--- Decoded flag ---
FLAG{Kali_Linux_Master}
=== END ===

**Honor Statement:**  
I typed every command myself and used only the authorized targets for this activity.

**The 13 Required Screenshots:**  
i will attach all 13 screenshots in this repo
