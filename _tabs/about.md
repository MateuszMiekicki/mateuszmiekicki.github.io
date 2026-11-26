---
# the default layout is 'page'
icon: fas fa-info-circle
order: 4
---

## About Me

I am a C++ software engineer focused on code architecture and design. Since March 2022 I have been working on the 5G NR base station (gNB) control plane at Nokia in Wrocław: CU-CP and DU, in a large multi-team production codebase. I redesign interfaces and state machines, deliver changes in small reviewable steps, and turn 3GPP specifications into maintainable code backed by tests. Domain focus: Carrier Aggregation, UE capabilities and mobility.

I hold a B.Eng. in Computer Science from the Polish-Japanese Academy of Information Technology in Gdańsk (2019–2023), with a specialization in Artificial Intelligence.

## Experience

### **Nokia** — Software Engineer
#### Wrocław · March 2022 – present

5G NR base station (gNB) control plane, CU-CP and DU.

**Architecture and code design**

- Redesigned the Carrier Aggregation solution interface from a single uplink SCell to a group of SCells, enabling 3-carrier uplink CA (TDD+TDD+FDD). Adapted dependent logic (FDD checks, 2×MIMO validation, aggregated channel bandwidth, band-combination sorting) and split the change into staged, independently mergeable steps.
- Fixed a race condition in source-side Xn handover by redesigning the flow around explicit Boost.MSM state-machine events: a result status read by guards, single-purpose actions and a transition table that makes both paths visible. The redesign also exposed and fixed a defect in the abort path.
- Designed the target structure for a new UE capability data model and migrated it field by field in separate changes, then cleaned up the shared UE context data.
- Implemented UE capability structures directly from 3GPP TS 38.331 with serialization, and ASN.1 NR RRC deserializers; merged two inconsistent deserializers into one.
- Refactored for maintainability: moved shared checks into common utilities, replaced free functions with class methods, and removed dead code and obsolete headers.
- Turned developer flags into operator-configurable parameters and ran the full feature-flag lifecycle, including a parameter limiting how many UEs one CA re-evaluation cycle processes.

**Feature development**

- Developed downlink CA with 4, 5 and 6 component carriers across FDD, TDD and SDL cells, including measurement-triggered SCell addition (A4), SCell swap (A6) and aperiodic CSI.
- Delivered UE profile matching by IMEISV and chipset ID, and masked IMEISV transfer to the DU over F1AP.
- Fixed field-reported defects: a process crash caused by C++ object destruction order (fixed through member ordering), an overflowing gNB-CU-UP identifier type, and DU overload-protection timing.

**Testing**

- Covered every change with GoogleTest/GoogleMock unit tests and TTCN-3 component tests simulating the UE, DU, core network and neighbouring gNBs; about 13,000 lines of tests, tagged with requirements.

**Team**

- Member of an agile Scrum feature team: sprint planning, backlog refinement and retrospectives.
- Spent 8 months in the troubleshooting team, resolving customer defect reports together with system specification engineers.
- Trained students joining the troubleshooting team through consultations and learning materials.

`C++17/20/23` `Boost.MSM` `STL` `ASN.1` `GoogleTest` `GoogleMock` `TTCN-3` `Gerrit` `Jenkins` `Zuul` `CMake` `GDB` `Linux`

### **Projekt 206 s.c.** — C++ Developer
#### Sopot · August 2021 – February 2022

- Developed and maintained a large ERP product built on the MFC library.
- Implemented an in-house SMTP client for sending email from the ERP application.
- Took part in migrating the codebase from C++98 to C++17.
- Wrote T-SQL queries and managed data in Microsoft SQL Server.

`C++17` `MFC` `SMTP` `Microsoft SQL Server` `T-SQL`

## Education

**B.Eng. in Computer Science** — Polish-Japanese Academy of Information Technology (PJATK), Gdańsk, 2019–2023. Specialization: Artificial Intelligence.

**Member, Scientific Circle “Code”** — PJATK, Gdańsk, 2020–2021. Regular peer code reviews and talks on IT topics.

**Speaker, Ethics in an Engineer's View** — Gdańsk, January 2020. Talk on the history of artificial intelligence, its technical and social constraints, and the ethics of AI.

## Skills

- **Programming** — C++ (C++11 and newer), Boost (Boost.MSM), STL, TTCN-3, ASN.1, Python, T-SQL
- **Design** — interface design, state machines, refactoring, incremental migrations, RAII and object lifetime, feature flags
- **5G NR** — gNB (CU-CP, CU-UP, DU), RRC, F1AP, XnAP, NGAP, E1AP, 3GPP TS 38.331, Carrier Aggregation, handover, measurement reporting
- **Testing** — GoogleTest, GoogleMock, component testing (SCT), unit testing, requirements traceability
- **Tools and CI** — Git, Gerrit, Jenkins, Zuul, CMake, Ninja, clang-tidy, clang-format, GDB, Linux, Docker, Jira
- **Process** — Agile, Scrum, code review, acceptance criteria
- **AI tools** — Cursor, GitHub Copilot
- **Languages** — Polish (native), English (B1/B2)

## Contact

- Email: [miekickimateusz@gmail.com](mailto:miekickimateusz@gmail.com)
- LinkedIn: [miekicki](https://www.linkedin.com/in/miekicki/)
- GitHub: [MateuszMiekicki](https://github.com/MateuszMiekicki)
- Location: Bielsko-Biała, Poland
