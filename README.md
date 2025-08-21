# 🤖 Cybersecurity Awareness Automation (Zapier + OpenAI + LinkedIn)

Automates **daily cybersecurity posts** (alternating **phishing** and **ransomware**) to LinkedIn using **Zapier**, **OpenAI**, and the **LinkedIn** integration.  
Includes stateful topic rotation, AI-generated copy, and one-click auto-publishing.

---

## Table of Contents
- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Architecture](#architecture)
- [Setup](#setup)
  - [1) Create & Connect OpenAI API Key (Billing Required)](#1-create--connect-openai-api-key-billing-required)
  - [2) Connect Storage by Zapier (UUIDv4 Secret)](#2-connect-storage-by-zapier-uuidv4-secret)
  - [3) Build the Zap](#3-build-the-zap)
  - [4) Test & Publish](#4-test--publish)
- [Prompt Used (ChatGPT Step)](#prompt-used-chatgpt-step)
- [JavaScript (Topic Alternation)](#javascript-topic-alternation)
- [Screenshots](#screenshots)
- [Challenges & Resolutions](#challenges--resolutions)
- [Example Output](#example-output)
- [Why This Project Matters](#why-this-project-matters)
- [Roadmap](#roadmap)
- [Author](#author)

---

## Overview
This workflow:
1. Triggers **daily** on a schedule.
2. Reads yesterday’s topic from **Storage by Zapier**.
3. **Flips** the topic (phishing ↔ ransomware) with **Code by Zapier** (JavaScript).
4. Saves today’s topic back to storage.
5. Uses **OpenAI (ChatGPT)** to generate a polished LinkedIn post.
6. Publishes automatically via **LinkedIn: Create Share Update**.

---

## Prerequisites
- **Zapier** account (with LinkedIn connected).
- **OpenAI API key** with **active billing/subscription** (API access requires credits).
- **LinkedIn** account with posting permission.
- (Optional) GitHub repo for documentation.

---

## Architecture
```
Schedule (daily)
   └─ Storage: Get Value (key=topic)
       └─ Code by Zapier (flip topic)
           └─ Storage: Set Value (key=topic, value=flipped)
               └─ ChatGPT (OpenAI) → generate post
                   └─ LinkedIn: Create Share Update → publish
```

---

## Setup

### 1) Create & Connect OpenAI API Key (Billing Required)
1. Go to **OpenAI → API Keys**: https://platform.openai.com/account/api-keys  
2. **Create new secret key** (e.g., name it `Zapier_AutoPosts`, Permissions = **All**).  
3. **Copy** the key (starts with `sk-…`).  
4. In Zapier, open the **ChatGPT (OpenAI)** step → **Connect account** → paste the key.  
5. If you get *“Unable to process request / insufficient_quota”*, add payment at  
   **OpenAI → Billing**: https://platform.openai.com/account/billing

> Recommended model: **`gpt-4o-mini`** (reliable & cost-effective).

---

### 2) Connect Storage by Zapier (UUIDv4 Secret)
When connecting **Storage by Zapier**, it asks for a **Store Secret**.  
If you see: **“Secrets must be valid UUID4s.”**, do this:

1. Generate a **Version 4 UUID** (e.g., `1aeb20f5-c3cd-4485-8a57-5d0f1f70a9c2`).
2. Paste it into **Store Secret**.
3. Save the connection.

---

### 3) Build the Zap

**Step 1 – Schedule by Zapier**
- Trigger: **Every Day** (pick the time you want the post to go live).

**Step 2 – Storage by Zapier → Get Value**
- **Key**: `topic`  
- ✅ Check **Create value if it doesn’t exist**  
  - **Value** (seed): `ransomware` (so the first flip becomes phishing)

**Step 3 – Code by Zapier → Run JavaScript**
- **Input Data**:  
  - **Key**: `topic`  
  - **Value**: *map the output from Step 2* (don’t type text)
- **Code**: (see [JavaScript](#javascript-topic-alternation))

**Step 4 – Storage by Zapier → Set Value**
- **Key**: `topic`  
- **Value**: map **Step 3 → topic** (the flipped topic)

**Step 5 – ChatGPT (OpenAI) → Conversation/Generate Text**
- **Model**: `gpt-4o-mini`  
- **Max Tokens**: `500`  
- **User Message**: use the prompt below and insert **Step 3 → topic** where `{{topic}}` appears.

**Step 6 – LinkedIn → Create Share Update**
- **Comment**: map the **message/content** from **Step 5** output.
- **Visible To**: `Anyone`

---

### 4) Test & Publish
- Run **Test** on each step until green.
- Click **Publish**. Your post will now go out daily, alternating topics automatically.

---

## Prompt Used (ChatGPT Step)
Paste this into **User Message** and insert the variable for `{{topic}}` from **Step 3 → topic**:

```
Write a 120–180 word LinkedIn post about {{topic}}.
Follow a hook → insight → value → call-to-action flow, but do not label sections.
Voice: SOC Analyst (mamusec), professional but conversational.
Audience: recruiters, security leaders, IT professionals.
Include 2–3 relevant hashtags from: #CyberSecurity #SOC #Phishing #Ransomware #InfoSec #BlueTeam.
End with an open-ended question to encourage comments.
```

---

## JavaScript (Topic Alternation)
Use this in **Code by Zapier** (Step 3):

```javascript
// this is wrapped in an `async` function by Zapier
// you can use await throughout the function

const last = inputData.topic || 'ransomware';
const next = last === 'phishing' ? 'ransomware' : 'phishing';
return { topic: next };
```

> **Important:** In the **Input Data** section above the code, create a key named `topic` and **map** the value from Step 2’s result. Do not type literal text there.

---

## Screenshots
Place your images in `/images` and reference them like this:

- ![Schedule](./images/step1-schedule.png)
- ![Storage Get](./images/step2-storage-get.png)
- ![Code JS](./images/step3-javascript.png)
- ![Storage Set](./images/step4-storage-set.png)
- ![ChatGPT](./images/step5-chatgpt.png)
- ![LinkedIn](./images/step6-linkedin.png)
- ![Full Workflow](./images/full-workflow.png)

---

## Challenges & Resolutions

### 1) Storage by Zapier: **“Secrets must be valid UUID4s.”**
- **Cause:** Store Secret required a UUIDv4.
- **Fix:** Generated a v4 UUID and used it as the secret during connection.

### 2) Run JavaScript: **“Invalid input data”**
- **Cause:** Input Data value was typed instead of mapped.
- **Fix:** In Step 3 → Input Data, mapped **Step 2 → Value** into key `topic`.

### 3) ChatGPT Step: **“Failed to create a conversation / Unable to process request”**
- **Causes & fixes:**
  - No billing / insufficient quota → added payment method in OpenAI Billing.
  - Model not available → switched to `gpt-4o-mini`.
  - Old/invalid API key → regenerated and reconnected.
  - Max tokens too large for a short post → set `max_tokens` to 500.

### 4) LinkedIn Step: No content posted
- **Cause:** Comment field was empty.
- **Fix:** Mapped **Step 5 output text** to **Comment**.

### 5) Alternation didn’t flip
- **Cause:** New topic not saved.
- **Fix:** Added **Storage: Set Value** (Step 4) to persist the flipped topic.

---

## Example Output

> Ransomware isn’t just about data being locked—it’s about trust being broken.  
> New variants spread fast, exploiting weak configurations and untrained users.  
> As SOC Analysts, proactive defense is key: continuous patching, MFA everywhere, EDR alerts for encryption behavior, and a tested IR plan.  
> What’s your organization’s first line of defense against ransomware?  
>
> #CyberSecurity #Ransomware #InfoSec

*(The next day, the topic flips to phishing automatically.)*

---

## Why This Project Matters
- **Automation**: Real-world integration of Zapier, APIs, and lightweight code.
- **Security Awareness**: Consistent, timely messaging on phishing/ransomware.
- **Professional Branding**: Keeps your LinkedIn active with minimal effort.
- **Resume Impact**: Demonstrates initiative and hands-on AI + automation skills.

---

## Roadmap
- Rotate across more topics (e.g., MFA, social engineering, cloud security).
- Add Slack/MS Teams notifications after posting.
- Attach branded images via hosted URLs in the LinkedIn step.
- Add A/B prompt variants and track performance.

---

## Author
**Mamurhomu Adugbo**  
LinkedIn: *add your profile link here*  
Email: *add your email here*
