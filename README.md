OS Command Injection – Simple Case
🧩 Lab Overview

This lab demonstrates a classic OS command injection vulnerability in a product stock checker feature.

The application executes a shell command that includes user-supplied input (productId and storeId) and returns the raw command output in the HTTP response.

Due to improper input sanitization, it is possible to inject arbitrary OS commands.

🎯 Objective

Execute the whoami command to determine the name of the current system user.

🔎 Step 1 — Identify the Vulnerable Request

Using Burp Suite, I intercepted the stock check request when clicking “Check stock” on a product page.

The request looked like this:

POST /product/stock HTTP/1.1

With body:

productId=1&storeId=1

Observation:

The application appears to pass these parameters directly into a backend shell command.

💉 Step 2 — Test for Command Injection

To test for command injection, I modified the storeId parameter:

productId=1&storeId=1;whoami

Here, ; is a shell command separator.
If the application executes input inside a shell, this will cause:

The original stock check command to execute

Then the whoami command to execute

💥 Step 3 — Successful Exploitation

After sending the modified request, the response included:

<system-username>

This confirmed that arbitrary OS commands were being executed on the server.

The lab was successfully solved.

🔄 Technical Exploit Flow
[ User Input ]
       |
       | productId=1&storeId=1;whoami
       v
[ Web Application ]
       |
       | Builds shell command using user input
       v
[ OS Shell Execution ]
       |
       | Executes:
       | stockcheck 1 1; whoami
       v
[ Command Output Returned ]
       |
       | Response contains system username
       v
[ Command Injection Confirmed ]
🔐 Vulnerability Type

OS Command Injection

The application:

Executed user input inside a system shell

Failed to sanitize special shell characters

Returned raw command output in the response

💥 Impact

In a real-world scenario, this vulnerability could allow an attacker to:

Execute arbitrary system commands

Read sensitive files (e.g., /etc/passwd)

Gain remote shell access

Escalate privileges

Fully compromise the server

🛡️ Remediation

To prevent OS command injection:

Avoid calling system shell commands directly

Use safe APIs instead of system commands

Sanitize and validate user input

Implement allowlists for parameters

Use parameterized system calls (no shell interpretation)
