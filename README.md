<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,65:1A110A,100:F97316&height=200&section=header&text=SOMNATH%20BHASKAR&fontSize=48&fontColor=FFFFFF&fontAlignY=38&desc=Building%20Digital%20Experiences.%20Engineering%20Real%20Solutions.&descSize=18&descAlignY=60&descColor=FB923C&animation=fadeIn" width="100%" alt="Somnath Bhaskar Banner" />

<a href="https://github.com/Somnath29">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=F97316&center=true&vCenter=true&width=440&lines=Full-Stack+Developer;Software+Engineer;Problem+Solver;CSE+Student" alt="Typing Animation: Full-Stack Developer, Software Engineer, Problem Solver, CSE Student" />
</a>

<p>
  <strong>Full-Stack Software Developer · Frontend, Backend &amp; Databases · B.Tech CSE @ Lovely Professional University</strong>
</p>

<p>
  <a href="https://www.linkedin.com/in/somnathbhaskar/">
    <img src="https://img.shields.io/badge/LinkedIn-0D1117?style=for-the-badge&logo=linkedin&logoColor=F97316&color=0D1117&labelColor=161B22" alt="LinkedIn" />
  </a>
  <a href="mailto:sombhaskar09@gmail.com">
    <img src="https://img.shields.io/badge/sombhaskar09%40gmail.com-0D1117?style=for-the-badge&logo=gmail&logoColor=F97316&color=0D1117&labelColor=161B22" alt="Email" />
  </a>
  <a href="https://github.com/Somnath29">
    <img src="https://img.shields.io/badge/GitHub-%40Somnath29-0D1117?style=for-the-badge&logo=github&logoColor=F97316&color=0D1117&labelColor=161B22" alt="GitHub" />
  </a>
</p>

</div>

---

## Developer Terminal

<table width="100%">
  <tr>
    <td>
      <code><strong>somnath@dev:~/profile</strong></code>
      <pre>&gt; whoami
Somnath Bhaskar

&gt; current_focus
Full-Stack Development | DSA | Software Engineering

&gt; philosophy
Think. Build. Test. Improve. Deliver.</pre>
    </td>
  </tr>
</table>

---

## Current Focus

- **Full-Stack Architecture:** Building end-to-end TypeScript, React, Next.js, and Node.js applications with clean API boundaries.
- **Backend &amp; Database Systems:** Designing PostgreSQL and MongoDB schemas, transactional concurrency controls, Prisma migrations, and JWT/RBAC security.
- **DSA &amp; CS Foundations:** Strengthening algorithmic problem solving in C++ alongside OOP, DBMS, Operating Systems, and Computer Networks.

---

## Full-Stack Skills Showcase

End-to-end engineering across **Frontend**, **Backend**, and **Databases**—combining responsive interfaces with transactional APIs and concurrency-safe data modeling.

| Layer | Technologies &amp; Engineering Depth |
| :--- | :--- |
| **Languages** | <img src="https://skillicons.dev/icons?i=cpp,java,py,js,ts&theme=dark" height="28" alt="Languages: C++, Java, Python, JavaScript, TypeScript" /><br/>`C++` · `Java` · `Python` · `JavaScript` · `TypeScript` |
| **Frontend** | <img src="https://skillicons.dev/icons?i=react,nextjs,html,css,tailwind&theme=dark" height="28" alt="Frontend: React.js, Next.js, HTML, CSS, Tailwind CSS" /><br/>`React.js` · `Next.js` · `HTML` · `CSS` · `Tailwind CSS` |
| **Backend &amp; APIs** | <img src="https://skillicons.dev/icons?i=nodejs,express&theme=dark" height="28" alt="Backend: Node.js, Express.js" /><br/>`Node.js` · `Express.js` · `REST APIs` · `JWT Authentication`<br/><sub>Transactional API design, 4-role RBAC, session revocation, input validation &amp; rate limiting</sub> |
| **Databases &amp; ORM** | <img src="https://skillicons.dev/icons?i=postgres,mongodb,prisma&theme=dark" height="28" alt="Databases: PostgreSQL, MongoDB, Prisma ORM" /><br/>`PostgreSQL` · `MongoDB` · `SQL` · `Prisma ORM` · `Neon`<br/><sub>Relational schema design, GiST exclusion constraints, advisory locks, migrations &amp; query indexing</sub> |
| **Tools** | <img src="https://skillicons.dev/icons?i=git,github,postman,vscode&theme=dark" height="28" alt="Tools: Git, GitHub, Postman, VS Code" /><br/>`Git` · `GitHub` · `Postman` · `VS Code` |
| **Core CS** | `DSA` · `OOP` · `DBMS` · `Operating Systems` · `Computer Networks` |

---

## Engineering Project Showcase

