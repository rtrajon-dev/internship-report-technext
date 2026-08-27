**Internship Report**

# 1. Cover Page

**Title:** Internship Report on Mobile Application Development at Technext Limited

**Submitted by:**

- **Student Name:** Rajon Talukdar
- **Registration / ID Number:** 213-134-004
- **Degree Program:** BSc in Software Engineering
- **University:** Metropolitan University
- **Department:** Department of Software Engineering

**Internship Details:**

- **Organization:** Technext Limited
- **Role:** Mobile Application Developer (Intern)
- **Internship Duration:** September 2025 -- March 2026 (6 Months)
- **Submission Date:** April 2026

![EnergieBee app logo](./energiebee_media_small/eb_logo.png){width="1.6in"}

*EnergieBee® Smart Home — the flagship Flutter client project I contributed to during this internship.*

# 2. Letter of Completion / Certificate

*The internship completion certificate issued by Technext Limited is attached at the end of this report in the Appendices section.*

# 3. Acknowledgment

I would like to express my sincere gratitude to **Technext Limited** for granting me the opportunity to serve as a Mobile Application Developer Intern for six months. The experience has shaped my growth as a software engineer in ways that classroom learning alone could not.

I am deeply thankful to my **company supervisor and mentor at Technext**, whose continuous technical guidance, code reviews, and feedback helped me transition from research-oriented tasks to delivering production-grade client applications. The trust placed in me to work on real client projects such as **EnergieBee** and **CRIS (PTIQCS)** has been the single greatest contributor to my professional growth.

I am equally grateful to my **university supervisor and the faculty of the Department of Software Engineering, Metropolitan University**, for their academic guidance and for bridging classroom theory with industrial practice. A special thanks to my **teammates at Technext** --- particularly **Aminul vai**, with whom I collaborated on the CRIS mobile app --- and the senior developers who reviewed my pull requests and welcomed me into a real engineering team culture.

Finally, I acknowledge my **family and friends** for their patience and encouragement throughout the internship period, especially during months when I balanced internship deliverables with my undergraduate thesis work.

# 4. Executive Summary / Abstract

This report documents my **six-month internship (September 2025 -- March 2026) at Technext Limited**, where I served as a **Mobile Application Developer Intern**. The internship is a mandatory component of the BSc in Software Engineering program at Metropolitan University, designed to bridge academic learning with industry practice.

During the internship I progressed through three structured phases --- **research, learning, and production delivery**. I completed **7 formal research tasks** on mobile development approaches, security, authentication, and storage; built **8+ practice applications** including the full **QuizTech** Flutter app (5 APK iterations, 18 screens); and contributed to **2 live client projects** --- **EnergieBee** (Flutter energy-management app, 12+ modules) and **CRIS / PTIQCS** (React Native inspection-management app).

**Key technologies used:** Flutter, Dart, Riverpod, GoRouter, FVM, React Native, Expo, TypeScript, Node.js, Prisma ORM, Better-Auth, SQLite, Git/GitHub, GitHub Actions CI/CD, and EAS Build.

**Major learning outcomes:** clean architecture with feature-based folder structures, scalable state management with Riverpod, cross-platform mobile deployment (Android + iOS), production-grade CI/CD pipelines, code-quality tooling (Husky, commitlint, FVM), iterative client-driven release workflows, and team collaboration through Git/PR workflows.

**Tangible deliverables:** 7 research reports, 6+ APK builds, 2 client mobile apps in active development, 4 boilerplate/template contributions, 20+ technical documents, and 1 completed Coursera Flutter certification (5 modules).

![EnergieBee App Store cover banner](./energiebee_media_small/eb_app_store_cover.png){width="5.5in"}

*Figure 4.1 — EnergieBee® Smart Home app store listing.*

# 5. Table of Contents

  -----------------------------------------------------------------------
  **Section**     **Title**                              **Page**
  --------------- -------------------------------------- ----------------
  1               Cover Page                             1
  2               Letter of Completion / Certificate     2
  3               Acknowledgment                         2
  4               Executive Summary / Abstract           3
  5               Table of Contents                      4
  6               Introduction                           5
  7               Company Profile                        6
  8               Internship Work Description            7
  9               Learning Outcomes                      18
  10              Challenges Faced and Solutions         20
  11              Comparison with Academic Knowledge     22
  12              Conclusion                             24
  13              Recommendations                        25
  14              References                             26
  15              Appendices                             27
  -----------------------------------------------------------------------

*Page numbers are auto-generated in the final Word document.*

# 6. Introduction

## 6.1 Background of Internship

The **Bachelor of Science in Software Engineering** program at Metropolitan University requires every student to complete a supervised industrial internship before graduation. The purpose is to ensure that graduates do not enter the workforce with only theoretical knowledge, but with hands-on exposure to **real engineering teams, real codebases, real clients, and real deadlines**.

A university curriculum, no matter how rigorous, can only simulate industry. Production systems differ from academic projects in measurable ways: codebases are orders of magnitude larger, requirements change mid-development based on client feedback, code quality is enforced by tooling (linters, pre-commit hooks, CI checks) rather than personal discipline, a single feature is delivered through multiple iterations, and software is judged not only by correctness but by maintainability, readability, and team-fit.

My internship at Technext Limited fulfilled this purpose by placing me inside the mobile-app development team during a phase when the company was actively shipping client work.

## 6.2 Objectives of Internship

The objectives I set at the beginning of the internship were:

1. **Gain practical industry experience** in mobile application development using Flutter and React Native.
2. **Apply software engineering concepts** learned in university (OOP, design patterns, architecture, requirements engineering, version control) inside a production codebase.
3. **Learn industry workflows and tools** — Git/GitHub PR-based workflows, CI/CD pipelines, code reviews, ticket-based task management.
4. **Improve teamwork and communication** by collaborating with senior developers, fellow interns, and clients.
5. **Build a portfolio of shipped work** — research reports, practice apps, and contributions to live client products.
6. **Bridge the gap between classroom theory and industrial practice** by identifying skills that academia covered well versus those that needed to be learned on the job.

# 7. Company Profile

## 7.1 Organization Overview

**Technext Limited** is a software development company that delivers digital products and services to clients across multiple industries. The company specializes in **web applications, mobile applications, SaaS platforms, and custom software solutions** under a project-based engagement model, taking on client mandates from initial requirements gathering through to deployment and post-release maintenance. Technext places a strong emphasis on **engineering quality, modern tech stacks, and developer growth** — evidenced by the structured intern onboarding program (research → learning → practice → client work) that I went through.

## 7.2 Organizational Structure

The company is divided into several functional teams: **Mobile App Development Team** (Flutter and React Native client deliverables — the team I was placed in), **Web Development**, **UI/UX Design**, **Project Management** (managed through the **OneSuite** internal platform), and **Quality Assurance**. I reported to the mobile team lead and tracked work through OneSuite.

## 7.3 Products / Services

