# 📚 IT Troubleshooting Knowledge Base

> **A help desk project: tested, step-by-step guides for common tech problems, each written as a short case study with measured results and a plain-English message for the user.**

<!-- HERO PICTURE: your best screenshot, such as your articles in the osTicket knowledge base -->
![Knowledge base articles in osTicket](images/kb-overview.png)
*Figure 1: [One sentence on what this shows and why it matters.]*

---

## 📋 Project Overview

| Item | Detail |
| --- | --- |
| **Project type** | Troubleshooting documentation and knowledge base |
| **Skills demonstrated** | Troubleshooting, network diagnostics, hardware diagnostics, documentation, user communication |
| **Tools used** | Windows 11, Command Prompt, PowerShell, osTicket, Microsoft Azure, GitHub |
| **Articles completed** | [2] |
| **Time to complete** | [for example, 2 weekends] |
| **Difficulty** | Beginner to Intermediate |

---

## 🎯 Why I Built This

Help desks see the same problems over and over. When a fix is written down once, the whole team solves it faster. I reproduced each problem in a lab, measured it, fixed it, proved the fix, and wrote it up twice: once for technicians and once, in plain English, for the user.

---

## 🧭 My Troubleshooting Method

1. Identify the problem
2. Form a theory of the likely cause
3. Test the theory
4. Plan the fix
5. Apply the fix, or escalate
6. Verify everything works
7. Document what happened

---

## 📖 Articles

| ID | Problem | Category | Result |
| --- | --- | --- | --- |
| [KB-001](articles/network-and-internet/KB-001-no-internet-dns.md) | No internet (DNS problem) | Network and Internet | [for example, restored in 12 minutes] |
| [KB-002](articles/hardware/KB-002-slow-boot-ssd-upgrade.md) | Slow-booting PC (HDD to SSD) | Hardware | Boot time reduced from [X] to [Y] |

---

## ⭐ Featured Case: KB-002, Slow-Booting PC (HDD to SSD)

**The ticket (simulated):**

> *"My computer takes forever to start up. It used to be fast, but now I can make coffee while I wait."*

### 🔍 Diagnosis

The symptom was a boot time that had grown very slow. Common causes include a slow mechanical hard drive, too many startup programs, malware, or too little RAM. I timed the boot with a stopwatch (average of three tries), then checked the drive type and health in Task Manager and PowerShell. [Describe what you found, for example: "The computer used a mechanical hard drive, which was the main bottleneck."]

![Stopwatch showing the slow boot time](images/kb-002-fig-1-before.png)
*Figure 2: [What you see, and why it matters. For example: "Boot time measured at 3 minutes 42 seconds before any fix."]*

### 🔧 The Fix

I backed up the user's files, replaced the hard drive with a solid-state drive, installed a fresh copy of Windows 11, and restored the files from the backup.

![The new SSD installed](images/kb-002-fig-2-ssd-installed.png)
*Figure 3: [What you see, and why it matters. For example: "The new SSD installed in place of the old hard drive."]*

### ✅ Verification

| Metric | Before | After | Result |
| --- | --- | --- | --- |
| Boot time (average of 3 tries) | [X] | [Y] | Reduced by [Z]% |
| Drive type and health | HDD, [status] | SSD, Healthy | Fixed |
| Normal use without waiting | No | Yes | Fixed |

![Stopwatch showing the fast boot time](images/kb-002-fig-3-after.png)
*Figure 4: [What you see, and why it matters. For example: "Boot time measured at 22 seconds after the upgrade."]*

**Before and after recording:** [link to videos/kb-002-before-after.mp4, or delete this line]

**Message sent to the user:**

> *"[Paste your plain-English message to the user from your article.]"*

[Read the full article](articles/hardware/KB-002-slow-boot-ssd-upgrade.md)

---

## 📖 Also in this Knowledge Base: KB-001, No Internet (DNS Problem)

**The ticket (simulated):**

> *"I can't get online. My computer says it's connected, but no websites will load, and I have a meeting in 20 minutes."*

### 🔍 Diagnosis

The computer showed a working connection but could not reach any websites. This pattern usually points to a DNS failure rather than a dropped connection. I confirmed it by testing an IP address directly (which worked) and then a website name (which failed), which isolated the problem to name lookups.

![Ping results showing a DNS failure](images/kb-001-fig-1-dns-fail.png)
*Figure 5: Pinging an IP address works, but pinging a website name fails, which shows the computer is online but can't look up names.*

### 🔧 The Fix

I flushed the DNS cache first, which didn't help. Running `ipconfig /all` showed the adapter's DNS server was set to an address that doesn't answer. I confirmed the cause by temporarily pointing to a public DNS server, which made names resolve. Then I set the adapter back to obtain DNS automatically.

![Flushing the DNS cache](images/kb-001-fig-2-flushdns.png)
*Figure 6: [What you see, and why it matters.]*

### ✅ Verification

| Metric | Before | After | Result |
| --- | --- | --- | --- |
| Can load a website | No | Yes | Fixed |
| `nslookup google.com` returns an answer | No | Yes | Fixed |
| Time to resolve | n/a | [your time] | Resolved |

![A website loading after the fix](images/kb-001-fig-3-verified.png)
*Figure 7: [What you see, and why it matters.]*

**Message sent to the user:**

> *"[Paste your plain-English message to the user from your article.]"*

[Read the full article](articles/network-and-internet/KB-001-no-internet-dns.md)

---

## 🖥️ Published in osTicket

The articles are also published in a working osTicket knowledge base, so help desk agents can search for them mid-ticket.

![osTicket knowledge base categories and articles](images/osticket-knowledge-base.png)
*Figure 8: [What you see, and why it matters.]*

---

## 🧪 Lab Environment

- Windows 11 virtual machine on Microsoft Azure (for the DNS article)
- osTicket help desk system
- [Describe the computer used for the SSD upgrade, for example: a desktop with a 500 GB SATA SSD installed]

---

## 💡 What I Learned

- A "connected but not working" symptom is a clue, not a dead end. Testing by IP address and then by name isolates DNS in seconds.
- Measuring before and after is the only way to prove a fix worked.
- A slow boot has many possible causes. Checking the drive type and health first helps avoid chasing software fixes for a hardware problem.
- [Add one real lesson from your own lab, such as a dead end you hit.]

---

## 🔗 Related Projects

- [osTicket Help Desk Lab](https://github.com/DavidDanielz/osticket-prereqs)
- [Active Directory Lab](https://github.com/DavidDanielz/configure-ad)

## 👤 About Me

Entry-level IT support professional with years of customer service experience.
[LinkedIn](https://LinkedIn.com/in/daviddperalta) | DavidPeralta.Tech@gmail.com
