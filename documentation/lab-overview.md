# Lab Overview

> **Note:** This document summarizes only the confirmed aspects of the completed lab exercise. Specific commands, Linux distribution details, network configurations, and screenshots are **Not Verified — Evidence Not Available** until supporting evidence is added.

## 1. Objective

The objective of this lab was to understand the mechanics of credential-harvesting phishing attacks in a safe, isolated environment in order to strengthen defensive awareness around authentication security and Multi-Factor Authentication (MFA).

## 2. Confirmed Lab Components

- **Operating System:** Linux (isolated lab environment)
- **Simulation Tool:** SocialFish
- **Simulated Page:** Cloned LinkedIn login page (for lab demonstration only)
- **Test Inputs:** Fake credentials only

## 3. High-Level Lab Workflow

1. Set up SocialFish in an isolated Linux lab environment.
2. Configured a simulated LinkedIn login page clone within the controlled lab.
3. Submitted **fake credentials** to the simulated login page.
4. Observed real-time credential capture on the lab console to understand how easily convincing login clones can harvest plaintext inputs.
5. Reviewed defensive controls—specifically MFA and security awareness—that mitigate credential-harvesting risks.

## 4. Missing Details to Populate

Once you review your original lab notes or screenshots, consider adding:

- Exact Linux distribution / VM setup used (e.g., Kali Linux / Ubuntu in VirtualBox/VMware).
- Network isolation details (e.g., host-only or local-only testing).
- Sanitized screenshots placed in `../screenshots/`.