Technext's services include mobile application development (Flutter, React Native — Android + iOS), web application development, SaaS platform development, backend & API engineering, DevOps & CI/CD setup (GitHub Actions, EAS Build, app store deployment), design-to-development services, and long-term client engagements with ongoing maintenance. During my internship, the company was actively delivering **EnergieBee** and **CRIS / PTIQCS** — both of which I contributed to.

# 8. Internship Work Description

## 8.1 Roles and Responsibilities

My designation was **Mobile Application Developer Intern**. Responsibilities evolved across the six months in line with my growing competence — moving from research and self-learning into independent feature delivery on live client projects. Core daily responsibilities included: reading and understanding existing client codebases, implementing assigned features end-to-end (UI + state + API integration), writing reusable widgets, integrating REST APIs with proper error handling, performing bug fixes, submitting code via Git pull requests, updating task status on OneSuite, documenting features and architectural decisions, producing APK builds for QA, conducting research tasks and producing formal written reports, and collaborating with team members on shared modules.

## 8.2 Tools and Technologies Used

### Programming Languages

| **Language** | **Where Applied** |
|---|---|
| **Dart** | Flutter mobile apps — EnergieBee, QuizTech, all Flutter practice projects |
| **TypeScript** | CRIS (React Native), Code Scanner, EnergieBee backend |
| **JavaScript** | React Native projects, Node.js backend work |
| **Python** | Build automation scripts |
| **SQL** | Database schema for CRIS and EnergieBee backend |

### Frameworks & Libraries

| **Framework / Library** | **Purpose** | **Project** |
|---|---|---|
| **Flutter (3.x)** | Cross-platform mobile UI | EnergieBee, QuizTech, Boilerplates |
| **Riverpod** | State management (compile-safe) | EnergieBee (12+ modules) |
| **GoRouter** | Declarative navigation | EnergieBee |
| **Dio** | HTTP client for REST | EnergieBee |
| **Freezed** | Immutable data classes / unions | EnergieBee |
| **flutter_screenutil** | Responsive sizing | EnergieBee |
| **flutter_map** | Map / location picker | EnergieBee |
| **HugeIcons** | Modern icon library | EnergieBee |
| **React Native (Expo)** | Cross-platform mobile UI | CRIS, Code Scanner, DailyNotes |
| **Node.js / TypeScript** | Backend server runtime | EnergieBee backend |
| **Prisma ORM** | Type-safe database client | EnergieBee backend |
| **Better-Auth** | Auth library | EnergieBee Auth microservice |

### Tooling, DevOps & Project Management

**Git / GitHub** (version control + PR workflow); **GitHub Actions** (CI/CD for EnergieBee); **EAS Build** (cloud builds for CRIS); **FVM** (locked Flutter SDK per project); **Husky** + **Commitlint** (pre-commit quality gates); **VS Code**, **Android Studio**, **Xcode** chain; **SQLite** (EnergieBee), **MySQL** (CRIS); **OneSuite** (internal task management); GitHub Issues & PRs for code review.

### Knowledge Domains (Researched & Applied)

Mobile App Security (OWASP Mobile Top 10, secure storage, code obfuscation); Authentication & Authorization (OAuth 2.0, JWT, refresh tokens, MFA, biometric auth); Cross-Platform vs Native trade-offs; SharedPreferences vs Flutter Secure Storage; Dependency Injection; Clean Architecture; Material 3 and Glassmorphism UI; Localization (l10n); iOS deployment and code-signing.

## 8.3 Projects Completed

### Project 1 — Research Task 1: Native vs Cross-Platform Mobile App Development

**Date:** 19 Sep 2025. **What I Did:** Researched performance benchmarks, cost-to-deliver, development speed, maintainability, hot-reload availability, and platform-specific feature access. **Outcome:** Submitted DOCX + PDF report — my first formal deliverable to Technext.

### Project 2 — Research Task 2: In-Depth Research on Mobile Dev Approaches

**Date:** 24 – 26 Sep 2025. **What I Did:** Authored 4 individual reports — **Flutter, Native Android, Native iOS (Swift), and React Native** — covering language fundamentals, tooling, UI paradigm, ecosystem maturity, and deployment story. Then merged them into a single "all-in-one" reference document, and produced an AI-enhanced version for richer technical depth. **Outcome:** 7 deliverables, 20+ pages of analytical content.

### Project 3 — Research Task 3: Mobile App Security Best Practices

**Date:** 3 – 7 Oct 2025. Researched OWASP Mobile Top 10, threat modeling, secure data storage, network security (HTTPS, certificate pinning), code obfuscation (ProGuard/R8), input validation, and runtime protection. **Outcome:** 3 deliverables (draft, final DOCX, PDF) — became a team reference for subsequent security discussions.

### Project 4 — Research Task 4: Authentication & Authorization in Mobile Apps

**Date:** 7 – 8 Oct 2025. Covered OAuth 2.0 grant types, OpenID Connect, JWT structure and lifecycle, session vs token-based auth, refresh tokens, MFA, and biometric authentication. **Outcome:** DOCX + PDF formal report.

### Project 5 — Research Task 5: Login/Signup App Plan + JWT Deep Dive

**Date:** 8 – 10 Oct 2025. Wrote a day-by-day implementation breakdown for building a login/signup app; produced a separate JWT deep-dive covering header/payload/signature, HS256 vs RS256, verification flow, refresh-token rotation. **Outcome:** 3 deliverables; the plan became my first Flutter coding exercise.

### Project 6 — Research Task 6: SharedPreferences vs Flutter Secure Storage

**Date:** 13 Oct 2025. Compared shared_preferences (key-value, plaintext) with flutter_secure_storage (Keystore on Android, Keychain on iOS, encrypted); included data sensitivity decision matrix, performance, platform implementation, common pitfalls. **Outcome:** Comparative DOCX later applied directly to EnergieBee storage decisions.

### Project 7 — Research Task 7: QuizTech Flutter App (Full Build)

**Date:** 31 Oct – 21 Nov 2025 (~3 weeks). **Role:** Sole developer (UI, logic, state management, persistence, build, documentation). Built **18 screens** including app icon & splash, login, home, quiz display, timer-based gameplay, right/wrong-answer feedback, submit & score submission, quiz history, search, continue-pending-quiz, time-over auto-submit, drawer navigation, scores, score animation, profile, plus supporting/edge-case screens.

**Release Iterations — 5 APK builds in 7 days:**

| **Version** | **File** | **Date** | **Notes** |
|---|---|---|---|
| v1 | quiz-rajon.apk | 31 Oct 2025 | First playable build |
| v2 | quiztech-rajon.apk | 1 Nov 2025 | Post-review bug fixes |
| v3 | quiztech-rajon-two.apk | 4 Nov 2025 | Feature additions (history, search) |
| v4 | quiztech-rajon-third.apk | 5 Nov 2025 | UX refinements |
| v5 (final) | quiztech-rajon-four.apk | 6 Nov 2025 | Final stable build |

**Documentation:** Wrote *Quiz Tech Flutter App Developer Documentation* (DOCX/PDF). **Outcome:** First complete Flutter app shipped end-to-end. Screenshots: Appendix F.

