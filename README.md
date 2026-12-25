<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
    <img src="assets/header-light.svg" width="100%" alt="M Sufiyan Aasim">
  </picture>
</p>

<p align="center">
  <b>Software Engineering undergraduate working in MLOps and deployment</b><br>
  Quality assurance background since 2023, from SQA intern to Chief Quality Officer<br>
  Karachi, Pakistan
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/sufiyanaasim"><img src="assets/buttons/linkedin.svg" height="36" alt="LinkedIn"></a>
  <a href="mailto:sufiyanaasim@outlook.com"><img src="assets/buttons/email.svg" height="36" alt="Email sufiyanaasim@outlook.com"></a>
  <a href="https://orcid.org/0009-0003-3279-6453"><img src="assets/buttons/orcid.svg" height="36" alt="ORCID"></a>
</p>

<p align="center">
  <a href="#projects">Projects</a> &nbsp;·&nbsp;
  <a href="#research">Research</a> &nbsp;·&nbsp;
  <a href="#experience">Experience</a> &nbsp;·&nbsp;
  <a href="#skills">Skills</a> &nbsp;·&nbsp;
  <a href="#education">Education</a> &nbsp;·&nbsp;
  <a href="#certifications">Certifications</a>
</p>

## Projects

Select a project to expand it.

<details open>
<summary><b>QueueLess</b> · Queue management that serves and retrains its own models</summary>
<br>

Solo project, May to July 2026. Customers take a digital token, follow their position live and get notified when they are called.

- React, Express, Firebase and MongoDB, deployed on Vercel and Render, with four-level access control, an audit log and a RAG assistant over backend data.
- A gradient-boosting service-time model and Isolation Forest anomaly bounds, trained on simulated queue events. The API reloads new models without a restart and has a rule-based fallback.
- GitHub Actions retrains the models when the analytics code changes, runs 48 backend tests before each Render deploy, and builds the GHCR image with SBOM and provenance.

<a href="https://queueless-beta.vercel.app"><img src="assets/buttons/live.svg" height="36" alt="Open the QueueLess live app"></a>
<a href="https://github.com/SufiyanAasim/queueless"><img src="assets/buttons/source.svg" height="36" alt="QueueLess source code"></a>

</details>

<details>
<summary><b>SolarVision AR</b> · Flat-roof solar site assessment (final-year project, ongoing)</summary>
<br>

Team leader and product owner of a 3-person team. A phone-based AR app for surveying flat RCC roofs.

- The target is 5–10 cm accuracy in under 20 minutes per survey.
- Designing an on-device measurement core with ARCore that gives panel-fit, height-cap and winter-shade verdicts with U95 uncertainty.
- Each learned stage of the ML pipeline ships only after passing an accuracy gate declared in advance.
- A companion web portal for the installer company is in requirements gathering.

</details>

<details>
<summary><b>IGNIS</b> · Spaceflight fire-safety research console (NASA Space Apps 2026)</summary>
<br>

Built by a 3-person team over 24 NASA combustion research profiles.

- Compares seven Saffire burn cases with Moon Base atmosphere targets, and covers 154 smoke-detector rows with missing-data controls.
- Includes a claim checker that tests requested claims against 10 reviewed applicability rules.
- I deployed the web service on Render and connected its custom domain.

<a href="https://ignisatlis.earth"><img src="assets/buttons/live.svg" height="36" alt="Open the IGNIS live app"></a>

</details>

<details>
<summary><b>S-NIDS</b> · Network intrusion detection with three models side by side</summary>
<br>

