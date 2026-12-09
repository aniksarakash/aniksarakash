<p align="center">
  <a href="https://aniksarkerakash.com/">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (max-width: 600px), (prefers-reduced-motion: reduce) and (min-width: 768px) and (max-width: 960px)" srcset="https://raw.githubusercontent.com/aniksarakash/aniksarakash/main/assets/estate-phone-still.svg" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/aniksarakash/aniksarakash/main/assets/estate-still.svg" />
      <source media="(max-width: 600px), (min-width: 768px) and (max-width: 960px)" srcset="https://raw.githubusercontent.com/aniksarakash/aniksarakash/main/assets/estate-phone.svg" />
      <img src="./assets/estate.svg" width="100%" alt="Anik Sarker Akash, System Engineer. Opens aniksarkerakash.com. A paper model of a laptop, servers, network and printer, where red faults clear to blue one by one." />
    </picture>
  </a>
</p>

### Anik Sarker Akash, System Engineer in Dhaka, Bangladesh

L2 IT support and endpoints, automation, and managed print.

[info@aniksarkerakash.com](mailto:info@aniksarkerakash.com) · [LinkedIn](https://linkedin.com/in/aniksarkerakash) · [aniksarkerakash.com](https://aniksarkerakash.com/)

Since August 2024 I have worked at **Smart Printing Solutions**, a Ricoh partner, where I support servers, networks and print platforms for more than 30 enterprise clients. I am also the designated backup L2 support engineer for **Reckitt Bangladesh**.

- **Support:** ServiceNow, ITIL practice, Microsoft Intune, Entra ID, Active Directory, Microsoft 365
- **Systems:** Windows Server, VMware ESXi, Azure, networks, backup and recovery
- **Print:** YSoft SafeQ, MyQ X, PaperCut, Ricoh RSI
- **Automation:** PowerShell, Python, PHP, C#, SQL
- **AI tools:** Claude Code, Codex, Cursor, GitHub Copilot, local LLMs (Ollama, LM Studio)

<details>
<summary><b>The support work in detail</b></summary>

**For Reckitt Bangladesh, since January 2025, through Smart Printing Solutions**

- On-site cover while the primary engineer is on leave and during major incidents.
- Incidents and service requests in ServiceNow, under ITIL practice and within SLA.
- Entra ID and Active Directory accounts and groups, Intune enrolment and compliance.
- Service restored after access point failures, internet outages and service-down events, with root cause analysis.

**For enterprise clients, remote and on site**

- L2 incidents on Windows Server, VMware ESXi, LAN/WAN, VPN and managed print.
- Led containment, recovery and stakeholder communication for a ransomware incident at a client site, through to full service restoration.
- Technical liaison between clients and Ricoh, YSoft, MyQ and PaperCut, through to resolution.
- Managed print rollouts, server and VM builds, network equipment installation, Windows Server hardening.

**Systems and automation**

- Recovered the urgent virtual machines after two VMware ESXi failures, one of them after a power cut, by copying them straight off the drives.
- Built a scheduled PowerShell job that collects SQL Server, file share and SFTP backups into OneDrive for Business.

</details>

## Tools you can read

<p align="center">
  <a href="https://github.com/aniksarakash/VMFS-Recovery"><img src="./assets/tool-vmfs-recovery.svg" width="49%" alt="VMFS Recovery, PowerShell. Three virtual machines rising out of a bare drive." /></a>
  <a href="https://github.com/aniksarakash/scan-folder-acl-guardian"><img src="./assets/tool-acl-guardian.svg" width="49%" alt="Scan Folder ACL Guardian, PowerShell. A row of folders, with the owner's folder raised and sealed." /></a>
  <a href="https://github.com/aniksarakash/MyQ-Mono-Job-Redirect"><img src="./assets/tool-mono-redirect.svg" width="49%" alt="MyQ Mono Job Redirect, PHP. A black and white page routed from a colour printer to a mono printer." /></a>
  <a href="https://github.com/aniksarakash/DriveTester"><img src="./assets/tool-storagebench.svg" width="49%" alt="StorageBench, PowerShell. A drive held in a measuring jig, with the checks identity, health, speed and read-back." /></a>
</p>

- [VMFS Recovery](https://github.com/aniksarakash/VMFS-Recovery) (PowerShell) gets VMware virtual machines back from a bare VMFS6 datastore drive, on Windows.
- [Scan Folder ACL Guardian](https://github.com/aniksarakash/scan-folder-acl-guardian) (PowerShell) keeps each user's scan folder readable by its owner only.
- [MyQ Mono Job Redirect](https://github.com/aniksarakash/MyQ-Mono-Job-Redirect) (PHP) keeps black and white jobs off colour printers, on the print server.
- [StorageBench](https://github.com/aniksarakash/DriveTester) (PowerShell, in the DriveTester repository) checks a drive you do not trust: what it really is, its health, its speed, and a write and read-back test.

Most of my work is for my employer, so its source is private. One example is **Print Package Studio**: a printer driver goes in, and a signed, silent installer for Intune, GPO or SCCM comes out (Python, 293 passing tests). The [portfolio](https://aniksarkerakash.com/#projects) shows it as a working model.

## Building with AI

<p align="center">
  <a href="https://aniksarkerakash.com/lab/prompt"><img src="./assets/ai-agents.svg" width="49%" alt="Building with AI, Claude Code and Codex. A written spec goes to a laptop running a coding agent, and a checked, sealed package comes out. Opens the Prompt Compiler." /></a>
  <a href="https://aniksarkerakash.com/blog/running-ai-on-your-own-computer"><img src="./assets/ai-local.svg" width="49%" alt="Testing local models, Ollama and LM Studio. A computer with a language model inside and its network cable unplugged. Opens the guide to local AI." /></a>
</p>

- **Rapid development:** I build with coding agents every day, including Claude Code and Codex. Work starts from a written spec, and tests decide what ships.
- **Local models:** I deploy and test local LLMs with Ollama and LM Studio, for work that should stay private. My [guide to local AI](https://aniksarkerakash.com/blog/running-ai-on-your-own-computer) covers what runs, how fast, and what it costs.
- **Teaching:** I have mentored more than 15 colleagues on AI coding tools.
- **Try it:** the [Prompt Compiler](https://aniksarkerakash.com/lab/prompt) turns a rough request into a structured prompt, in the browser.

**Side experiments in the browser:** [Quantum Horizon](https://aniksarkerakash.com/lab/quantum) · [Wind Chimes](https://aniksarkerakash.com/lab/chimes) · [Steering Console](https://aniksarkerakash.com/lab/steering)

<details>
<summary><b>Latest writing</b></summary>

<!-- BLOG-POST-LIST:START -->
- [The datastore was gone, the VMs were not: power cuts, consumer SSDs and VMware](https://aniksarkerakash.com/blog/power-cut-consumer-ssd-vmware)
- [Running AI on your own computer buys control, not savings: what runs, how fast, and what it costs in taka](https://aniksarkerakash.com/blog/running-ai-on-your-own-computer)
- [Is your $20 AI plan a subsidy? What the filings show, what a tenfold price would do, and what to use if you cannot pay](https://aniksarkerakash.com/blog/is-your-20-dollar-ai-plan-a-subsidy)
- [Not broken, not safe to wait: RSA, post-quantum cryptography and what AI changed](https://aniksarkerakash.com/blog/not-broken-not-safe-to-wait)
- [Misconfigured, or rushed? A month of outages, AI at both ends of the wire, and machines we cannot read](https://aniksarkerakash.com/blog/misconfigured-or-rushed)

<!-- BLOG-POST-LIST:END -->

</details>

<details>
<summary><b>Education, certificates and languages</b></summary>

- B.Tech, Computer Science and Engineering, MNNIT Allahabad, India, 2023
- Google Professional Certificates: IT Support, IT Automation with Python, Project Management, Data Analytics, UX Design
- Enterprise Security, Bertelsmann (Udacity), 2024
- English (IELTS Academic 7.0, CEFR C1), Bengali (native), Hindi (fluent)

</details>