### Project 8 — Boilerplate & Template Work

**Period:** Nov 2025 – Mar 2026 (4 projects). Contributed to the company's Flutter boilerplate: configured Husky pre-commit hooks, commitlint, launcher icons, native splash, FVM, `analysis_options.yaml` (Nov–Dec 2025). Authored **BoilerPlate Flow Documentation** — Full Data Flow, Logic Writing Flow, Example — used by other interns onboarding to the codebase. Configured the OueDyan boilerplate variant with Husky and i18n (Dec 2025). Created three Flutter default-theme projects (Mar 2026) separating theming concerns into a testable core.

### Project 9 — Coursera Flutter Development Certification

**Date:** 28 Dec 2025 – 16 Feb 2026 (~7 weeks). Completed 5 modules: Introduction to Flutter and Dart; Exploring Dart language internals; Working with Flutter (widget system, UI); Advanced Flutter (state, navigation, patterns); Final Project capstone. Wrote 3 self-authored cheat sheets and course notes. **Outcome:** Strengthened understanding of Dart features (mixins, isolates, futures/streams, null safety), advanced widget composition, and Flutter rendering pipeline — directly applied on EnergieBee.

### Project 10 — React Native + Expo Learning Track

**Date:** 11 – 17 Nov 2025 (15-day structured plan). Authored a 15-day learning schedule; completed React Fundamentals, Modern JavaScript (ES6+), TypeScript fundamentals — each with a DOCX deliverable. Built practice apps: **TodoApp** (React, 12 Nov 2025) and **DailyNotes** (Expo / RN, 13–17 Nov 2025). **Outcome:** Sufficient RN proficiency for the CRIS client project two months later.

### Project 11 — Dart Practice Projects

**Date:** 24 Dec 2025 – 16 Jan 2026. Five projects: dart_debug (debugging practice), first_project (language fundamentals), socond_task (second exercise), dependency_injection (hand-coded DI pattern for Flutter), snake (snake game — game loop, collision detection, OOP). **Outcome:** Built fluency in Dart-specific patterns that transferred directly to EnergieBee.

### Project 12 — Code Scanner App (React Native / Expo)

**Date:** 28 Jan 2026. Barcode / QR scanner built with Expo's camera API in TypeScript. **Outcome:** Working scanner + experience with native permission handling.

### Project 13 — CRIS (PTIQCS): Inspection Management Mobile App (Client)

**Duration:** 28 Jan – 28 Feb 2026 (~1 month). **Client:** PTIQCS. **Role:** Mobile App Developer (collaborator with Aminul vai). **Tech Stack:** React Native (Expo), TypeScript, feature-based architecture, EAS Build, SQL backend. **Modules I contributed to:**

| **Module** | **What I Built** |
|---|---|
| Authentication | Sign-in / Sign-up screens with secure auth flow |
| Dashboard | Data visualization with custom hooks + service layer |
| Inspection Management | List view, detail view, components, hooks, services, utilities — full module wiring |
| Profile Management | User profile screen and edit flow |
| Tab Navigation | Bottom-tab navigation for the authenticated app shell |
| Android Build | Configured EAS Build pipeline for Android APK output |

Worked alongside Aminul vai across two repository iterations; consolidated work into the main mobile app repo. Authored `cris-fix.docx` (27 Feb 2026) documenting reported issues and resolutions. **Outcome:** Functional inspection-management mobile app delivered for client review with EAS-built Android APK.

### Project 14 — EnergieBee: Energy Management Mobile App (Major Client Project)

**Duration:** 18 Feb 2026 – Mar 2026 (and continuing post-internship). **Client:** EnergieBee® (international energy-management platform). **Role:** Mobile App Developer — major contributor to core architecture and 12+ feature modules. **Tech Stack:** Flutter, Dart, Riverpod, GoRouter, FVM, flutter_screenutil, HugeIcons, flutter_map, Better-Auth, Prisma ORM, SQLite, GitHub Actions CI/CD, l10n.

![EnergieBee feature graphic with phone mockup](./energiebee_media_small/eb_feature_graphic.png){width="5.5in"}

*Figure 14.1 — EnergieBee® feature graphic. Phone mockup of the live "Good Morning" EPC dashboard alongside the Energiebee® logotype on a honeycomb backdrop.*

**App Foundation I Set Up:** Initial Flutter project with FVM-locked SDK; GoRouter declarative routing with named routes; Riverpod provider architecture + DI migration; light/dark themes, typography scale, color palette; flutter_screenutil responsive sizing; GitHub Actions CI/CD pipeline; native splash and launcher icon.

**Authentication & Onboarding:** Welcome, Sign-in, Sign-up (with validation, obscure password, input-field error states), Forgot Password, OTP Verification, Create Account, modal navigation + Material 3 bottom-sheet animations, social auth icons, full UI polishing.

**Home Dashboard:** Main dashboard with parent/child scroll handling, thermostat dial widget + card UI, room detail, boost-heating, geofencing, room-temperature, category tabs, room-card gradient colors, initial holiday-mode implementation.

**Device & Room Management:** Room & Device Detail API integration (Dio REST), room/device icons, Select-Room bottom sheet.

| **Form factor** | **Energy / EPC** | **Solar** | **Heating** |
|:---:|:---:|:---:|:---:|
| Android phone | ![Android Energy](./energiebee_media_small/eb_android_1.png){width="1.7in"} | ![Android Solar](./energiebee_media_small/eb_android_3.png){width="1.7in"} | ![Android Heating](./energiebee_media_small/eb_android_4.png){width="1.7in"} |

*Figure 14.2 — EnergieBee Home Dashboard tabs as shipped on Android phone. Left: Energy tab with EPC (D→B, £400/yr saving) and Tariff & provider. Middle: Solar tab with EPC solar potential (D→A) and installed solar inverter details. Right: Heating tab showing the installed Mitsubishi air-source heat pump and Smart Saving recommendations.*

**Settings & "More" Section:** Sign-out feature; Edit Tariff (provider selection, search, field updates); account input fields with validation; complete localization for the "More" section via `lib/l10n/`; theme state persistence via SharedPreferences.

**Shared / Global Widgets:** PrimaryButton, SecondaryButton, AppLogoFooter, InputField; HugeIcons migration across every screen; AppBar & NavBar hide-on-scroll behavior; location picker with `flutter_map`; frosted-glass UI effects (Glassmorphism); localization for location picker; EPC screen updates.

**Refactoring Contributions:** Centralized SharedPrefsService for all app preferences (one service instead of scattered calls); migrated widgets to ConsumerWidget for Riverpod API readiness; replaced inline button code with reusable PrimaryButton.

**Architecture Layers Contributed To (`lib/app/`):** di, env, network, router, services, shell, theme, utils.

**Feature Modules Built (`lib/features/`) — 12+ modules:** auth, home_dashboard, epc, holiday_mode, insights, mode_toggle, settings, onboarding, welcome_home, debug, more — plus `global_widgets/` and `l10n/`.

