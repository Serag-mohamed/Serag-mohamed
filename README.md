<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,14,30&height=230&section=header&text=Siraj%20Mohamed&fontSize=64&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=DevOps&descSize=26&descAlignY=58" alt="header" width="100%"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=2F81F7&center=true&vCenter=true&width=750&lines=Linux+%7C+Docker+%7C+Bash+%7C+Git;Containerizing+and+automating+real+applications;Learning+CI%2FCD%2C+Cloud+%26+Infrastructure+as+Code;Always+Learning+%26+Building" alt="Typing SVG" />

<br/>

<p>
  <a href="https://www.linkedin.com/in/siraj-mohamed-510a79348"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
  <a href="https://github.com/Serag-mohamed"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/></a>
  <a href="mailto:serag9923@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/></a>
  <a href="https://t.me/SirajMohamed1"><img src="https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white"/></a>
</p>

<p>
  <img src="https://img.shields.io/badge/Focus-DevOps-2EA043?style=flat-square&logo=target&logoColor=white"/>
  <img src="https://img.shields.io/badge/Location-Egypt-C8102E?style=flat-square&logo=googlemaps&logoColor=white"/>
</p>

</div>

---

## 🚀 About Me

I'm a Computer Science & AI student focused on **DevOps**.

My background in **.NET back-end development** helps me understand the applications I build, ship, and run. I've built REST APIs and web applications with ASP.NET Core and SQL Server, and now I'm focused on the other side: Linux, containers, automation, and delivery.

I learn best by **building**: setting things up, breaking them, and understanding why.

| | |
|---|---|
| 🎓 **Studying** | Computers & AI (Information Systems), Beni-Suef University, graduating 2027 |
| ⚙️ **Focus** | DevOps |
| 🔭 **Learning** | CI/CD, Cloud, Infrastructure as Code, Kubernetes |

---

## 🧰 Tech Stack

<table>
<tr>
<td width="50%" valign="top">

**🐧 OS & Scripting**

<img src="https://img.shields.io/badge/Linux_Administration_I_%26_II-FCC624?style=flat-square&logo=linux&logoColor=black"/>
<img src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white"/>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>

</td>
<td width="50%" valign="top">

**📦 Containers**

<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>

</td>
</tr>
<tr>
<td valign="top">

**🔀 Version Control**

<img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white"/>
<img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white"/>

</td>
<td valign="top">

**🌐 Networking**

<img src="https://img.shields.io/badge/Computer_Networking-0B7285?style=flat-square"/>

</td>
</tr>
<tr>
<td colspan="2" valign="top">

**💻 Development Background**

<img src="https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white"/>
<img src="https://img.shields.io/badge/ASP.NET_Core-512BD4?style=flat-square&logo=dotnet&logoColor=white"/>
<img src="https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white"/>
<img src="https://img.shields.io/badge/RESTful_APIs-02569B?style=flat-square"/>

</td>
</tr>
</table>

---

## 🌟 Featured Projects

These are the applications I use to practice DevOps: containerizing them, automating their builds, and running them.

### ✈️ Flight Booking System API

> A **Modular Monolith** backend for managing flights, reservations, payments, and reporting.

<a href="https://github.com/Serag-mohamed/Flight-Booking-Api"><img src="https://img.shields.io/badge/VIEW_REPOSITORY-181717?style=for-the-badge&logo=github&logoColor=white"/></a>

```mermaid
flowchart LR
    Client([Client]) --> API[ASP.NET Core Web API]
    API --> ID[Identity]
    API --> FL[Flights]
    API --> BK[Bookings]
    API --> PY[Payments]
    API --> RP[Reporting]
    ID & FL & BK & PY & RP --> DB[(SQL Server<br/>schema per module)]
    BG[[Hosted Service:<br/>release expired seat holds]] --> BK
```

<details open>
<summary><b>✨ Key Features</b></summary>
<br/>

- 🧩 Modular Monolith with five independent modules: **Identity, Flights, Bookings, Payments, Reporting**
- 🗃️ Each module has its own **DbContext, database schema, and migrations**
- 🔐 JWT Authentication with **Refresh Token Rotation** and Role-Based Access Control
- ⏳ Temporary seat holds with automatic expiration through a background hosted service
- ⚔️ Optimistic concurrency and database constraints to help prevent double booking
- 🔁 Idempotent payment operations using `Idempotency-Key`

</details>

**Stack:** `.NET 8` · `ASP.NET Core Web API` · `EF Core` · `SQL Server` · `Docker` · `Swagger`

> [!NOTE]
> Payment processing is simulated. No real payment gateway or card processing is integrated.

---

### 🛒 E-Commerce RESTful API

> A backend API built with **Clean Architecture**, focusing on security, maintainability, and database management.

<a href="https://github.com/Serag-mohamed/E-Commerce-API"><img src="https://img.shields.io/badge/VIEW_REPOSITORY-181717?style=for-the-badge&logo=github&logoColor=white"/></a>

<details open>
<summary><b>✨ Key Features</b></summary>
<br/>

- 🏛️ Clean / Onion Architecture
- 🔐 JWT Authentication with Refresh Tokens and Role-Based Authorization
- ♻️ Soft Delete and Restore functionality
- 🚨 Centralized Exception Handling
- 🛍️ Product, Category, Cart, Order, and Review Management

</details>

**Stack:** `ASP.NET Core` · `EF Core` · `SQL Server` · `JWT`

---

## 🎯 Current Focus

| Area | What I'm working on |
|---|---|
| 🐧 **Linux** | System administration and command-line workflows |
| 🐳 **Containers** | Dockerizing my projects with Dockerfile and Docker Compose |
| 🔄 **Automation** | Bash scripting and CI/CD pipelines |
| ☁️ **Cloud & IaC** | Cloud fundamentals, Terraform, Ansible, Kubernetes |

---

## 🎓 Education & Certifications

<table>
<tr>
<td width="50%" valign="top">

### 🎓 B.Sc. Computers & AI
**Information Systems, Beni-Suef University**

- 📅 Expected Graduation: **2027**
- 📊 Cumulative GPA: **83% (Very Good)**

</td>
<td width="50%" valign="top">

### 📜 Certifications

- Docker Essentials: A Developer Introduction (IBM)
- Red Hat System Administration I (MaharaTech)
- Cloud Computing Foundations (Duke University)
- Cloud and Virtualization Concepts (MaharaTech)
- Computer Network Fundamentals (MaharaTech)
- Python Programming Basics (MaharaTech)

</td>
</tr>
</table>

---

## 📊 GitHub Statistics

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=Serag-mohamed&show_icons=true&theme=tokyonight&hide_border=true&rank_icon=github" alt="GitHub Stats"/>
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Serag-mohamed&layout=compact&theme=tokyonight&hide_border=true" alt="Top Languages"/>

<br/>

<img src="https://streak-stats.demolab.com?user=Serag-mohamed&theme=tokyonight&hide_border=true" alt="GitHub Streak"/>

</div>

---

## 🤝 Let's Connect

<div align="center">

<a href="https://www.linkedin.com/in/siraj-mohamed-510a79348"><img src="https://img.shields.io/badge/Connect%20on-LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
<a href="mailto:serag9923@gmail.com"><img src="https://img.shields.io/badge/Email-Me-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/></a>
<a href="https://t.me/SirajMohamed1"><img src="https://img.shields.io/badge/Message-Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white"/></a>

<br/><br/>

### 💡 *Keep Building. Keep Learning. Keep Improving.*

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,14,30&height=120&section=footer" alt="footer" width="100%"/>

</div>
