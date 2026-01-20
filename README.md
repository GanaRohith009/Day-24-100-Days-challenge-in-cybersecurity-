# Day-24-100-Days-challenge-in-cybersecurity-
## Day 24: File Upload Vulnerabilities 📂

**Topic:** Exploiting improper validation in file upload mechanisms to achieve Remote Code Execution (RCE).

### 📝 Summary
File upload vulnerabilities occur when a web server fails to strictly validate user-uploaded files. Today, I explored how attackers manipulate file names, extensions, and MIME types to trick servers into accepting malicious code (Web Shells) as harmless data (e.g., images).

### 🔑 Key Concepts Learned
* **Improper Validation:**
    * *Client-Side Bypasses:* Disabling JS or intercepting requests to change file types.
    * *Extension Blacklisting:* Bypassing blocks on `.php` by using `.php5`, `.phtml`, or `.htaccess`.
    * *MIME Sniffing:* Changing the `Content-Type` header to `image/jpeg` while uploading a script.
    * *Magic Bytes:* Spoofing file signatures to look like valid binaries (GIF/PDF).
* **The Impact (RCE):**
    * Uploading a web shell (e.g., `shell.php`) gives an attacker a command-line interface to the server.
    * This leads to full system compromise, data exfiltration, or internal network pivoting.

### 🛠️ Lab/Practice
* Analyzed how servers parse different file extensions.
* Practiced bypassing "Content-Type" filters using Burp Suite.
* **Goal:** Successfully uploaded a PHP web shell to execute `whoami` on the target server.

---