**Backend Contribution (R&D + Documentation):** Conducted R&D and selected **Node.js + TypeScript + Prisma ORM + Better-Auth + SQLite** after evaluating alternatives. Set up the backend server scaffold and database migrations; built the **Auth microservice** with Better-Auth; authored the comprehensive `SETUP_GUIDE.md` so teammates could onboard without my involvement.

**Cross-Platform Deployment:** Android full build on physical devices; iOS — created an **iOS Deployment Checklist** documenting code-signing, provisioning profiles, App Store Connect prerequisites; GitHub Actions CI/CD for automated artifacts on every push.

**Outcome:** Major contribution to a live, ongoing client product — touching the core architecture and the majority of user-facing features. EnergieBee is the centrepiece project of my internship. Complete screenshot inventory across all four form factors is provided in **Appendix F-2**.

### Project 15 (Brief Mention) — Independent / Parallel Work

Two parallel projects ran alongside the internship (explicitly **not part of the Technext internship**): **SaaS Gym Iron** — multi-tenant gym management SaaS (Laravel 12 + React 18 / Inertia.js + MySQL), delivered Sep 2025, currently serving 4 gyms in production (RBAC with 4 roles, Excel/PDF reporting, cron-based automation). **NutriAI (Undergraduate Thesis)** — AI-driven personalized diet planning: two-stage ML pipeline (Random Forest 78.80% + LightGBM 99.05%), Flutter mobile app, AdonisJS backend, two FastAPI ML microservices, deployed on AWS EC2.

## 8.4 Development Process / Workflow

The mobile team at Technext follows an **iterative, PR-based, sprint-driven workflow**:

**Daily workflow:** pick up tasks from OneSuite → sync with team lead on priorities → pull latest `main` and create a feature branch → implement locally using FVM-locked Flutter SDK → run `flutter analyze` / `flutter test` / Husky pre-commit hooks → push branch and open a GitHub PR with description + screenshots / demo APK → senior code review and address comments → GitHub Actions CI runs the build → merge after approval → update OneSuite task status.

**Iteration pattern:** Features are typically delivered in 3 – 5 iterations (initial → review feedback → bug-fix pass → polish → final approval). QuizTech's **5 APK releases in 7 days** is a textbook example.

**Code-quality enforcement:** Husky pre-commit hooks block bad code at commit time. Commitlint enforces Conventional Commit messages (`feat:`, `fix:`, `chore:`). FVM eliminates "works on my machine" SDK mismatches. GitHub Actions CI catches regressions before review.

**Client communication:** Channelled through team lead and project manager — never directly to me as an intern. Demo APKs were the primary stakeholder medium; bug reports came back through OneSuite tickets.

# 9. Learning Outcomes

## 9.1 Technical Skills Gained

### Mobile Development (Primary)

| **Skill** | **Level Reached** | **Where Demonstrated** |
|---|---|---|
| Flutter / Dart | Advanced | EnergieBee (12+ modules), QuizTech, theme system |
| Riverpod state management | Advanced | EnergieBee — all 12+ modules |
| GoRouter declarative navigation | Proficient | EnergieBee navigation graph |
| FVM (Flutter Version Mgmt) | Proficient | All Flutter projects |
| Clean architecture / feature-based folders | Advanced | EnergieBee, CRIS |
| Localization (l10n) | Proficient | EnergieBee multi-language |
| Material 3 + Glassmorphism UI | Proficient | EnergieBee frosted-glass screens |
| React Native / Expo | Intermediate | CRIS, Code Scanner, DailyNotes |
| TypeScript | Intermediate | CRIS, Code Scanner, EnergieBee backend |
| Cross-platform deployment (Android + iOS) | Proficient | EnergieBee, QuizTech, CRIS |

### Backend (Secondary)

Node.js + TypeScript (EnergieBee backend); Prisma ORM (schema, migrations, type-safe queries); Better-Auth (modern Node.js authentication library); REST API design and integration; SQLite for embedded storage.

### Tooling & DevOps

Git workflows (feature branches, PRs, rebasing, conflict resolution); GitHub Actions CI/CD; EAS Build (Expo cloud builds for Android/iOS); Husky + Commitlint pre-commit quality gates; iOS deployment chain (certificates, provisioning profiles, App Store Connect).

### Knowledge Domains

Mobile App Security (OWASP Mobile Top 10, secure storage, certificate pinning); Authentication (OAuth 2.0, JWT internals, refresh-token rotation, MFA, biometric); Dependency Injection patterns; Storage strategies (SharedPreferences vs Flutter Secure Storage decision matrix); Native vs Cross-Platform trade-offs.

## 9.2 Soft Skills Gained

**Teamwork.** Worked alongside Aminul vai on CRIS — split responsibilities, integrated work, resolved merge conflicts. Participated in code reviews — both submitting work for senior review and reading senior PRs to learn from feedback. Onboarded other interns onto the boilerplate by writing the BoilerPlate Flow documentation.

**Communication.** Wrote **20+ formal technical documents** — research reports, developer documentation, setup guides, architecture docs. Documented bug fixes in dedicated files. Sent concise, factual status updates through OneSuite.

**Time Management.** Authored a personal time-management plan (17 Nov 2025) early to handle parallel responsibilities. Successfully ran the **CRIS and EnergieBee client projects in parallel during February 2026** — my single highest-output month.

**Problem Solving.** Defaulted to a research-first approach when stuck on an unfamiliar framework: read docs, build the smallest reproducer, scale up. The MySQL Crash Recovery Guide was written after I resolved a local database crash — turning a personal blocker into a team-reference document.

**Professional Ethics.** Met every research-task deadline with both DOCX and PDF deliverables. Used OneSuite religiously. Took ownership of bugs introduced by my own commits and documented the resolutions.

# 10. Challenges Faced and Solutions

**Challenge 1 — Switching from Solo Coding to PR-Based Team Workflow.** Before the internship I had built projects (notably Gym Iron SaaS) entirely solo — `git commit` was a save button. At Technext every change had to go through a feature branch, a PR, a senior code review, and a CI pipeline. **Solution:** Studied the company boilerplate's commit-message conventions, set up Husky + commitlint locally, adopted small focused PRs. Senior reviewers' early feedback was harsh-but-fair; I treated each review as free mentorship. **Outcome:** By the EnergieBee phase, my PRs were merged with significantly fewer revision rounds than during the QuizTech phase.

**Challenge 2 — Understanding a Large Pre-Existing Codebase (EnergieBee).** EnergieBee was not a greenfield project; existing architecture (`lib/app/di/`, `lib/app/network/`, `lib/app/router/`, etc.) had to be understood before contributing. **Solution:** Spent the first week purely reading code, drew the navigation graph and data-flow on paper, and authored the BoilerPlate Flow documentation as a forcing function. **Outcome:** Independently building feature modules following existing patterns by the second week.

