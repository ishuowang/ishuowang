<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:020024,45:090979,100:00D4FF&height=205&section=header&text=ishuowang&fontSize=64&fontColor=ffffff&animation=fadeIn&fontAlignY=37&desc=RESEARCH%20%C2%B7%20SECURITY%20%C2%B7%20ENGINEERING&descAlignY=60&descSize=17" alt="Cyber gradient header" />

<a href="https://github.com/ishuowang">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&pause=1100&color=00D9F5&center=true&vCenter=true&width=780&lines=AI+%2F+ML+Research;Security+%26+CTF;Self-hosted+Systems;Developer+Tools;Build+%E2%86%92+Break+%E2%86%92+Learn+%E2%86%92+Repeat" alt="Typing introduction" />
</a>

<br />

<a href="https://orcid.org/0000-0001-6093-6378">
  <img src="https://img.shields.io/badge/ORCID-0000--0001--6093--6378-A6CE39?style=flat-square&logo=orcid&logoColor=white" alt="ORCID" />
</a>
<a href="https://doi.org/10.1016/j.bspc.2026.110900">
  <img src="https://img.shields.io/badge/DOI-10.1016%2Fj.bspc.2026.110900-0066CC?style=flat-square&logo=doi&logoColor=white" alt="SaTaNet DOI" />
</a>
<a href="https://github.com/ishuowang?tab=followers">
  <img src="https://img.shields.io/github/followers/ishuowang?style=flat-square&logo=github&label=Followers&color=7b2cff" alt="GitHub followers" />
</a>

</div>

## 👋 关于我 · About

你好，我是 **ishuowang**。喜欢把研究问题变成可运行的系统，也喜欢从漏洞、协议和边界条件中理解软件。

I turn research questions into working systems — and use security thinking to understand how those systems behave at their edges.

~~~text
ishuowang@github:~$ ./whoami
role   : research-minded builder
focus  : AI/ML · Security/CTF · Developer Tools
method : understand deeply → build simply
status : always exploring
~~~

## 🎧 New project · Miusix

<div align="center">

<a href="https://github.com/ishuowang/miusix">
  <img width="96%" src="https://raw.githubusercontent.com/ishuowang/miusix/main/docs/images/miusix-web.png" alt="Miusix self-hosted music player for Web, iOS and Android" />
</a>

### [MIUSIX — own the player, own the server](https://github.com/ishuowang/miusix)

**Self-hosted music server and tactile cross-platform player for Web, iOS, and Android.**

Search through a provider adapter, cache authorized media with yt-dlp, stream it from your own Fastify server, expose it through Cloudflare Tunnel, and deploy the React experience with Vercel.

[![Miusix](https://img.shields.io/badge/OPEN_Miusix-FF5A3C?style=for-the-badge&logo=applemusic&logoColor=white)](https://github.com/ishuowang/miusix)
[![Live](https://img.shields.io/badge/LIVE_PLAYER-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://miusix.vercel.app)
[![Stack](https://img.shields.io/badge/React_·_Expo_·_Fastify_·_yt--dlp-172026?style=for-the-badge)](https://github.com/ishuowang/miusix#how-the-pieces-connect)

</div>

```mermaid
flowchart LR
    Web["Web · Vercel"] --> Edge["Cloudflare Tunnel"]
    Mobile["iOS / Android"] --> Edge
    Edge --> API["Self-hosted Fastify API"]
    API --> DB[("Supabase / PostgreSQL")]
    API --> Media[("Private media storage")]
    API --> YT["yt-dlp provider adapter"]
```

## 🔬 Research highlight

### [SaTaNet — Structure-aware & Texture-aware Network](https://github.com/ishuowang/SaTaNet)

An end-to-end network for **cephalometric landmark localization**, designed to combine global anatomical structure with local landmark-specific texture information.

- 📄 **Paper:** [Biomedical Signal Processing and Control, 2026](https://doi.org/10.1016/j.bspc.2026.110900)
- 🧠 **Method:** structure awareness + texture awareness + multiscale attention
- 🧪 **Stack:** Python · PyTorch · CUDA
- 🪪 **Research profile:** [ORCID 0000-0001-6093-6378](https://orcid.org/0000-0001-6093-6378)

## 🚀 Selected work

| Project | What it explores | Signal |
| :-- | :-- | :-- |
| [Miusix](https://github.com/ishuowang/miusix) | Self-hosted music server and tactile Web/iOS/Android player | React · Expo · Fastify · yt-dlp |
| [SaTaNet](https://github.com/ishuowang/SaTaNet) | Medical-image landmark localization with deep learning | PyTorch · Research |
| [PowerTray](https://github.com/ishuowang/PowerTray) | A lightweight translation-focused desktop utility | Tooling · Desktop |
| [pacman-ctf](https://github.com/ishuowang/pacman-ctf) | Python 3 AI-agent playground based on Berkeley CS188 | AI Agents · Search |
| [UCSC-CSE101](https://github.com/ishuowang/UCSC-CSE101) | Data structures and algorithms learning archive | C++ · Algorithms |

<div align="center">

<a href="https://github.com/ishuowang?tab=repositories">
  <img src="https://img.shields.io/badge/Explore_all_repositories-0D1117?style=for-the-badge&logo=github&logoColor=white" alt="Explore all repositories" />
</a>

</div>

## 🧬 Tech constellation

<div align="center">

<img src="https://skillicons.dev/icons?i=python,pytorch,cpp,c,js,bash,linux,docker,git,github,vscode&perline=11" alt="Technology stack" />

<br /><br />

<img src="https://img.shields.io/badge/AI%20%2F%20ML-0D1117?style=flat-square&logo=pytorch&logoColor=EE4C2C" alt="AI and machine learning" />
<img src="https://img.shields.io/badge/SECURITY%20%2F%20CTF-0D1117?style=flat-square&logo=hackthebox&logoColor=9FEF00" alt="Security and CTF" />
<img src="https://img.shields.io/badge/SYSTEMS-0D1117?style=flat-square&logo=linux&logoColor=FCC624" alt="Systems" />
<img src="https://img.shields.io/badge/TOOLS%20%2F%20AUTOMATION-0D1117?style=flat-square&logo=gnubash&logoColor=4EAA25" alt="Tools and automation" />

</div>

## 📡 Activity

<div align="center">

<img width="49%" src="https://github-readme-stats.vercel.app/api?username=ishuowang&show_icons=true&theme=tokyonight&hide_border=true&bg_color=00000000&rank_icon=github" alt="GitHub statistics" />
<img width="49%" src="https://streak-stats.demolab.com?user=ishuowang&theme=tokyonight&hide_border=true&background=00000000" alt="GitHub contribution streak" />

<img width="98%" src="https://github-readme-activity-graph.vercel.app/graph?username=ishuowang&theme=tokyo-night&hide_border=true&bg_color=00000000&area=true" alt="Contribution activity graph" />

</div>

<div align="center">

### Stay curious. Understand deeply. Build something real.

</div>
