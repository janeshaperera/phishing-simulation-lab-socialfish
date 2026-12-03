# Phishing Simulation Lab using SocialFish

A defensive cybersecurity learning project demonstrating how credential-harvesting phishing pages operate in a **controlled, isolated Linux lab environment** using **SocialFish**, and why **Multi-Factor Authentication (MFA)** and **security awareness** are essential to defending against credential phishing.

> **Project Reference:** [LinkedIn Project Post](https://lnkd.in/p/gmyTKyb9)

---

## 1. Project Overview

Phishing remains one of the most common initial-access vectors in cybersecurity incidents. To better understand how attackers clone legitimate login portals and capture submitted credentials—and how organizations can detect and defend against these techniques—this project documents a controlled phishing simulation lab built on Linux.

All testing was conducted strictly in an isolated lab environment using **fake test credentials only**.

---

## 2. Confirmed Lab Scope & Activities

Based on the completed lab exercise:

- **Environment:** Linux-based controlled lab environment.
- **Tooling:** SocialFish.
- **Simulated Target:** Cloned a LinkedIn login page inside the controlled lab.
- **Test Data:** Used fake/dummy credentials only (no real user accounts or credentials were targeted or collected).
- **Observation:** Demonstrated how submitted fake credentials are captured in real time when a user interacts with a cloned login page.
- **Key Takeaways:** Learned how Multi-Factor Authentication (MFA), phishing-resistant authentication, and user security awareness reduce the impact of credential harvesting.

---

## 3. Lab Evidence & Walkthrough

All four screenshots below were captured in the isolated local Linux lab using **fake test credentials only** (credential values, App Token, and QR code redacted).

### 3.1 SocialFish v3.0Neptune Server & Dashboard
![SocialFish v3.0Neptune Server and Dashboard](screenshots/01-socialfish-dashboard.png)
*SocialFish v3.0Neptune Flask application running locally (`127.0.0.1:5000`) alongside the `/creds` dashboard (App Token and QR code redacted).*

### 3.2 Cloned LinkedIn Login Page (Fake Credentials)
![Cloned LinkedIn Login Page with Fake Credentials](screenshots/02-cloned-linkedin-login.png)
*Cloned LinkedIn sign-in page served locally at `http://127.0.0.1:5000` with fake test credentials entered (values redacted).*

### 3.3 Real-Time Capture: Email (`session_key`)
![Captured Email Field in SocialFish Output](screenshots/03-captured-email-output.png)
*Real-time capture output at `http://0.0.0.0:5000/single/10` displaying the `session_key` field (value redacted).*

### 3.4 Real-Time Capture: Password (`session_password`)
![Captured Password Field in SocialFish Output](screenshots/04-captured-password-output.png)
*Real-time capture output at `http://0.0.0.0:5000/single/10` displaying the `session_password` field (value redacted).*

---

## 4. Defensive Takeaways: MFA & Security Awareness

1. **Multi-Factor Authentication (MFA):**
   Even if an attacker captures a username and password through a cloned login page, strong MFA (especially phishing-resistant FIDO2/WebAuthn hardware keys or passkeys) prevents unauthorized account access.
2. **URL & Domain Verification:**
   Users should verify the exact domain name in the browser address bar before entering credentials, as cloned pages often closely mimic legitimate branding.
3. **Security Awareness Training:**
   Regularly educating users to recognize unexpected login prompts, suspicious links, and urgency tactics is a critical layer of defense.
4. **Password Managers:**
   Browser-integrated password managers will not auto-fill credentials on lookalike domains, providing an automatic safeguard against cloned login pages.

For more details, see [Defense and Mitigation](documentation/defense-and-mitigation.md).

---

## 5. Repository Structure

```text
phishing-simulation-lab-socialfish/
├── README.md
├── LICENSE
├── screenshots/
│   ├── 01-socialfish-dashboard.png      # SocialFish v3.0Neptune server & /creds dashboard (token redacted)
│   ├── 02-cloned-linkedin-login.png     # Local cloned LinkedIn login page with fake credentials
│   ├── 03-captured-email-output.png     # Captured fake email ('session_key') at /single/10
│   └── 04-captured-password-output.png  # Captured fake password ('session_password') at /single/10
└── documentation/
    ├── lab-overview.md                  # Lab scope, environment, and workflow summary
    ├── defense-and-mitigation.md        # Phishing indicators, MFA, and security awareness takeaways
    └── ethics-and-disclaimer.md         # Authorized lab boundaries and responsible use policy
```

---

## 6. Ethics & Disclaimer

This project was conducted strictly for **educational and defensive security awareness purposes** in a controlled, isolated lab using fake credentials only. Never deploy phishing simulations or credential-capture tools against systems, networks, or individuals without explicit written authorization. See [Ethics and Disclaimer](documentation/ethics-and-disclaimer.md) for details.