### Flagship Project

<table width="100%">
  <tr>
    <td>
      <h3>LPU Smart Campus Booking Platform</h3>
      <p>
        Enterprise-grade university resource, laboratory, and facility reservation platform engineered as a TypeScript monorepo with independent Requester and Admin portals backed by PostgreSQL and Prisma ORM.
      </p>
      <ul>
        <li><strong>Full-Stack Architecture:</strong> Next.js 14 requester portal &amp; API route layer, React + Vite admin portal, and shared TypeScript domain contracts (<code>@lpu/shared</code>).</li>
        <li><strong>Four-Role Authorization:</strong> Server-enforced RBAC across <code>STUDENT</code>, <code>FACULTY</code>, <code>DEPARTMENT_APPROVER</code>, and <code>ADMINISTRATOR</code> with revocable JWT sessions.</li>
        <li><strong>Booking &amp; Approval Workflows:</strong> 9-state booking machine, department-scoped review actions (<code>APPROVE</code> / <code>REJECT</code> / <code>MODIFY</code> / <code>REQUEST_INFO</code>), away delegation, and SLA escalation.</li>
        <li><strong>Concurrency &amp; Locking:</strong> PostgreSQL advisory transaction locking for concurrent operations, GiST exclusion constraints, row-level <code>FOR UPDATE</code> locks, and SHA-256 idempotency keys.</li>
        <li><strong>Availability Management:</strong> 48-slot (30-min) conflict engine evaluating operating hours, academic timetables, maintenance windows, blackout periods, and smart room allocation.</li>
        <li><strong>QR/PIN Check-In &amp; Admin Analytics:</strong> <code>scrypt</code>-hashed 6-digit PINs, <code>AES-256-GCM</code> venue QR secrets, automated no-show release cron, utilization metrics, and audit trails.</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/Next.js-0D1117?style=flat-square&logo=nextdotjs&logoColor=F97316" alt="Next.js" />
        <img src="https://img.shields.io/badge/React-0D1117?style=flat-square&logo=react&logoColor=F97316" alt="React" />
        <img src="https://img.shields.io/badge/TypeScript-0D1117?style=flat-square&logo=typescript&logoColor=F97316" alt="TypeScript" />
        <img src="https://img.shields.io/badge/PostgreSQL-0D1117?style=flat-square&logo=postgresql&logoColor=F97316" alt="PostgreSQL" />
        <img src="https://img.shields.io/badge/Prisma%20ORM-0D1117?style=flat-square&logo=prisma&logoColor=F97316" alt="Prisma ORM" />
        <img src="https://img.shields.io/badge/JWT%20Auth-0D1117?style=flat-square&logo=jsonwebtokens&logoColor=F97316" alt="JWT Auth" />
      </p>
      <p>
        <a href="https://github.com/Somnath29/Unified-Campus-Resource-Lab-and-Facility-Booking"><strong>Repository ↗</strong></a> · <a href="https://unified-campus-resource-lab-and-facility-booking-9q897irwu.vercel.app/login"><strong>Live Demo ↗</strong></a>
      </p>
    </td>
  </tr>
</table>

### Additional Engineering Projects