Built with [Muhammad Taha Siddiqui](https://github.com/13eeCoder). A Python and Streamlit research project based on the NSL-KDD benchmark, not a production IDS.

- Runs Random Forest, Decision Tree and Isolation Forest on the same packets and turns their disagreements into a triage queue.
- Accepts live capture or a Wireshark file, with alerting, evidence exports and a read-only REST API.

<a href="https://s-nids-dashboard.onrender.com"><img src="assets/buttons/live.svg" height="36" alt="Open the S-NIDS live app"></a>
<a href="https://github.com/SufiyanAasim/smart-network-intrusion-detection-system"><img src="assets/buttons/source.svg" height="36" alt="S-NIDS source code"></a>

</details>

<details>
<summary><b>DigiWallSys</b> · Digital wallet on a double-entry ledger</summary>
<br>

A full-stack wallet with a Node.js and PostgreSQL backend and an Expo app for Android, iOS and web.

- Every transfer posts a balanced debit and credit, and ledger entries cannot be changed after insertion.
- QR payments, scheduled transfers, fraud limits, spending alerts and audited admin operations.

<a href="https://digiwallsys.vercel.app"><img src="assets/buttons/live.svg" height="36" alt="Open the DigiWallSys live app"></a>
<a href="https://github.com/SufiyanAasim/digiwallsys"><img src="assets/buttons/source.svg" height="36" alt="DigiWallSys source code"></a>

</details>

<details>
<summary><b>Process Monitor &amp; Manager</b> · Linux process control from the terminal</summary>
<br>

A menu-driven Bash CLI, a Zenity GUI and a live <code>curses</code> dashboard for Ubuntu and other Linux systems.

- Search, sort, suspend, resume and end processes, with load alerts and CSV export.
- Uses standard Linux tooling, with no third-party packages.

<a href="https://github.com/SufiyanAasim/process-monitor-manager"><img src="assets/buttons/source.svg" height="36" alt="Process Monitor and Manager source code"></a>

</details>

<br>

<a href="https://github.com/SufiyanAasim?tab=repositories"><img src="assets/buttons/repositories.svg" height="36" alt="All repositories"></a>

## Research

**Which gates matter? An empirical study of post-detection alert filtering for low-count business metrics**<br>
M. A. Akram (Project Leader) and M. S. Aasim (Researcher). Zenodo preprint, December 2026.

A pre-registered study of 4 alert gates in 12 configurations, with 6 anomaly detectors on 250 daily sales series from the M5 dataset. Every setup had the same false-alert budget.

| Finding | Result |
|:--|:--|
| Cooldown was the only gate that raised recall meaningfully | up to +9.6 pp on high-volume series |
| A drop-only gate reduced recall | 25.5 to 28.3 pp lower on low-count series |
| Poisson CUSUM caught more downward faults on low-count series | 42.7%, against at most 4.6% for symmetric single-day detectors |

<a href="https://doi.org/10.5281/zenodo.24883780"><img src="assets/buttons/preprint.svg" height="36" alt="Read the preprint on Zenodo"></a>

## Experience

<details open>
<summary><b>Instant Solutions Lab (ISL)</b> · SQE Executive · Apr 2026 – Jun 2026</summary>

- Ran API, UI/UX and functional testing across 7+ mobile and web products, using Android Studio and TestFlight.
- Triaged Android and iOS crash reports in Firebase Crashlytics and logged the reproducible ones with detailed steps.
- Wrote the documentation suite for CancunAI (SRS, FRS, Definition of Done, business logic, QA walkthroughs) and designed user flows for a Hospital Management System.

</details>

<details>
<summary><b>codiosync</b> · SQA Executive &amp; Founding Member · Sep 2025 – Dec 2025</summary>

- Ran manual and API regression cycles across 7 modules of themetalytics, a SaaS institute management system.
- Maintained QA documentation and coordinated defect tracking with sprint cycles.
- Handled sales and marketing for the product, including Meta Ads.

</details>

<details>
<summary><b>Quantaflix</b> · QA Engineer, then Chief Quality Officer · Apr 2025 – Oct 2025</summary>

- Promoted in June 2025 to lead a 3-person QA team, owning test planning, acceptance criteria and release readiness.
- Led QA for T.R.A.V.E.L, a SaaS B2C ERP, across booking, vendor-management and customer workflows.
- Standardized defect tracking in Jira and set up recurring quality reporting.
- As QA Engineer, logged 50+ UI and usability defects, 27 of them in the first run.

</details>

<details>
<summary><b>Clinet</b> · Co-Founder &amp; Business Administrator · Sep 2024 – Jan 2026</summary>

- Worked directly with SaaS clients and turned their pain points into product requirements.
- Delivered white-labeled standalone deployments for clients needing dedicated software.
- Validated role-based workflows on Travenet, the venture's CRM and ERP platform, and ran its sales and marketing.

</details>

<details>
<summary><b>YCSOL</b> · SQA Intern, then SQA Analyst · Aug 2023 – Aug 2024</summary>

- Promoted from intern to analyst in September 2023.
- Validated role-based access across admin, developer and financial roles on internal CRM/ERP platforms.
- Ran regression and sanity cycles on YourCloudCampus, a cloud campus management system.
- Wrote technical documentation and user manuals.

</details>

## Skills

| Area | Tools and methods |
|:--|:--|
| **MLOps and deployment** | `GitHub Actions` `Docker` `GHCR` `Render` `Vercel` `Continuous Training` `Model Serving` |
| **Machine learning** | `scikit-learn` `pandas` `NumPy` `Gradient Boosting` `Random Forest` `Isolation Forest` `Anomaly Detection` `RAG` |
| **Testing** | `Manual` `API` `Functional` `UI` `Regression` `Sanity` `Exploratory` `Access Control` `Defect Triage` |
| **QA documentation** | `Test Plans` `Test Cases` `Acceptance Criteria` `Defect Reports` `SRS/FRS` `User Manuals` |
| **Languages** | `Python` `JavaScript` `C#` `SQL` `Bash` |
| **Web and backend** | `React` `React Native` `Node.js` `Express.js` `ASP.NET Core MVC` `EF Core` `Firebase` `Supabase` |
| **Databases** | `PostgreSQL` `MySQL` `MongoDB` `SQLite` |
| **Tools** | `Jira` `Postman` `Firebase Crashlytics` `Android Studio` `TestFlight` `Git` |

**Exposure:** Apache Flink, Airflow, MLflow, Next.js, Nest.js, Angular, Laravel, PHP, Java, Selenium, JMeter

## Education

**Bachelor of Software Engineering**, Bahria University Karachi Campus. Expected 2027.<br>
PEC accredited, with a focus on AI/ML Engineering.

## Certifications

| Issuer | Certification | Year |
|:--|:--|:--|
| **SAP** | SAP Certified – Joule Studio Developer | 2026 |
| **Confluent** | Data Streaming Engineer – Architect<br>Data Streaming Engineer – Apache Flink<br>Data Streaming Engineer Foundations | 2026 |
| **Anthropic** | Claude with Amazon Bedrock<br>Claude on Google Cloud<br>Deploying Claude Enterprise with Confidence<br>AI Capabilities and Limitations | 2026 |
| **OpenAI** | Agents and Workflows<br>Build with Retrieval-Augmented Generation<br>Optimize AI Application Performance | 2026 |
| **NASA** | Space Apps Challenge – Galactic Problem Solver | 2026 |
| **Aptech** | Full-Stack Web Development<br>Digital Marketing &amp; SEO | 2024 |

---

<p align="center">
  Open to affiliation work and remote roles: <a href="mailto:sufiyanaasim@outlook.com">sufiyanaasim@outlook.com</a>
</p>
