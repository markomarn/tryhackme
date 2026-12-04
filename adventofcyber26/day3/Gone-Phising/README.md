# 🎄 Day 03: Phishing Analysis — Gone Phishing


## 📋 Overview
* **Room / Challenge:** Advent of Cyber 2026 - Day 3
* **Topic:** Phishing, Social Engineering, Email Header/Domain Inspection, & Link Verification
* **Difficulty:** Easy
* **Target System:** TBFC Wareville SOC Inbox (`wareville.thm`)

---

## 🎯 Learning Objectives
* Understand how phishing operates as a form of social engineering targeting human psychology rather than software flaws.
* Identify the core psychological persuasion levers used in phishing lures (**authority**, **tempting offers**, and **urgency**).
* Spot key phishing red flags, including display name mismatches, lookalike domains, and masked links.
* Apply a structured verification workflow (**verify source → verify destination → verify request**) to triage real vs. malicious emails

---

## 🔍 Walkthrough & Investigation

### 1. Incident Context: Social Engineering at Scale
On December 1st, McSkidy discovered that all of Wareville had emptied overnight after residents fell for a personalized phishing email promising a "fully paid December off" from their employer[cite: 3]. Rather than exploiting technical vulnerabilities, the campaign relied on **social engineering**—stacking **authority**, an irresistible **reward**, and **urgency**—while leveraging AI to generate tailored variants that bypassed automated filters[cite: 3].

### 2. Identifying Phishing Red Flags
Because modern AI-generated lures rarely contain obvious spelling mistakes, defenders must look for structural indicators:
1. **Real Sender vs. Display Name:** Expanding the friendly display name (e.g., `TBFC HR`) to inspect the actual underlying email address.
2. **Lookalike Domains:** Catching subtle typosquatting or homoglyph swaps (such as `wareviIle.thm` using a capital `I` instead of a lowercase `l`, or `wareville-hr.thm`).
3. **Masked Links:** Hovering over links on desktop (or long-pressing on mobile) to inspect the true destination URL before clicking.
4. **Urgency & Pressure:** High-pressure deadlines designed to force immediate action without verification.
5. **Generic Greetings:** Mass-distributed templates addressing recipients as "Dear Customer" instead of by name[cite: 3].

### 3. Triaging the Wareville Inbox
Sitting in McSkidy's SOC chair, we audited the incoming Wareville email queue using a consistent three-step verification sequence:
* **Verify the Source:** Checked the true sender domain for spoofing or lookalike variations.
* **Verify the Destination:** Hovered over embedded buttons/links to ensure URLs matched legitimate domains rather than redirects or shorteners.
* **Verify the Request:** Evaluated unexpected or urgent demands against out-of-band confirmation via a trusted **second channel** (especially important when legitimate accounts may have been compromised)[cite: 3].

Passing the triage threshold confirmed our analysis and revealed the final flag[cite: 3].

---

## ✅ Task Answers

| Question | Answer |
| :--- | :--- |
| Phishing tricks a person into acting rather than breaking into software. What is the general category of attack this makes it? | `social engineering` |
| The Wareville email pushes readers to act before the offer disappears. Which persuasion lever does that time pressure create? | `urgency` |
| The Google and Facebook fraud reached the staff who paid the invoices, never the security teams. Phishing therefore targets ______ rather than machines? | `people` |
| On a desktop, what action lets you preview a link's true destination without clicking it? | `hover` |
| An email's display name reads TBFC HR, but the real address ends in `@wareviIle.thm` with a capital I (`I`) where the lowercase l (`l`) should be used instead. What kind of deceptive domain is this? | `lookalike domain` |
| You get an unexpected, urgent request that claims to be from your employer. Before acting, you should confirm it through a separate, known-good route. What is this route called? | `second channel` |
| What is the flag the Wareville inbox reveals once you clear the pass threshold? | `THM{wareville_mcskidy_last_line_of_defense}` |[cite: 3]

---

## 💡 Key Takeaways
* **Grammar Is No Longer a Reliable Tell:** AI allows attackers to craft fluent, personalized emails at scale; always verify technical indicators like sender domains and destination URLs.
* **Judge Indicators, Not Tone:** Legitimate emails can sound urgent, while malicious emails can look calm and polished—never rely on emotional tone alone.
* **Out-of-Band Verification:** Even when an email originates from a legitimate address, an unusual request should be confirmed through an independent, trusted **second channel** in case the sender's account was compromised[cite: 3].