**Challenge 3 — Riverpod Learning Curve.** Riverpod's compile-time-safe provider model was significantly different from setState and Provider patterns I had used in QuizTech. **Solution:** Built a dedicated dependency-injection practice project (Jan 2026), then authored a personal Riverpod folder-structure reference (26 Feb 2026). **Outcome:** Riverpod became my default state-management choice — used across all 12+ EnergieBee modules.

**Challenge 4 — Running Two Client Projects in Parallel (Feb 2026).** February had both CRIS active work and EnergieBee kickoff. Daily context-switching between React Native and Flutter was draining. **Solution:** Strict time-blocking — mornings on one project, afternoons on the other — and identical git/branch discipline on both projects so context lost on one was not multiplied by tooling confusion. **Outcome:** Both projects met their February milestones.

**Challenge 5 — iOS Deployment Configuration (No Prior Mac Experience).** EnergieBee required iOS deployment, but I had limited prior exposure to certificates, provisioning profiles, and App Store Connect. **Solution:** Built an iOS Deployment Checklist as I learned, so each step had to be documented as I executed it. **Outcome:** iOS build configured; the checklist became the team's iOS-release reference.

**Challenge 6 — Tight Iteration Cycles (QuizTech: 5 APKs in 7 Days).** QuizTech required 5 successive APK builds within a single week, each addressing the previous build's review feedback. **Solution:** Treated each build as a mini-release — short PRs, focused fixes, no scope creep, immediate build-and-share, plus a per-release developer-doc. **Outcome:** Final v5 build was approved; iteration velocity itself became a documented strength.

**Challenge 7 — MySQL Database Crash During Development.** My local MySQL instance crashed during development, blocking client work. **Solution:** Diagnosed, recovered the data, and wrote up the recovery procedure as the MySQL Crash Recovery Guide (30 Jan 2026). **Outcome:** Recovered without data loss; the guide is a team reference.

**Challenge 8 — Choosing a Backend Stack for EnergieBee (R&D).** EnergieBee needed a backend and no stack decision had been made. **Solution:** Compared Express, AdonisJS, Fastify, and Nest.js across auth-library support, TypeScript ergonomics, ORM compatibility, and learning-curve. Recommended **Node.js + TypeScript + Prisma + Better-Auth + SQLite** and authored `SETUP_GUIDE.md`. **Outcome:** Backend direction approved; teammate continued the implementation against the guide.

# 11. Comparison with Academic Knowledge

## How University Knowledge Helped

| **Academic Subject** | **How It Helped on the Job** |
|---|---|
| Object-Oriented Programming | Dart is OOP-heavy — classes, mixins, generics, inheritance transferred directly |
| Data Structures & Algorithms | Quiz scoring, list filtering, timer-based state transitions in QuizTech |
| Software Engineering / SDLC | Understood Agile-style iteration; PR-based workflow felt natural |
| Database Systems (SQL) | EnergieBee backend schema work and CRIS SQL database setup |
| Web Technologies | TypeScript / JavaScript fluency for React Native projects |
| Software Design / Design Patterns | Recognized DI, Repository, Singleton patterns in the boilerplate |
| Requirements Engineering | Translating client feature requests into module-level deliverables |

## Skills That Were Missing from Academic Coverage

Modern reactive state management (Riverpod, Provider, BLoC) — university programs typically stop at MVC. Cross-platform mobile frameworks specifically (Flutter, React Native) — self-learned. Pre-commit hooks and code-quality tooling (Husky, commitlint, FVM, lint configurations). CI/CD pipelines (GitHub Actions, EAS Build). Git-based team workflows at industrial scale. Mobile-specific concerns (battery optimization, offline-first storage, secure storage on Keystore/Keychain, code signing, app-store deployment). Authentication libraries in production (JWT, OAuth 2.0, Better-Auth). Live-client iteration cadence — academic projects have a single submission; client projects have continuous releases.

## Gap Between Theory and Industry

The largest gaps I observed were not in *concepts* (academia covered these well) but in **tooling, workflow, and scale**: academic projects are single-developer, industry is collaborative from day one; academic code is graded once, industry code is peer-reviewed continuously; academic deadlines are soft, client deadlines are tied to billable hours; academic projects rarely exceed 5,000 lines, production codebases run into tens of thousands; academia teaches *what* a framework is, industry teaches *how to onboard onto an existing one in a week*. The internship was, in effect, the bridge across all of these gaps.

# 12. Conclusion

## Overall Experience

The six months at **Technext Limited** (September 2025 – March 2026) constitute the most concentrated period of professional growth I have experienced as a software engineer. I entered the internship with theoretical knowledge, a Coursera-level interest in Flutter, and a SaaS side-project under my belt. I exit it with **two client mobile applications**, a **completed Coursera certification**, **7 published research reports**, **8+ practice apps**, and **20+ technical documents** — and, more importantly, with the practical instincts of a working mobile developer.

The structure of the internship — research → learning → practice → client work — turned out to be exactly the scaffolding I needed. The early research phase (Tasks 1 – 6) gave me the vocabulary and mental models of mobile development before I wrote a single line of production code. The QuizTech build (Task 7) was the bridge into hands-on Flutter. The Coursera course and Dart practice projects deepened my Dart fluency. By the time CRIS and EnergieBee landed, I was ready to deliver.

## Career Impact

Concretely, this internship established Flutter and Riverpod as my primary mobile stack — a marketable specialization; gave me hands-on client-facing project experience (rare to obtain before graduation); built a public portfolio (research reports, APK builds, Git history); taught me the PR-based collaborative workflow that every modern engineering team uses; strengthened my cross-platform capability across Flutter and React Native; and validated my interest in mobile app engineering as a career direction.

## Importance of the Internship Experience

For BSc Software Engineering students, the internship is **the single highest-leverage component of the entire degree program**. Without this internship I would not have known what clean architecture *feels* like at scale, how Git workflows operate when more than one person commits, how code reviews shape engineering judgment, how to onboard onto an unfamiliar codebase in one week, or how CI/CD pipelines change the meaning of "done". These are the difference between a fresh graduate who can be assigned a task and one who cannot.

# 13. Recommendations

## 13.1 For the Company (Technext Limited)

1. **Maintain the research → learning → practice → client work onboarding structure** — the single most effective aspect of my internship.
2. **Maintain a public-internal "intern wall"** showcasing apps and research current and past interns have delivered (the QuizTech APK iterations and BoilerPlate Flow docs are examples).
3. **Formalize a knowledge-sharing session schedule** — short weekly or biweekly 15–20 minute knowledge shares where one engineer presents a tool, pattern, or recent learning.
4. **Standardize the "first PR" experience** — a starter ticket on the boilerplate repo that every new intern resolves in their first week.
5. **Expand the BoilerPlate Flow documentation** I authored into the official onboarding doc, so future interns have a written walkthrough of the data-flow patterns from day one.

## 13.2 For the University (Metropolitan University)

