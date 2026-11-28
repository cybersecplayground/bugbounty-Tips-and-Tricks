# 🎓 IIS Penetration Testing: The Full Checklist That Still Finds Bugs 🎓  
<img width="1400" height="600" alt="IIS Penetration Testing - The Full Checklist That Still Finds Bugs - cybersecplayground" src="https://github.com/user-attachments/assets/4b0f7405-e739-44a4-a0b6-29ea70e62fee" />

IIS gets ignored because everyone targets Apache and Nginx—but it still runs a massive chunk of corporate intranets, Exchange servers, and legacy apps that nobody wants to touch. Here's the full checklist I actually run when IIS is in scope, from fingerprinting to RCE.

---

## 🔥 Quick Wins First  
```
GET /Admin..;/ HTTP/1.1  
GET /web.config.bak HTTP/1.1  
OPTIONS / HTTP/1.1  
```

Three requests. Auth bypass attempt, config leak attempt, and method discovery—all before you even open Burp. Start here every single time.  

---

## 🛠 Why IIS Is Still Worth Testing  

The Attack Surface:  

- Shortname (8.3) enumeration leaks hidden directories and backup files  
- web.config holds connection strings, auth rules, and sometimes plaintext creds  
- Legacy extensions (.asa, .cer, .cdx) can execute ASP even when .asp is blocked  
- WebDAV + PUT = direct file upload → shell  
- App pool identities often run as over-privileged service accounts  
- Path normalization quirks at the auth boundary (..;/, double encoding)  
- Verbose errors hand out stack traces and internal paths  

Common Findings Table:

| Finding | Severity | Impact |
|---|---|---|
| Shortname enumeration | Low | ⚠️ Info leak → hidden dirs/backups |
| web.config readable | High | ❌ Creds / auth bypass rules exposed |
| WebDAV PUT enabled | Critical | ✅ Upload → RCE |
| Path traversal in auth check | High | ✅ Auth bypass |
| Legacy handler active | Critical | ✅ ASP execution bypass |
| Over-privileged app pool | High | ✅ Lateral movement after RCE |
| Verbose error pages | Low–Med | ⚠️ Path/stack disclosure |

---

## 💡 Techniques to Try  

### 1. Shortname (8.3) Enumeration  

IIS generates 8.3 short names for files and dirs. If enabled, the tilde (~) reveals them character by character.  
```
http://target/~1/  
http://target/aspx~1.aspx  
http://target/web~1.con  
```
Brute-force the tilde to reconstruct hidden directories and backup files. Tools: IIS-ShortName-Scanner, shortscan.  

### 2. Config File Grabs  
```
/web.config  
/web.config.bak  
/web.config.old  
/web.config~  
/web.config.txt  
/web.config.orig  
```
Connection strings, auth bypass rules, and sometimes plaintext creds live here. If HTTP access to .config isn't blocked, you win.  

### 3. Legacy Extension Abuse  
```
/shell.asa  
/shell.cer  
/shell.cdx  
/shell.asax  
```
Test these when .asp is blocked—handler mappings sometimes still execute them. Check applicationHost.config or machine.config if you can read them.  

### 4. Auth Bypass Path Tricks  
```
/admin..;/  
/admin/..;/  
/%2e%2e/admin  
/admin/..%2f  
/admin/%2e%2e/  
```
IIS has a long history of path normalization quirks at the auth boundary. The auth check sees one path, the handler serves another.  

### 5. WebDAV Upload  
```
OPTIONS / → check for Allow: PUT, PROPFIND  
davtest -url http://target  
cadaver http://target  
```
PUT + WebDAV enabled = upload a shell. Test OPTIONS first—a friendly Allow: PUT header is a gift.  

### 6. Over-Privileged App Pools  
```
whoami /all  
net user %USERNAME% /domain
```
Check group membership after RCE. Too often the app pool identity is a domain service account with way more rights than it needs. That's your lateral movement ticket.  

### 7. Verbose Errors & Headers  
```
Server: Microsoft-IIS/10.0  
X-Powered-By: ASP.NET  
X-AspNet-Version: 4.0.30319  
```
Version → searchsploit → CVE path. Verbose errors leak internal paths, stack traces, and config details.  

---

## ⚡️ Testing Methodology 

### Step 1: Fingerprint  
- Server and X-Powered-By headers → version → searchsploit → known CVEs.  

### Step 2: Enumerate Shortnames 
- Run IIS shortname scanner → reconstruct hidden files and directories.  

### Step 3: Grab Configs  
- Try `/web.config` and every backup variant (`.bak`, `.old`, `~`, `.txt`, `.orig`).  

### Step 4: Test Auth Boundary  
- Fuzz `/admin`, `/secure` with `..;/` and encoding tricks. Compare auth response vs handler response.  

### Step 5: Check WebDAV  
- OPTIONS / → Allow: PUT? → davtest → upload shell → whoami.  

### Step 6: Post-Exploitation  
- Check app pool identity, group membership, and lateral movement paths.  

---

## 🛡 How to Defend Against This 

- Disable shortname generation → fsutil 8dot3name set 1  
- Lock down web.config → deny HTTP access to .config files  
- Remove legacy handlers → unmap .asa, .cer, .cdx if unused  
- Disable WebDAV → if you don't need it, turn it off  
- Least privilege app pools → never run as domain service accounts  
- Normalize paths before auth checks → canonicalize, then validate  
- Suppress verbose errors → custom errors on, detailed errors off  
- Patch and track IIS CVEs → version hygiene matters  

---

## 💰 Bug Bounty Impact 

🔸 Medium–High Severity → web.config leaks and auth bypass  
🔸 Critical Severity → WebDAV upload or legacy handler RCE  
🔸 Chain Potential → config leak → creds → lateral movement  
🔸 Under-Tested → fewer hunters on IIS = better payout odds  

---

🔔 Follow @cybersecplayground for more IIS and web security techniques! 

✅ Like & Share if this checklist found you a bug! 🚀 

#IIS #PenTesting #WebSecurity #BugBounty #RedTeam #CyberSecurity #InfoSec #WebAppSec #Hacking 

⚠️ Pro Tip: If shortname enumeration is patched, pivot to web.config backups and legacy handler mapping—misconfigs outlive CVEs every time! 
