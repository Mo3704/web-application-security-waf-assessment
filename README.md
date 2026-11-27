# Student Portal WAF Security Assessment

A practical web application security assessment demonstrating common
vulnerabilities in a deliberately vulnerable Student Portal, followed by
protection using ModSecurity WAF.

## Overview

This project documents a penetration-testing exercise carried out in an
isolated local lab environment. The assessment identified and
demonstrated five vulnerabilities in the unprotected application, then
deployed ModSecurity as a reverse-proxy Web Application Firewall (WAF)
and retested the attack scenarios.

The report includes screenshots documenting the testing process,
exploitation evidence, WAF configuration, logs, and before-and-after
results.

## Lab Environment

-   **Target application:** Student Portal Labs v8
-   **Operating system:** Kali Linux
-   **Web server:** Apache
-   **Testing proxy:** Burp Suite
-   **WAF:** ModSecurity
-   **Scripting:** Python 3
-   **Local services:** Student Portal on `localhost:3000`; exploit
    server on `localhost:4000`

## Vulnerabilities Demonstrated

  -----------------------------------------------------------------------
  Vulnerability           Severity                Demonstrated impact
  ----------------------- ----------------------- -----------------------
  SQL Injection (SQLi)    Critical                Authentication bypass
                                                  and unauthorized admin
                                                  access

  Insecure Direct Object  High                    Access to other
  Reference (IDOR)                                students' private
                                                  profiles

  Cross-Site Scripting    High                    Execution of injected
  (XSS)                                           JavaScript in the
                                                  browser

  Path Traversal          High                    Unauthorized reading of
                                                  server files

  CORS Misconfiguration   High                    Cross-origin access to
                                                  authenticated API data
  -----------------------------------------------------------------------

## WAF Implementation

ModSecurity was deployed as a reverse-proxy WAF in front of the Student
Portal. The report documents the use of the OWASP Core Rule Set
alongside custom rules targeting the demonstrated attack patterns:

-   SQL injection
-   Cross-site scripting
-   Path traversal
-   CORS origin validation
-   Brute-force login attempts

## Results

The report records the following outcomes after WAF deployment:

-   SQL injection attempts were blocked with HTTP 403.
-   XSS attempts were blocked with HTTP 403.
-   Path traversal attempts were blocked with HTTP 403.
-   The demonstrated CORS data-theft request was rejected.
-   Brute-force attempts were rate-limited, with HTTP 429 responses
    after the configured threshold.
-   The report also documents retesting of IDOR and normal application
    traffic.

These results describe the scenarios tested in this local lab; they
should not be interpreted as proof that every possible attack is
prevented.

## Project Report

Open **`WAF_Security_Report.html`** in a web browser to view the full
report and its embedded screenshot evidence.

## Disclaimer

This project was conducted in an isolated, local academic lab
environment for educational purposes. The techniques demonstrated should
only be used on systems you own or have explicit permission to test.

## Author

**Mohamed Ergawy**
