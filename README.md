# Local-Network-port-scan
Scan a local network host to discover open TCP/UDP ports, identify services, and report potential security risks
Starting Nmap 7.98 ( https://nmap.org ) at 2025-09-22 18:03 +0530
NSE: Loaded 158 scripts for scanning.
NSE: Script Pre-scanning.
Initiating NSE at 18:03
Completed NSE at 18:03, 0.00s elapsed
Initiating NSE at 18:03
Completed NSE at 18:03, 0.00s elapsed
Initiating NSE at 18:03
Completed NSE at 18:03, 0.00s elapsed
Initiating Parallel DNS resolution of 1 host. at 18:03
Completed Parallel DNS resolution of 1 host. at 18:03, 0.51s elapsed
Initiating SYN Stealth Scan at 18:03
Scanning 192.168.1.98 [65535 ports]
Discovered open port 139/tcp on 192.168.1.98
Discovered open port 135/tcp on 192.168.1.98
Discovered open port 445/tcp on 192.168.1.98
Discovered open port 8000/tcp on 192.168.1.98
Discovered open port 49666/tcp on 192.168.1.98
Discovered open port 49667/tcp on 192.168.1.98
Discovered open port 49928/tcp on 192.168.1.98
Discovered open port 49664/tcp on 192.168.1.98
Discovered open port 49680/tcp on 192.168.1.98
Discovered open port 7680/tcp on 192.168.1.98
Discovered open port 49665/tcp on 192.168.1.98
Discovered open port 8089/tcp on 192.168.1.98
Discovered open port 8191/tcp on 192.168.1.98
Discovered open port 5040/tcp on 192.168.1.98
Discovered open port 49668/tcp on 192.168.1.98
Completed SYN Stealth Scan at 18:04, 45.69s elapsed (65535 total ports)
Initiating Service scan at 18:04
Scanning 15 services on 192.168.1.98
Service scan Timing: About 53.33% done; ETC: 18:05 (0:00:36 remaining)
Completed Service scan at 18:05, 83.84s elapsed (15 services on 1 host)
Initiating OS detection (try #1) against 192.168.1.98
Retrying OS detection (try #2) against 192.168.1.98
NSE: Script scanning 192.168.1.98.
Initiating NSE at 18:05
Completed NSE at 18:06, 24.26s elapsed
Initiating NSE at 18:06
Completed NSE at 18:06, 0.27s elapsed
Initiating NSE at 18:06
Completed NSE at 18:06, 0.01s elapsed
Nmap scan report for 192.168.1.98
Host is up (0.0016s latency).
Not shown: 65479 closed tcp ports (reset)
PORT      STATE    SERVICE             VERSION
25/tcp    filtered smtp
110/tcp   filtered pop3
119/tcp   filtered nntp
125/tcp   filtered locus-map
135/tcp   open     msrpc               Microsoft Windows RPC
137/tcp   filtered netbios-ns
139/tcp   open     netbios-ssn         Microsoft Windows netbios-ssn
143/tcp   filtered imap
149/tcp   filtered aed-512
246/tcp   filtered dsp3270
329/tcp   filtered unknown
338/tcp   filtered unknown
344/tcp   filtered pdap
362/tcp   filtered srssend
368/tcp   filtered qbikgdp
445/tcp   open     microsoft-ds?
465/tcp   filtered smtps
548/tcp   filtered afp
557/tcp   filtered openvms-sysipc
563/tcp   filtered snews
581/tcp   filtered bdp
587/tcp   filtered submission
684/tcp   filtered corba-iiop-ssl
776/tcp   filtered wpages
782/tcp   filtered hp-managed-node
800/tcp   filtered mdbs_daemon
806/tcp   filtered unknown
993/tcp   filtered imaps
995/tcp   filtered pop3s
1025/tcp  filtered NFS-or-IIS
1122/tcp  filtered availant-mgr
1212/tcp  filtered lupa
1214/tcp  filtered fasttrack
1431/tcp  filtered rgtp
1433/tcp  filtered ms-sql-s
1560/tcp  filtered asci-val
1650/tcp  filtered nkd
1652/tcp  filtered xnmp
1869/tcp  filtered transact
1871/tcp  filtered canocentral0
2088/tcp  filtered ip-blf
2090/tcp  filtered lrp
2307/tcp  filtered pehelp
2309/tcp  filtered sdserver
5040/tcp  open     unknown
7680/tcp  open     pando-pub?
8000/tcp  open     http                Splunkd httpd
| http-methods: 
|_  Supported Methods: GET HEAD POST OPTIONS
|_http-favicon: Unknown favicon MD5: E60C968E8FF3CC2F4FB869588E83AFC6
| http-robots.txt: 1 disallowed entry 
|_/
|_http-server-header: Splunkd
| http-title: Site doesn't have a title (text/html; charset=UTF-8).
|_Requested resource was http://192.168.1.98:8000/en-US/account/login?return_to=%2Fen-US%2F
8089/tcp  open     ssl/http            Splunkd httpd
| http-robots.txt: 1 disallowed entry 
|_/
| http-methods: 
|_  Supported Methods: GET HEAD OPTIONS
|_http-title: splunkd
| ssl-cert: Subject: commonName=SplunkServerDefaultCert/organizationName=SplunkUser
| Issuer: commonName=SplunkCommonCA/organizationName=Splunk/stateOrProvinceName=CA/countryName=US
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2025-01-07T07:50:00
| Not valid after:  2028-01-07T07:50:00
| MD5:     ac6f ffe0 f15f 4783 40d8 d525 86ce 5a5e
| SHA-1:   a6c6 0067 4431 0973 7564 ac4c a112 93d8 91ae 5e91
|_SHA-256: 4ebb 7b6a 0ff9 7737 592d a128 766f 5c3a d26c db3e 205a ed8a 660d 3619 1a79 bd99
|_ssl-date: TLS randomness does not represent time
|_http-server-header: Splunkd
8191/tcp  open     ssl/limnerpressure?
| ssl-cert: Subject: commonName=SplunkServerDefaultCert/organizationName=SplunkUser
| Issuer: commonName=SplunkCommonCA/organizationName=Splunk/stateOrProvinceName=CA/countryName=US
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2025-01-07T07:50:00
| Not valid after:  2028-01-07T07:50:00
| MD5:     ac6f ffe0 f15f 4783 40d8 d525 86ce 5a5e
| SHA-1:   a6c6 0067 4431 0973 7564 ac4c a112 93d8 91ae 5e91
|_SHA-256: 4ebb 7b6a 0ff9 7737 592d a128 766f 5c3a d26c db3e 205a ed8a 660d 3619 1a79 bd99
|_ssl-date: 2025-09-22T12:36:05+00:00; 0s from scanner time.
49664/tcp open     msrpc               Microsoft Windows RPC
49665/tcp open     msrpc               Microsoft Windows RPC
49666/tcp open     msrpc               Microsoft Windows RPC
49667/tcp open     msrpc               Microsoft Windows RPC
49668/tcp open     msrpc               Microsoft Windows RPC
49680/tcp open     msrpc               Microsoft Windows RPC
49928/tcp open     unknown
Aggressive OS guesses: Microsoft Windows 10 1809 - 21H2 (96%), Microsoft Windows 11 21H2 (95%), Microsoft Windows Server 2019 (92%), Microsoft Windows 10 2004 - Windows 11 21H2 (92%), Microsoft Windows 10 (91%), Microsoft Windows 10 1709 - 1803 (91%), Microsoft Windows 10 1709 - 21H2 (91%), Microsoft Windows 10 1903 (91%), Microsoft Windows 10 21H1 (91%), Microsoft Windows Longhorn (89%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 0 hops
TCP Sequence Prediction: Difficulty=261 (Good luck!)
IP ID Sequence Generation: Incremental
Service Info: OS: Windows; CPE: cpe:/o:microsoft:windows

Host script results:
| smb2-time: 
|   date: 2025-09-22T12:35:44
|_  start_date: N/A
| smb2-security-mode: 
|   3.1.1: 
|_    Message signing enabled but not required

NSE: Script Post-scanning.
Initiating NSE at 18:06
Completed NSE at 18:06, 0.00s elapsed
Initiating NSE at 18:06
Completed NSE at 18:06, 0.00s elapsed
Initiating NSE at 18:06
Completed NSE at 18:06, 0.00s elapsed
Read data files from: C:\Users\Sami CCP\OneDrive
OS and Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 160.98 seconds
           Raw packets sent: 65537 (2.886MB) | Rcvd: 131167 (5.512MB)
