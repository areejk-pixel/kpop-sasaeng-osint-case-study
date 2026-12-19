# OSINT Case Study: Information Brokers, Sasaeng Networks & Evasion Tactics in K-Pop Fandoms

**Author:** BSCS Student & Aspiring Cybersecurity / OSINT Researcher  
**Date:** December 2026  
**Platform Studied:** Instagram (with cross-platform migration to Telegram)  
**Focus:** Passive OSINT observation, illicit data-trading patterns, and anti-stalking threat modeling  

---

## 1. Executive Summary
This case study documents passive open-source intelligence (OSINT) observations of how K-pop **sasaengs** (obsessive stalkers), **collectors**, and **leakers** gather, trade, and hide private information related to K-pop idols. Due to stricter legal enforcement and police crackdowns—with noticeable drop-offs in account activity around **2019** and **2022**—these actors have shifted away from open public posts toward **ephemeral content**, **off-platform messaging (Telegram)**, and **disguised "prediction/tarot" accounts**.

---

## 2. Primary Collection Hubs & Visual Cues
* **Aggregator Accounts:** Open Instagram accounts such as `@airportbts` act as centralized hubs that repost airport footage from both regular fans and suspected sasaengs side by side.
* **Investigative Value:** Monitoring these hubs provides high-density behavioral and visual cues without directly interacting with private collector accounts.

---

## 3. Monetization, Trading & Platform Migration
Historically, information brokers operated more openly. Following stronger legal action against stalking and privacy violations:
* **Legacy Activity Drop-off:** Many collector and leaker accounts went dormant or were abandoned around **2019** and **2022**, leaving only a smaller number of active accounts sharing current information.
* **Payment Indicators:** Active sellers commonly list **PayPal** directly in their Instagram bios as the payment method for private information.
* **Information-for-Information Trading:** Rather than selling solely for cash, some collectors exchange leaked details directly with one another (*info-for-info*).
* **Move to Ephemeral & Encrypted Mediums:** To reduce traceability and avoid bans, actors now rely heavily on:
  * **Instagram Stories** that automatically disappear after **24 hours**.
  * **Private Direct Messages (DMs)** for actual exchanges.
  * **Telegram**, where conversations and leaked files are harder to attribute publicly.

---

## 4. Emerging Evasion & Discovery Tactics

### A. Disguised "Prediction" and "Tarot" Accounts
One notable tactic observed to evade moderation and law enforcement scrutiny is disguising insider leaks as harmless entertainment—specifically **prediction** or **tarot reading** accounts.
* **Observed Examples:**
  * A prediction account posted that **Jisoo** would go blonde, and she appeared blonde just a few days later.
  * Prediction accounts stated that **ENHYPEN** would join Instagram shortly before the group actually joined.
* **Analytical Hypothesis:** While some accurate calls can be coincidence or guesswork, the specificity and timing suggest that some accounts may be laundering insider tips (potentially from industry/company insiders) through a plausible-deniability format. *(Note: This remains an observational hypothesis rather than confirmed attribution.)*

### B. Contact-Enumeration (Phone Number Discovery)
To uncover private phone numbers linked to public figures, some actors use a brute-force contact-sync method:
1. Obtain a partial or suspected phone number.
2. Save a batch of phone numbers to a contact list by incrementally changing the **last digit**.
3. Check which saved numbers automatically resolve to a messaging profile or user ID matching a K-pop idol.

*From a defensive/cybersecurity perspective, this is a classic **contact-discovery enumeration abuse**—the same risk that anti-stalking and privacy-hardening tools aim to mitigate.*

---

## 5. Defensive Takeaways for Anti-Stalking Research
* **Ephemeral Monitoring:** Because leaks now vanish within 24 hours on Stories or move to Telegram, purely static OSINT scans miss active threats.
* **Format-Aware Detection:** Anti-stalking research should account for coded language and disguised leak formats (like prediction/tarot accounts) rather than only scanning explicit keywords.
* **Account-Discovery Hardening:** Platforms should limit bulk contact-syncing and rate-limit phone-number-to-profile lookups to stop last-digit enumeration attacks.

---

## 6. Methodology & Ethics
All observations in this report were gathered through **passive, public browsing on Instagram**. No private accounts were bypassed, no direct contact was made with suspected actors, and no private personal data (phone numbers, addresses, or identities) is published or stored in this repository. This case study is strictly for educational, defensive cybersecurity, and anti-stalking research.