1. **Introduce a mandatory mobile-app development course** covering at least one of Flutter / React Native — mobile is no longer a niche.
2. **Teach Git as a multi-developer workflow**, not as `git commit` and `git push`. Feature branches, pull requests, code review, rebasing, conflict resolution should be required curriculum.
3. **Introduce CI/CD into a senior-year project course.** Even a basic GitHub Actions pipeline that runs tests on push would prepare students for industry expectations.
4. **Add code-quality tooling to coursework** — linters, formatters, pre-commit hooks. Students should encounter Husky / ESLint / Prettier / `flutter analyze` before graduation, not after.
5. **Encourage parallel projects in the final year** — small, scoped, industry-style projects with iterative submission rather than single big-bang submissions.
6. **Strengthen the internship-supervision feedback loop** — periodic check-ins between company supervisor, university supervisor, and student during the internship.

# 14. References

## Official Documentation

Flutter — https://docs.flutter.dev · Dart Language Tour — https://dart.dev/guides/language/language-tour · Riverpod — https://riverpod.dev · GoRouter — https://pub.dev/packages/go_router · React Native — https://reactnative.dev · Expo — https://docs.expo.dev · TypeScript Handbook — https://www.typescriptlang.org/docs · Node.js — https://nodejs.org/docs · Prisma — https://www.prisma.io/docs · Better-Auth — https://better-auth.com

## Security & Authentication

OWASP Mobile Top 10 — https://owasp.org/www-project-mobile-top-10 · RFC 7519 (JSON Web Tokens) — https://datatracker.ietf.org/doc/html/rfc7519 · OAuth 2.0 Framework — RFC 6749

## Courses

Coursera Flutter Development Specialization (5 modules, Dec 2025 – Feb 2026)

## Tools & Platforms

GitHub Actions — https://docs.github.com/actions · EAS Build — https://docs.expo.dev/build/introduction · FVM — https://fvm.app · Husky — https://typicode.github.io/husky · Commitlint — https://commitlint.js.org

## Internally Authored Deliverables (Self-Reference)

Tasks 1 – 7 research reports (Technext internal); Quiz Tech Flutter App Developer Documentation; BoilerPlate Flow Documentation (Full Data Flow, Logic Writing Flow); EnergieBee Backend `SETUP_GUIDE.md`; iOS Deployment Checklist (EnergieBee); MySQL Crash Recovery Guide.

# 15. Appendices

## Appendix A — Project Inventory Summary

| **Metric** | **Count** |
|---|---|
| Research tasks completed | 7 |
| Client projects contributed to | 2 (EnergieBee, CRIS / PTIQCS) |
| Apps built (research + practice + client) | 8+ |
| Feature modules developed in EnergieBee | 12+ |
| Architecture layers in EnergieBee | 8 (di, env, network, router, services, shell, theme, utils) |
| APK builds released | 6+ |
| Boilerplate / template projects contributed to | 4 |
| Technical documents authored | 20+ |
| Cheat sheets created | 3 |
| Courses completed | 1 (Coursera Flutter — 5 modules) |
| Languages used | 5 (Dart, TypeScript, JavaScript, Python, SQL) |
| Frameworks used | 10+ (Flutter, Riverpod, GoRouter, Dio, Freezed, React Native, Expo, Node.js, Prisma, Better-Auth, …) |

## Appendix B — Complete Timeline (Month-by-Month)

| **Month** | **Key Deliverables** |
|---|---|
| **Sep 2025** | Joined Technext. Task 1 (Native vs Cross-Platform). Task 2 (Mobile Dev Approaches — 7 deliverables). Work Log started. |
| **Oct 2025** | Tasks 3 – 6 (Security, Auth & Authz, JWT, SharedPref vs Secure Storage). First Flutter Login/Signup practice app. Test APK build. |
| **Nov 2025** | **Task 7 — QuizTech app (5 APKs, 18 screens, full documentation).** React Native + Expo 15-day learning plan. TodoApp + DailyNotes practice apps. Flutter mobile-app-template configured. |
| **Dec 2025** | BoilerPlate Flow documentation. OueDyan Boilerplate configured. Coursera Flutter Modules 1 – 4. 3 cheat sheets. Dart practice projects. |
| **Jan 2026** | Dart practice continued (DI, snake game). Code Scanner Expo app. MySQL Crash Recovery Guide. **CRIS project setup.** |
| **Feb 2026** | **CRIS active development** (auth, dashboard, inspections, profile, EAS build). **EnergieBee kickoff** (8+ modules + Riverpod + FVM). Coursera Module 5 complete. |
| **Mar 2026** | **EnergieBee major development** — Settings, global widgets, app shell, theming, EPC, debug tools, CI/CD, iOS deployment config. **Backend R&D + `SETUP_GUIDE.md`.** Flutter default-theme projects. |

## Appendix C — EnergieBee Feature-Module Inventory

```
lib/
├── app/
│   ├── di/            — Dependency injection
│   ├── env/           — Environment configuration
│   ├── network/       — REST/Dio network layer
│   ├── router/        — GoRouter routes
│   ├── services/      — App-wide services (e.g. SharedPrefsService)
│   ├── shell/         — App shell / navigation skeleton
│   ├── theme/         — Light/dark/typography/colors
│   └── utils/         — Utility helpers
├── features/
│   ├── auth/          — Sign-in, Sign-up, Forgot Password, OTP
│   ├── home_dashboard/— Thermostat, room cards, scroll handling
│   ├── epc/           — Energy Performance Certificate module
│   ├── holiday_mode/  — Holiday mode feature
│   ├── insights/      — Data analytics
│   ├── mode_toggle/   — App mode switching
│   ├── settings/      — Settings, edit tariff, theme persistence
│   ├── onboarding/    — User onboarding flow
│   ├── welcome_home/  — Welcome screen
│   ├── debug/         — Debug/developer tools
│   └── more/          — More section (fully localized)
├── global_widgets/    — PrimaryButton, SecondaryButton, InputField, AppLogoFooter
└── l10n/              — Multi-language support
```

## Appendix D — QuizTech Release Iteration Log

| **Release** | **Filename** | **Date** | **Highlights** |
|---|---|---|---|
| v1 | quiz-rajon.apk | 31 Oct 2025 | First playable build — login + quiz display |
| v2 | quiztech-rajon.apk | 1 Nov 2025 | Post-review bug fixes |
| v3 | quiztech-rajon-two.apk | 4 Nov 2025 | Feature additions (history, search) |
| v4 | quiztech-rajon-third.apk | 5 Nov 2025 | UX refinements + animations |
| v5 | quiztech-rajon-four.apk | 6 Nov 2025 | Final stable build, complete documentation |

## Appendix E — Research Deliverables Inventory