<table width="100%">
  <tr>
    <td>
      <h4>EcoShare – Smart Food Waste Management System</h4>
      <p>
        Full-stack food redistribution platform connecting donors, restaurants, students, NGOs, and administrators—built with REST APIs, JWT authentication, MongoDB, and Greedy &amp; Dijkstra algorithms for urgent surplus allocation.
      </p>
      <p>
        <img src="https://img.shields.io/badge/React-0D1117?style=flat-square&logo=react&logoColor=F97316" alt="React" />
        <img src="https://img.shields.io/badge/Node.js-0D1117?style=flat-square&logo=nodedotjs&logoColor=F97316" alt="Node.js" />
        <img src="https://img.shields.io/badge/Express.js-0D1117?style=flat-square&logo=express&logoColor=F97316" alt="Express.js" />
        <img src="https://img.shields.io/badge/MongoDB-0D1117?style=flat-square&logo=mongodb&logoColor=F97316" alt="MongoDB" />
        <img src="https://img.shields.io/badge/JWT%20Auth-0D1117?style=flat-square&logo=jsonwebtokens&logoColor=F97316" alt="JWT Auth" />
      </p>
      <p>
        <a href="https://github.com/Somnath29/EcoShare"><strong>Repository ↗</strong></a> · <a href="https://eco-share-smart-food-waste-manageme.vercel.app/"><strong>Live Demo ↗</strong></a>
      </p>
    </td>
  </tr>
  <tr>
    <td>
      <h4>AI Passive Income Advisor</h4>
      <p>
        Domain-restricted Generative AI financial advisor built with Python, Streamlit, and the Groq API (LLaMA 3.1 8B) to deliver personalized passive income and investment guidance by risk tolerance and time horizon.
      </p>
      <p>
        <img src="https://img.shields.io/badge/Python-0D1117?style=flat-square&logo=python&logoColor=F97316" alt="Python" />
        <img src="https://img.shields.io/badge/Streamlit-0D1117?style=flat-square&logo=streamlit&logoColor=F97316" alt="Streamlit" />
        <img src="https://img.shields.io/badge/Groq%20LLaMA%203.1%208B-0D1117?style=flat-square&logoColor=F97316" alt="Groq LLaMA 3.1 8B" />
        <img src="https://img.shields.io/badge/REST%20APIs-0D1117?style=flat-square&logo=fastapi&logoColor=F97316" alt="REST APIs" />
      </p>
      <p>
        <a href="https://github.com/Somnath29/AI-Passive-Income-Advisor"><strong>Repository ↗</strong></a>
      </p>
    </td>
  </tr>
  <tr>
    <td>
      <h4>Spare Co – Optimum Inventory Control System</h4>
      <p>
        Industrial spare parts and consumables inventory platform featuring Economic Order Quantity (EOQ) optimization, automated low-stock reorder alerts, machine-to-part tracking, and purchase order procurement workflows.
      </p>
      <p>
        <img src="https://img.shields.io/badge/Node.js-0D1117?style=flat-square&logo=nodedotjs&logoColor=F97316" alt="Node.js" />
        <img src="https://img.shields.io/badge/Express.js-0D1117?style=flat-square&logo=express&logoColor=F97316" alt="Express.js" />
        <img src="https://img.shields.io/badge/MongoDB-0D1117?style=flat-square&logo=mongodb&logoColor=F97316" alt="MongoDB" />
        <img src="https://img.shields.io/badge/JWT%20Auth-0D1117?style=flat-square&logo=jsonwebtokens&logoColor=F97316" alt="JWT Auth" />
        <img src="https://img.shields.io/badge/JavaScript-0D1117?style=flat-square&logo=javascript&logoColor=F97316" alt="JavaScript" />
      </p>
      <p>
        <a href="https://github.com/Somnath29/optimum-inventory-system"><strong>Repository ↗</strong></a> · <a href="https://optimum-inventory-system.vercel.app"><strong>Live Demo ↗</strong></a>
      </p>
    </td>
  </tr>
</table>

---

## GitHub Analytics

<div align="center">

<p>
  <img src="https://github-readme-stats.vercel.app/api?username=Somnath29&show_icons=true&bg_color=0D1117&title_color=F97316&icon_color=F97316&text_color=C9D1D9&border_color=30363D" height="175" alt="GitHub Statistics" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Somnath29&layout=compact&bg_color=0D1117&title_color=F97316&text_color=C9D1D9&border_color=30363D" height="175" alt="Top Languages" />
</p>

<p>
  <img src="https://streak-stats.demolab.com?user=Somnath29&background=0D1117&border=30363D&stroke=30363D&ring=F97316&fire=F97316&currStreakNum=FFFFFF&sideNums=FFFFFF&currStreakLabel=F97316&sideLabels=C9D1D9&dates=8B949E" alt="GitHub Contribution Streak" />
</p>

<p>
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Somnath29&theme=github_dark" alt="GitHub Contribution Graph and Profile Details" />
</p>

</div>

---

## Achievements

- **NPTEL Elite in Software Testing** — Top 5% among 8,371 candidates
- **O Grade** — DSA Placement Bootcamp
- **Second Place** — TRINETRA Hackathon
- **First Rank** — Placement Readiness Battle Extempore

---

<div align="center">

<p>
  <strong>Open to Full-Stack &amp; Software Engineering internships and collaborative engineering projects.</strong>
</p>

<p>
  <a href="mailto:sombhaskar09@gmail.com">
    <img src="https://img.shields.io/badge/Email%20Me-sombhaskar09%40gmail.com-0D1117?style=for-the-badge&logo=gmail&logoColor=F97316&labelColor=161B22" alt="Email Somnath Bhaskar" />
  </a>
  <a href="https://www.linkedin.com/in/somnathbhaskar/">
    <img src="https://img.shields.io/badge/Connect-LinkedIn-0D1117?style=for-the-badge&logo=linkedin&logoColor=F97316&labelColor=161B22" alt="LinkedIn Profile" />
  </a>
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,65:1A110A,100:F97316&height=130&section=footer&text=LET%27S%20BUILD%20SOMETHING%20MEANINGFUL.&fontSize=28&fontColor=FFFFFF&fontAlignY=64&animation=fadeIn" width="100%" alt="Let's Build Something Meaningful" />

</div>
