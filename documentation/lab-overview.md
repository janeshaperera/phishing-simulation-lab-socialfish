# Lab Overview

> **Note:** This document summarizes only the confirmed aspects of the completed lab exercise and the verified screenshots in `../screenshots/`. Exact Linux distribution, VM setup, and network isolation details remain **Not Verified — Evidence Not Available**.

## 1. Objective

The objective of this lab was to understand the mechanics of credential-harvesting phishing attacks in a safe, isolated environment in order to strengthen defensive awareness around authentication security and Multi-Factor Authentication (MFA).

## 2. Confirmed Lab Components

- **Operating System:** Linux (isolated local lab; exact distribution/VM setup **Not Verified — Evidence Not Available**)
- **Simulation Tool:** SocialFish (`v3.0Neptune`, running locally on Flask at `127.0.0.1:5000` / `0.0.0.0:5000`)
- **Simulated Page:** Cloned LinkedIn login page (served locally for lab demonstration only)
- **Test Inputs:** Fake credentials only (values redacted in screenshots)

## 3. Observed Lab Workflow (Supported by Screenshots)

1. Started **SocialFish v3.0Neptune** locally and accessed the `/creds` dashboard ([01-socialfish-dashboard.png](../screenshots/01-socialfish-dashboard.png)).
2. Served the cloned LinkedIn sign-in page at `http://127.0.0.1:5000` and entered fake test credentials ([02-cloned-linkedin-login.png](../screenshots/02-cloned-linkedin-login.png)).
3. Observed real-time form capture at `http://0.0.0.0:5000/single/10`, showing the `session_key` field ([03-captured-email-output.png](../screenshots/03-captured-email-output.png)) and `session_password` field ([04-captured-password-output.png](../screenshots/04-captured-password-output.png)) with values redacted.
4. Reviewed defensive controls—specifically MFA and security awareness—that mitigate credential-harvesting risks.