| **Task** | **Deliverable(s)** | **Date** |
|---|---|---|
| Task 1 | Native vs Cross-Platform (DOCX + PDF) | 19 Sep 2025 |
| Task 2 | Flutter / Native Android / Native iOS / React Native + All-in-One + AI-Enhanced | 24 – 26 Sep 2025 |
| Task 3 | Mobile App Security Best Practices (draft + final DOCX + PDF) | 3 – 7 Oct 2025 |
| Task 4 | Authentication & Authorization in Mobile Apps (DOCX + PDF) | 7 – 8 Oct 2025 |
| Task 5 | Login/Signup Plan + Day-by-Day Breakdown + JWT Deep Dive | 8 – 10 Oct 2025 |
| Task 6 | SharedPreferences vs Flutter Secure Storage (DOCX) | 13 Oct 2025 |
| Task 7 | QuizTech Documentation + 5 APKs + 18 Screenshots | 31 Oct – 21 Nov 2025 |

## Appendix F — QuizTech Application Screenshots (18 Screens, Compact Grid)

All 18 screens of the QuizTech Flutter application (Research Task 7, final v5 build).

| ![](./extracted_media/media/image1.jpg){width="1.5in"} | ![](./extracted_media/media/image2.jpg){width="1.5in"} | ![](./extracted_media/media/image3.jpg){width="1.5in"} | ![](./extracted_media/media/image4.jpg){width="1.5in"} |
|:---:|:---:|:---:|:---:|
| *F.1 App icon & launch* | *F.2 Login screen* | *F.3 Home screen* | *F.4 Quiz display* |

| ![](./extracted_media/media/image5.jpg){width="1.5in"} | ![](./extracted_media/media/image6.jpg){width="1.5in"} | ![](./extracted_media/media/image7.jpg){width="1.5in"} | ![](./extracted_media/media/image8.jpg){width="1.5in"} |
|:---:|:---:|:---:|:---:|
| *F.5 Quiz start* | *F.6 Correct-answer feedback* | *F.7 Wrong-answer feedback* | *F.8 Submit button* |

| ![](./extracted_media/media/image9.jpg){width="1.5in"} | ![](./extracted_media/media/image10.jpg){width="1.5in"} | ![](./extracted_media/media/image11.jpg){width="1.5in"} | ![](./extracted_media/media/image12.jpg){width="1.5in"} |
|:---:|:---:|:---:|:---:|
| *F.9 Submit score* | *F.10 Quiz history* | *F.11 Search* | *F.12 Continue pending quiz* |

| ![](./extracted_media/media/image13.jpg){width="1.5in"} | ![](./extracted_media/media/image14.jpg){width="1.5in"} | ![](./extracted_media/media/image15.jpg){width="1.5in"} | ![](./extracted_media/media/image16.jpg){width="1.5in"} |
|:---:|:---:|:---:|:---:|
| *F.13 Time-over auto-submit* | *F.14 Drawer navigation* | *F.15 Scores screen* | *F.16 Score animation* |

| ![](./extracted_media/media/image17.jpg){width="1.5in"} | ![](./extracted_media/media/image18.jpg){width="1.5in"} | | |
|:---:|:---:|:---:|:---:|
| *F.17 Profile screen* | *F.18 Confirmation / edge case* | | |

## Appendix F-2 — EnergieBee® Smart Home Visual Assets (Flagship Client Project)

The complete visual asset set for **EnergieBee® Smart Home**, the centrepiece Flutter client deliverable of this internship. The same 5-screen narrative (EPC dashboard → feature pillars → Solar → Heating → Live Energy) is shipped across **Android phone, iOS phone, iPad, and Android tablet**.

### F-2.1 — Brand & Identity Assets

| ![EnergieBee logo](./energiebee_media_small/eb_logo.png){width="1.6in"} | ![App Store cover](./energiebee_media_small/eb_app_store_cover.png){width="3.4in"} |
|:---:|:---:|
| *F-2.1 App launcher icon — honeycomb + bee in EnergieBee yellow on charcoal.* | *F-2.2 App Store listing cover — title, "Smart Home", in-app purchases, 3 phone mockups.* |

![Feature graphic](./energiebee_media_small/eb_feature_graphic.png){width="6.0in"}

*F-2.3 — Play Store feature graphic: phone mockup of the "Good Morning" EPC dashboard alongside the Energiebee® logotype on a honeycomb backdrop.*

### F-2.2 — Android Phone Store Screenshots (5 frames)

| ![](./energiebee_media_small/eb_android_1.png){width="1.5in"} | ![](./energiebee_media_small/eb_android_2.png){width="1.5in"} | ![](./energiebee_media_small/eb_android_3.png){width="1.5in"} | ![](./energiebee_media_small/eb_android_4.png){width="1.5in"} | ![](./energiebee_media_small/eb_android_5.png){width="1.5in"} |
|:---:|:---:|:---:|:---:|:---:|
| *F-2.4 EPC dashboard hero (D→B, £400/yr saving)* | *F-2.5 Feature pillars* | *F-2.6 Solar Intelligence (D→A, £493/yr save)* | *F-2.7 Efficient Heating + Smart Saving list* | *F-2.8 Live Energy Overview + solar cycle* |

### F-2.3 — iOS Phone Store Screenshots (5 frames)

| ![](./energiebee_media_small/eb_ios_1.png){width="1.5in"} | ![](./energiebee_media_small/eb_ios_2.png){width="1.5in"} | ![](./energiebee_media_small/eb_ios_3.png){width="1.5in"} | ![](./energiebee_media_small/eb_ios_4.png){width="1.5in"} | ![](./energiebee_media_small/eb_ios_5.png){width="1.5in"} |
|:---:|:---:|:---:|:---:|:---:|
| *F-2.9 iPhone hero (Dynamic Island)* | *F-2.10 Feature pillars* | *F-2.11 Solar Intelligence (1.5 kWp, 3.6 kW inverter)* | *F-2.12 Efficient Heating dual-iPhone* | *F-2.13 Live Energy / power flow* |

### F-2.4 — iPad Store Screenshots (Tablet Layout)

| ![](./energiebee_media_small/eb_ipad_1.png){width="2.4in"} | ![](./energiebee_media_small/eb_ipad_3.png){width="2.4in"} | ![](./energiebee_media_small/eb_ipad_4.png){width="2.4in"} |
|:---:|:---:|:---:|
| *F-2.14 iPad #1 — Smart Home hero with Tariff & Energy-at-a-glance.* | *F-2.15 iPad #3 — Solar Intelligence (full-width).* | *F-2.16 iPad #4 — Efficient Heating + Recommended Optimizations.* |

### F-2.5 — Android Tablet Store Screenshots

| ![](./energiebee_media_small/eb_tab_1.png){width="1.5in"} | ![](./energiebee_media_small/eb_tab_2.png){width="1.5in"} | ![](./energiebee_media_small/eb_tab_3.png){width="1.5in"} | ![](./energiebee_media_small/eb_tab_4.png){width="1.5in"} | ![](./energiebee_media_small/eb_tab_5.png){width="1.5in"} |
|:---:|:---:|:---:|:---:|:---:|
| *F-2.17 Tab #1 — Smart Home hero* | *F-2.18 Tab #2 — Feature pillars* | *F-2.19 Tab #3 — Solar Intelligence* | *F-2.20 Tab #4 — Efficient Heating* | *F-2.21 Tab #5 — Live Energy Overview* |

### F-2.6 — Visual Asset Inventory Totals

