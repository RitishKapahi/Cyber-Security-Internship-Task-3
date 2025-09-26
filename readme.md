Task 3: Basic PC Vulnerability Scan
Objective: Use a free vulnerability scanner to identify common security weaknesses on a personal computer. This project was completed as part of the Elevate Labs Cyber Security Internship.

Tools Used
OpenVAS Community Edition: A free and open-source vulnerability scanner.

Process
Installation & Setup: OpenVAS was installed and configured on the local machine.


Scan Configuration: The scan target was set to the local machine's IP address (e.g., 127.0.0.1 or localhost).


Vulnerability Scan: A full vulnerability scan was initiated and allowed to run until completion.

Analysis & Remediation: The scan report was reviewed to identify and document critical vulnerabilities. Research was conducted to find simple fixes or mitigation strategies for these issues.


Dummy Scan Results
The scan identified several vulnerabilities, with the most critical issues summarized below:

Vulnerability 1: Outdated Operating System

Severity: High

Description: The operating system is running an older version, which is missing recent security patches. This leaves the system exposed to known exploits.

Mitigation: Install all available operating system updates.

Vulnerability 2: Unpatched Browser

Severity: Medium

Description: The web browser (e.g., Mozilla Firefox) is not up to date, containing several known security flaws that could be exploited through malicious websites.

Mitigation: Update the browser to the latest version immediately.

Vulnerability 3: Default User Credentials

Severity: Critical

Description: A service or application on the machine is using default, easily guessable credentials (e.g., admin/admin). This could allow unauthorized access to the system.

Mitigation: Change the default username and password to something strong and unique.

