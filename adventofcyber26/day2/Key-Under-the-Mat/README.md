# 🎄 Day 02: Key Under the Mat - Password Security

## 📋 Overview
* **Room / Challenge:** Advent of Cyber 2026 - Day 2
* **Topic:** Password Security, Attack Vectors, Password Managers, & Multi-Factor Authentication (MFA)
* **Difficulty:** Easy

---

## 🎯 Learning Objectives
* Identify common password weaknesses and understand how attackers exploit them.
* Construct strong, high-entropy passphrases using length, randomness, and complexity.
* Understand how **Password Managers** mitigate credential reuse risks.
* Implement **Multi-Factor Authentication (MFA)** to protect accounts even if passwords are compromised[cite: 2].

---

## 🔍 Walkthrough & Investigation

### 1. Incident Analysis: Weak Passwords & Attack Techniques
McSkidy's investigation into unauthorized access on **SleighTrack** revealed that compromised elf accounts relied on predictable, easily crackable passwords (e.g., `snowflake123`, `santa`, `wareville1`).

Common password vulnerabilities and the attack methods used against them include:
* **Brute Force:** Systematically trying every possible character combination—effective against short passwords with low character variety.
* **Dictionary Attack:** Testing pre-built lists of common words, phrases, and leaked passwords (exploiting dictionary words, personal info, and keyboard walk patterns like `qwerty` or `tyuiop`).
* **Credential Stuffing:** Reusing leaked username/password pairs from one breach across multiple unrelated services[cite: 2].

### 2. Building Strong Passwords
A resilient password relies on three core pillars: **length**, **unpredictability**, and **uniqueness** (used on only one account). Rather than relying on predictable character substitutions (like `P@ssw0rd!`), combining multiple unrelated random words into a long passphrase—enhanced with numbers and symbols—provides significantly stronger protection against automated cracking tools[cite: 2].

### 3. Password Managers & Multi-Factor Authentication (MFA)
To prevent credential reuse across personal and work accounts, users should store unique, randomly generated passwords inside a **Password Manager** (cloud-based like *1Password* or local like *KeePass*), protected by a single strong **master password**.

Because even strong passwords can be stolen via phishing, **MFA** adds defense-in-depth by requiring at least two distinct authentication factors:
1. **Something you know:** Password or PIN.
2. **Something you have:** Smartphone, authenticator app, or hardware security key.
3. **Something you are:** Biometrics (fingerprint or facial recognition)[cite: 2].

### 4. Practical Lab: PassSec Mini-Challenges
Using Elf Robin's interactive **PassSec** simulator, we audited vulnerable elf accounts, remediated weak credentials, and enforced proper authentication controls across three scenarios (*The Break-In*, *The Stalker's Notebook*, and *The Spare Key*) to retrieve all flags[cite: 2].

---

## ✅ Task Answers

| Question | Answer |
| :--- | :--- |
| Which attacker technique reuses the same leaked password across multiple services? | `Credential Stuffing` |
| What is the name of the error users make when they create passwords such as: qwerty, tyuiop? | `Keyboard walk pattern` |
| What is the most important best practice you should use in a password? | `Length` |
| What is the name of the password you can't forget when you are using a password manager? | `master password` |
| What is the flag for The Break-In challenge? | `THM{Ch3ckl1st_B34ts_H4ck3rs}` |
| What is the flag for The Stalker's Notebook challenge? | `THM{Y0ur_P0st5_4r3_Clu35}` |
| What is the flag for The Spare Key challenge? | `THM{MFA_St0ps_Br34ch3s}` |[cite: 2]

---

## 💡 Key Takeaways
* **Length Beats Complexity:** A long passphrase made of random, unrelated words is vastly harder to crack than a short password full of predictable symbol substitutions.
* **Never Reuse Passwords:** Credential stuffing turns a single third-party data breach into a full account takeover if passwords are shared across services.
* **Defense-in-Depth with MFA:** Passwords alone are vulnerable to phishing; pairing a password manager with MFA stops attackers even when credentials are leaked[cite: 2].