| **Category** | **Count** |
|---|---|
| Brand / identity assets | 3 (Logo, App Store Cover, Feature Graphic) |
| Android phone store screenshots | 5 |
| iOS phone store screenshots | 5 |
| iPad store screenshots (selected) | 3 of 5 shown above |
| Android tablet store screenshots | 5 |
| **Total EnergieBee visual assets** | **23 images (21 shown)** |

## Appendix G — Daily Work Log (Excerpt)

The official `Internship Work Log.docx` was maintained on company premises and submitted to my company supervisor. The first eight days of entries are reproduced below as a representative sample of the granular task-level reporting that continued throughout the internship.

> **Technext — Software Engineering (Mobile App Development) · Internship Work Log**
> Name: Rajon Talukdar · ID: 213-134-004 · Supervisor: Farhan Mahbub · Duration: From 17 Sep 2025 onwards

**Day 1 (17 Sep 2025) — Organization Environment Set-up:** Technical setup (ID, fingerprint); Microsoft Teams access; supervisor Farhan Mahbub assigned (connected to team hierarchy).

**Day 2 (18 Sep 2025) — Native vs Cross-Platform Mobile App Development (Task 1 research):** Native iOS (Swift/Objective-C) and Native Android (Kotlin/Java) — pros/cons; Cross-Platform (React Native, Flutter) — pros/cons; my recommendation: React Native (based on findings).

**Day 3 (19 Sep 2025) — Submit Task 1:** Enhanced the outcome and submitted the final Task 1 deliverable.

**Day 4 (22 Sep 2025) — Native Android (Kotlin / Java) — Task 2 research:** Development environment, ecosystem & community, performance & scalability, platform feature access, maintenance & updates, sample companies/apps.

**Day 5 (23 Sep 2025) — Native iOS (Swift) — Task 2 research:** Same six-point framework applied.

**Day 6 (24 Sep 2025) — React Native — Task 2 research:** Same six-point framework applied.

**Day 7 (25 Sep 2025) — Flutter — Task 2 research:** Same six-point framework applied.

**Day 8 (26 Sep 2025) — Submit Task 2:** Cross-checked all parts with reference material, merged the four platform-specific reports into one consolidated document, submitted final Task 2 deliverable.

*The work log continued in the same per-day, per-task format through March 2026 covering October security/auth/JWT/storage research (Tasks 3 – 6), November QuizTech build iterations (Task 7 — 5 APK releases), December Coursera Flutter modules, January Dart practice + CRIS kickoff, February CRIS / EnergieBee parallel work, and March EnergieBee module expansion + backend R&D + iOS deployment setup. Full log available on request from Technext.*

## Appendix H — Code Samples (Representative)

### H.1 — EnergieBee: Riverpod Provider Pattern

```dart
// Service definition + provider exposure
final sharedPrefsServiceProvider = Provider<SharedPrefsService>((ref) {
  return SharedPrefsService();
});

// Theme state — persisted via SharedPrefsService
final themeModeProvider =
    StateNotifierProvider<ThemeModeNotifier, ThemeMode>((ref) {
  final prefs = ref.watch(sharedPrefsServiceProvider);
  return ThemeModeNotifier(prefs);
});

class ThemeModeNotifier extends StateNotifier<ThemeMode> {
  final SharedPrefsService _prefs;
  ThemeModeNotifier(this._prefs) : super(_prefs.loadThemeMode());

  Future<void> toggle() async {
    state = state == ThemeMode.dark ? ThemeMode.light : ThemeMode.dark;
    await _prefs.saveThemeMode(state);
  }
}

// Widget consumption via ConsumerWidget
class SettingsScreen extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final themeMode = ref.watch(themeModeProvider);
    return Switch(
      value: themeMode == ThemeMode.dark,
      onChanged: (_) => ref.read(themeModeProvider.notifier).toggle(),
    );
  }
}
```

### H.2 — EnergieBee: GoRouter Configuration

```dart
final appRouterProvider = Provider<GoRouter>((ref) {
  return GoRouter(
    initialLocation: '/welcome',
    routes: [
      GoRoute(path: '/welcome', builder: (_, __) => const WelcomeScreen()),
      GoRoute(path: '/signin',  builder: (_, __) => const SignInScreen()),
      GoRoute(path: '/signup',  builder: (_, __) => const SignUpScreen()),
      GoRoute(path: '/otp',     builder: (_, __) => const OtpScreen()),
      ShellRoute(
        builder: (_, __, child) => AppShell(child: child),
        routes: [
          GoRoute(path: '/home',     builder: (_, __) => const HomeDashboard()),
          GoRoute(path: '/insights', builder: (_, __) => const InsightsScreen()),
          GoRoute(path: '/more',     builder: (_, __) => const MoreScreen()),
        ],
      ),
    ],
  );
});
```

### H.3 — CI/CD: GitHub Actions Workflow (EnergieBee)

```yaml
name: Flutter CI
on:
  push:        { branches: [main, develop] }
  pull_request:{ branches: [main] }
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: subosito/flutter-action@v2
        with: { flutter-version: '3.x', channel: 'stable' }
      - run: flutter pub get
      - run: flutter analyze
      - run: flutter test
      - run: flutter build apk --release
      - uses: actions/upload-artifact@v4
        with:
          name: energiebee-apk
          path: build/app/outputs/flutter-apk/app-release.apk
```

## Appendix I — Certificates and Verification Documents

Appended to the printed copy of this report: (1) **Internship Completion Certificate** — issued by Technext Limited; (2) **Coursera Flutter Development Course Completion Certificate** — 5-module course completed 28 Dec 2025 – 16 Feb 2026; (3) **Coursera per-module records** (Modules 1 – 5); (4) **Self-authored cheat sheets** — *cheet code advance flutter.pdf*, *cheet code working with flutter.pdf*, *code sheet exploring dart lang.pdf*.

## Appendix J — Source Repository Reference

| **Project** | **Repository (illustrative)** |
|---|---|
| QuizTech | github.com/rtrajon-dev/QuizTech-Technext-Intern |
| EnergieBee Mobile App | ClientFlutterProjects/energiebeemobile/ (Technext internal) |
| EnergieBee Backend | backend/energybee-backend/ (Technext internal) |
| CRIS / PTIQCS | React Native Projects/cris-mobile-app/ (Technext internal) |
| Flutter Mobile App Template | Flutter Projects/flutter-mobile-app-template/ (Technext internal) |
| BoilerplateFlutter | BoilerplateFlutter/boilerplate_flutter/ |
| OueDyan Boilerplate | OueDyan Boilerplate/flutter-mobile-app-template/ |
| Dart Practice | Dart practice/ (5 sub-projects) |
| React Native Roadmap | React Native Roadmap/ (TodoApp, DailyNotes) |

*Report prepared by **Rajon Talukdar** (ID 213-134-004) · Department of Software Engineering, Metropolitan University · Submitted April 2026 · Internship period: September 2025 – March 2026 (6 months) at Technext Limited*
