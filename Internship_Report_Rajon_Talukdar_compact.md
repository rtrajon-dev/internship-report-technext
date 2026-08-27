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

**Flagship Client Project — EnergieBee® Smart Home (Flutter):**

![EnergieBee app logo](./energiebee_media_small/eb_logo.png){width="2.2in"}

*The EnergieBee® Smart Home mobile application — the flagship Flutter client project I contributed to during this internship.*

# 2. Letter of Completion / Certificate

*The internship completion certificate issued by Technext Limited is attached at the end of this report in the Appendices section.*

# 3. Acknowledgment

I would like to express my sincere gratitude to **Technext Limited** for granting me the opportunity to serve as a Mobile Application Developer Intern for six months. The experience has shaped my growth as a software engineer in ways that classroom learning alone could not.

I am deeply thankful to my **company supervisor and mentor at Technext**, whose continuous technical guidance, code reviews, and feedback helped me transition from research-oriented tasks to delivering production-grade client applications. The trust placed in me to work on real client projects such as **EnergieBee** and **CRIS (PTIQCS)** has been the single greatest contributor to my professional growth.

I am equally grateful to my **university supervisor and the faculty of the Department of Software Engineering, Metropolitan University**, for their academic guidance, evaluation of progress, and bridging classroom theory with industrial practice.

A special thanks to my **teammates and colleagues at Technext** --- particularly **Aminul vai**, with whom I collaborated on the CRIS mobile app --- and the senior developers who reviewed my pull requests, shared architectural insights, and welcomed me into a real engineering team culture.

Finally, I acknowledge my **family and friends** for their patience and encouragement throughout the internship period, especially during months when I balanced internship deliverables with my undergraduate thesis work.

# 4. Executive Summary / Abstract

This report documents my **six-month internship (September 2025 -- March 2026) at Technext Limited**, where I served as a **Mobile Application Developer Intern**. The internship is a mandatory component of the BSc in Software Engineering program at Metropolitan University, designed to bridge academic learning with industry practice.

During the internship I progressed through three structured phases --- **research, learning, and production delivery**. I completed **7 formal research tasks** on mobile development approaches, security, authentication, and storage; built **8+ practice applications** including the full **QuizTech** Flutter app (5 APK iterations, 18 screens); and contributed to **2 live client projects** --- **EnergieBee** (Flutter energy-management app, 12+ modules) and **CRIS / PTIQCS** (React Native inspection-management app).

**Key technologies used:** Flutter, Dart, Riverpod, GoRouter, FVM, React Native, Expo, TypeScript, Node.js, Prisma ORM, Better-Auth, SQLite, Git/GitHub, GitHub Actions CI/CD, and EAS Build.

**Major learning outcomes:** clean architecture with feature-based folder structures, scalable state management with Riverpod, cross-platform mobile deployment (Android + iOS), production-grade CI/CD pipelines, code-quality tooling (Husky, commitlint, FVM), iterative client-driven release workflows, and team collaboration through Git/PR workflows.

**Tangible deliverables:** 7 research reports, 6+ APK builds, 2 client mobile apps in active development, 4 boilerplate/template contributions, 20+ technical documents, and 1 completed Coursera Flutter certification (5 modules).

**Flagship deliverable visualization — the EnergieBee® Smart Home application store presence:**

![EnergieBee App Store cover banner](./energiebee_media_small/eb_app_store_cover.png){width="6.5in"}

*Figure 4.1 — EnergieBee® Smart Home as it appears on the app store: title, "Smart Home" category, free with in-app purchases, and three live phone mockups of the Energy Performance Certificate (EPC) dashboard.*

# 5. Table of Contents

  -----------------------------------------------------------------------
  **Section**             **Title**               **Page**
  ----------------------- ----------------------- -----------------------
  1                       Cover Page              1

  2                       Letter of Completion /  2
                          Certificate             

  3                       Acknowledgment          3

  4                       Executive Summary /     4
                          Abstract                

  5                       Table of Contents       5

  6                       Introduction            6

  7                       Company Profile         8

  8                       Internship Work         10
                          Description             

  9                       Learning Outcomes       25

  10                      Challenges Faced and    28
                          Solutions               

  11                      Comparison with         31
                          Academic Knowledge      

  12                      Conclusion              33

  13                      Recommendations         34

  14                      References              36

  15                      Appendices              37
  -----------------------------------------------------------------------

*Note: Page numbers will be auto-generated in the final Word document.*

# 6. Introduction

## 6.1 Background of Internship

The **Bachelor of Science in Software Engineering** program at Metropolitan University requires every student to complete a supervised industrial internship before graduation. The purpose of this requirement is to ensure that graduates do not enter the workforce with only theoretical knowledge, but with hands-on exposure to **real engineering teams, real codebases, real clients, and real deadlines**.

A university curriculum, no matter how rigorous, can only simulate industry. Production systems behave differently from academic projects in several measurable ways:

- Codebases are **orders of magnitude larger** than course assignments
- Requirements **change mid-development** based on client feedback
- Code quality is **enforced by tooling** (linters, pre-commit hooks, CI checks) rather than personal discipline
- A single feature is delivered through **multiple iterations**, not as a one-shot submission
- Software is judged not only by *correctness* but also by *maintainability, readability, and team-fit*

The internship is designed to expose students to these realities. My internship at Technext Limited fulfilled this purpose by placing me inside the mobile-app development team during a phase when the company was actively shipping client work.

## 6.2 Objectives of Internship

The objectives I set at the beginning of the internship --- aligned with the academic requirements of the program --- were:

1.  **Gain practical industry experience** in mobile application development using modern cross-platform frameworks (Flutter and React Native).
2.  **Apply software engineering concepts** learned in university (OOP, design patterns, software architecture, requirements engineering, version control) inside a production codebase.
3.  **Learn industry workflows and tools** --- Git/GitHub PR-based workflows, CI/CD pipelines, code reviews, ticket-based task management.
4.  **Improve teamwork and communication** by collaborating with senior developers, fellow interns, and clients.
5.  **Build a portfolio of shipped work** --- research reports, practice apps, and contributions to live client products that I can present to future employers.
6.  **Bridge the gap between classroom theory and industrial practice** by identifying the skills that academia covered well and the skills that needed to be learned on the job.

# 7. Company Profile

## 7.1 Organization Overview

**Technext Limited** is a software development company that delivers digital products and services to clients across multiple industries. The company specializes in **web applications, mobile applications, SaaS platforms, and custom software solutions**. Technext operates with a project-based engagement model, taking on client mandates from initial requirements gathering through to deployment and post-release maintenance.

The organization places a strong emphasis on **engineering quality, modern tech stacks, and developer growth** --- evidenced by the structured intern onboarding program (research → learning → practice → client work) that I went through.

## 7.2 Organizational Structure

The company is divided into several functional teams, including but not limited to:

- **Mobile App Development Team** --- responsible for Flutter and React Native client deliverables (the team I was placed in)
- **Web Development Team** --- backend and frontend web engineering
- **UI/UX Design Team** --- design system, mockups, and design-to-dev handover
- **Project Management** --- client communication, sprint planning, deliverable tracking (managed through the **OneSuite** internal platform)
- **Quality Assurance** --- testing and release validation

I was placed in the **Mobile App Development Team**, reporting to the team lead. My day-to-day work was tracked through **OneSuite**, where each task (research, feature, bug-fix) was assigned, updated, and closed.

## 7.3 Products / Services

As a software firm, Technext's services include:

- **Mobile application development** (Flutter, React Native --- both Android and iOS deployment)
- **Web application development** (React, Node.js, modern web stacks)
- **SaaS platform development**
- **Backend & API engineering**
- **DevOps & CI/CD setup** (GitHub Actions, EAS Build, app store deployment)
- **Design-to-development services**
- **Long-term client engagements** with ongoing maintenance

During my internship, the company was actively delivering **EnergieBee** (Flutter energy-management app for an international client) and **CRIS / PTIQCS** (React Native inspection-management app) --- both of which I contributed to.

# 8. Internship Work Description (Main Section)

## 8.1 Roles and Responsibilities

My designation was **Mobile Application Developer Intern**. My responsibilities evolved across the six months in line with my growing competence --- moving from research and self-learning into independent feature delivery on live client projects.

**Core daily responsibilities:**

- Reading and understanding existing client codebases and architecture
- Implementing assigned features end-to-end (UI + state + API integration)
- Writing reusable widgets and shared components
- Integrating REST APIs with proper error handling and loading states
- Performing bug fixes against reported issues
- Submitting code via **Git pull requests** for senior review
- Updating task status on the **OneSuite** task-management platform
- Documenting features, bug fixes, and architectural decisions
- Producing **APK builds** for QA and stakeholder review
- Conducting **research tasks** assigned by the team lead and producing formal written reports
- Building **practice apps** to internalize new concepts before applying them on client work
- Collaborating with team members on shared modules (e.g., with Aminul on the CRIS app)

## 8.2 Tools and Technologies Used

A comprehensive list of every tool, framework, language, and platform I used during the internship:

### Programming Languages

  -----------------------------------------------------------------------
  **Language**                        **Where I Applied It**
  ----------------------------------- -----------------------------------
  **Dart**                            Flutter mobile apps --- EnergieBee,
                                      QuizTech, all Flutter practice
                                      projects

  **TypeScript**                      CRIS (React Native), Code Scanner,
                                      EnergieBee backend

  **JavaScript**                      React Native projects, Node.js
                                      backend work

  **Python**                          Build automation scripts (docx
                                      generation)

  **SQL**                             Database schema work for CRIS and
                                      EnergieBee backend
  -----------------------------------------------------------------------

### Frameworks & Libraries

  ------------------------------------------------------------------------
  **Framework / Library**  **Purpose**             **Project**
  ------------------------ ----------------------- -----------------------
  **Flutter (3.x)**        Cross-platform mobile   EnergieBee, QuizTech,
                           UI framework            Boilerplates

  **Riverpod**             State management        EnergieBee (12+
                           (provider-based,        modules), Practice DI
                           compile-safe)           

  **GoRouter**             Declarative navigation  EnergieBee
                           for Flutter             

  **Dio**                  HTTP client for REST    EnergieBee
                           API calls               

  **Freezed**              Immutable data classes  EnergieBee
                           and union types         

  **flutter_screenutil**   Responsive sizing       EnergieBee
                           across screen densities 

  **flutter_map**          Map / location picker   EnergieBee

  **HugeIcons**            Modern icon library     EnergieBee

  **React Native (Expo)**  Cross-platform mobile   CRIS, Code Scanner,
                           UI framework            DailyNotes

  **Node.js / TypeScript** Backend server runtime  EnergieBee backend

  **Prisma ORM**           Type-safe database      EnergieBee backend
                           client                  

  **Better-Auth**          Authentication library  EnergieBee Auth
                                                   microservice
  ------------------------------------------------------------------------

### Tooling, DevOps & Infrastructure

  -----------------------------------------------------------------------
  **Tool**                            **Purpose**
  ----------------------------------- -----------------------------------
  **Git / GitHub**                    Version control, PR-based workflow

  **GitHub Actions**                  CI/CD pipeline (EnergieBee
                                      automated builds)

  **EAS Build (Expo)**                Cloud-based Android/iOS builds for
                                      CRIS

  **FVM (Flutter Version              Locked Flutter SDK version per
  Management)**                       project

  **Husky**                           Git pre-commit hooks (lint, format,
                                      test)

  **Commitlint**                      Conventional commit-message
                                      enforcement

  **VS Code**                         Primary IDE

  **Android Studio**                  Emulator, Gradle, native Android
                                      debugging

  **Xcode build chain**               iOS deployment configuration

  **SQLite**                          Embedded database for EnergieBee
                                      backend

  **MySQL**                           Database for CRIS backend
  -----------------------------------------------------------------------

### Project & Communication Tools

  -----------------------------------------------------------------------
  **Tool**                            **Purpose**
  ----------------------------------- -----------------------------------
  **OneSuite**                        Internal task / project management
                                      platform

  **GitHub Issues & PRs**             Code review, ticket discussion

  **Microsoft Word / Markdown**       Documentation deliverables
  -----------------------------------------------------------------------

### Knowledge Domains (Researched & Applied)

- Mobile App Security (threat modeling, secure storage, code obfuscation)
- Authentication & Authorization (OAuth 2.0, JWT, refresh tokens, MFA, biometric auth)
- Cross-Platform vs Native trade-off analysis
- SharedPreferences vs Flutter Secure Storage comparison
- Dependency Injection patterns in Flutter
- Clean Architecture (feature-based folder structure)
- Material 3 and Glassmorphism UI design
- Internationalization / Localization (l10n)
- iOS deployment checklist and code-signing

## 8.3 Projects Completed

This section presents the major projects in chronological order of involvement. For each project I describe the **objective, my role, technologies, what I built, and the outcome**.

### Project 1: Research Task 1 --- Native vs Cross-Platform Mobile App Development

- **Date:** 19 September 2025
- **Objective:** Produce a comparative research document analyzing native vs cross-platform mobile development approaches.
- **My Role:** Sole researcher and author.
- **Technologies:** Microsoft Word, Markdown.
- **What I Did:** Researched performance benchmarks, cost-to-deliver, development speed, maintainability, hot-reload availability, and platform-specific feature access. Compiled findings into a formal report.
- **Outcome:** Submitted DOCX + PDF report (Task 1 Native vs Cross-Platform Mobile App Development.docx/.pdf). This was my first formal deliverable to Technext.

### Project 2: Research Task 2 --- In-Depth Research on Mobile App Development Approaches

- **Date:** 24 -- 26 September 2025
- **Objective:** Produce in-depth standalone reports on each of the **4 major mobile platforms**, then merge them into one comprehensive document.
- **My Role:** Sole researcher and author.
- **Technologies:** Word, Markdown, AI-assisted research enhancement.
- **What I Did:** Authored 4 individual reports --- **Flutter, Native Android, Native iOS (Swift), and React Native** --- covering language fundamentals, tooling, UI paradigm, ecosystem maturity, and deployment story. Then merged them into a single "all-in-one" reference document, and produced an AI-enhanced version for richer technical depth.
- **Outcome:** 7 deliverables --- Flutter.docx, Native Android.docx, Native iOS (Swift).docx, Native React.docx, the combined all-in-one DOCX + PDF, plus an AI-enhanced variant. Total **20+ pages of analytical content**.

### Project 3: Research Task 3 --- Mobile App Security Best Practices

- **Date:** 3 -- 7 October 2025
- **Objective:** Document the current best practices in mobile app security for the team's internal reference.
- **My Role:** Sole researcher and author.
- **What I Did:** Researched OWASP Mobile Top 10, threat modeling, secure data storage, network security (HTTPS, certificate pinning), code obfuscation (ProGuard/R8), input validation, and runtime protection. Produced draft, revised after review, then finalized.
- **Outcome:** 3 deliverables (draft, final DOCX, PDF). This document became a reference for subsequent security-related discussions on client projects.

### Project 4: Research Task 4 --- Authentication & Authorization in Mobile Apps

- **Date:** 7 -- 8 October 2025
- **Objective:** Document the full user authentication and authorization process in mobile applications.
- **What I Did:** Covered OAuth 2.0 grant types, OpenID Connect, JWT structure and lifecycle, session vs token-based auth, refresh tokens, multi-factor authentication, and biometric authentication.
- **Outcome:** DOCX + PDF formal report (Rajon Talukdar Process to authenticate and authorize an user in mobile apps).

### Project 5: Research Task 5 --- Basic Login/Signup App Plan + JWT Deep Dive

- **Date:** 8 -- 10 October 2025
- **Objective:** Plan a login/signup application as a hands-on bridge from research to coding, plus a focused JWT deep-dive.
- **What I Did:** Wrote a **day-by-day implementation breakdown** for building a login/signup app. Produced a separate JWT deep-dive document covering: header / payload / signature structure, HS256 vs RS256 signing, verification flow, refresh-token rotation patterns.
- **Outcome:** 3 deliverables --- Basic Login signup app (Day by Day breakdown).docx, Basic Login signup app.docx, JWT.docx. The plan was then implemented as my first Flutter coding exercise.

### Project 6: Research Task 6 --- SharedPreferences vs Flutter Secure Storage

- **Date:** 13 October 2025
- **Objective:** Comparative analysis of two local-persistence approaches in Flutter.
- **What I Did:** Compared shared_preferences (key-value, plaintext, fast) with flutter_secure_storage (Keystore on Android, Keychain on iOS, encrypted). Covered: data sensitivity decision matrix, performance, platform-specific implementation, common pitfalls.
- **Outcome:** Single comparative DOCX. This research was later applied directly during EnergieBee development to choose the right storage approach for theme persistence vs auth tokens.

### Project 7: Research Task 7 --- QuizTech Flutter App (Full Build)

- **Date:** 31 October -- 21 November 2025 (~3 weeks)
- **Objective:** Build a complete production-ready Flutter app from scratch as the final integrated research-and-build task --- the largest single deliverable of the research phase.
- **My Role:** Sole developer (UI, logic, state management, persistence, build, documentation).
- **Technologies:** Flutter, Dart, local state management, asset pipeline, Android Gradle build.

**Features Built (18 screens total):**

  -----------------------------------------------------------------------
  **#**                   **Feature / Screen**    **Functionality**
  ----------------------- ----------------------- -----------------------
  1                       App Icon & Splash       Custom launcher icon
                                                  and splash
                                                  configuration

  2                       Login Screen            User authentication
                                                  entry point

  3                       Home Screen             Quiz category list,
                                                  navigation hub

  4                       Quiz Display Screen     Question rendering with
                                                  options

  5                       Quiz Start              Quiz session
                                                  initialization

  6                       Timer-based Gameplay    Per-question countdown
                                                  with auto-advance

  7                       Right / Wrong Answer    Visual indicators on
                          Feedback                selection

  8                       Submit Button & Submit  Score submission flow
                          Score                   

  9                       Quiz History            List of past attempts

  10                      Search Functionality    Search across quizzes

  11                      Continue Pending Quiz   Resume in-progress quiz

  12                      Time-Over Auto-Submit   Auto-submit when timer
                                                  expires

  13                      Drawer Navigation       Side-drawer for global
                                                  navigation

  14                      Scores Screen           Score listing

  15                      Score Animation         Animated score reveal

  16                      Profile Screen          User profile management

  17 -- 18                Supporting screens      Edge-case flows and
                                                  confirmation screens
  -----------------------------------------------------------------------

**Release Iterations --- 5 APK builds in 7 days:**

  --------------------------------------------------------------------------------
  **Version**       **File**                   **Date**          **Notes**
  ----------------- -------------------------- ----------------- -----------------
  v1                quiz-rajon.apk             31 Oct 2025       First playable
                                                                 build

  v2                quiztech-rajon.apk         1 Nov 2025        Bug fixes after
                                                                 v1 review

  v3                quiztech-rajon-two.apk     4 Nov 2025        Feature additions

  v4                quiztech-rajon-third.apk   5 Nov 2025        UX refinements

  v5 (final)        quiztech-rajon-four.apk    6 Nov 2025        Final stable
                                                                 build
  --------------------------------------------------------------------------------

- **Documentation:** Wrote Quiz Tech Flutter App Developer Documentation.docx/.pdf covering architecture, screens, state, build instructions, and known limitations.
- **Outcome:** First complete Flutter app shipped end-to-end. Demonstrated end-to-end ownership: planning → implementation → iteration → documentation → release.

### Project 8: Boilerplate & Template Work

- **Period:** November 2025 -- March 2026 (4 projects)
- **Objective:** Contribute to and study the **company Flutter boilerplate** that all client projects start from.
- **What I Built / Configured:**

  -----------------------------------------------------------------------
  **Project**             **Date**                **Contribution**
  ----------------------- ----------------------- -----------------------
  Flutter Mobile App      Nov -- Dec 2025         Configured Husky
  Template                                        pre-commit hooks,
                                                  commitlint, launcher
                                                  icons, native splash,
                                                  FVM setup,
                                                  analysis_options.yaml

  BoilerPlate Flow        Dec 2025                Authored *Full Data
  Documentation                                   Flow*, *Logic Writing
                                                  Flow*, and *Logic
                                                  Writing Flow Example*
                                                  --- team-reference docs
                                                  for how data flows
                                                  through the
                                                  boilerplate's layers

  BoilerplateFlutter      Jan 2026                Personal customization
  (Practice Clone)                                fork with FVM, Git, and
                                                  VS Code workspace setup

  OueDyan Boilerplate     Dec 2025                Husky hooks, i18n
                                                  support, build tools
                                                  configured for an
                                                  alternate variant

  Flutter Default Theme   Mar 2026                Reusable theming
  Projects                                        architecture
                                                  (def_theme_flutter,
                                                  flutter_def_theme,
                                                  themingtest) ---
                                                  separated theme
                                                  concerns into a
                                                  testable core
  -----------------------------------------------------------------------

- **Outcome:** The boilerplate became my primary base for all subsequent Flutter work. The BoilerPlate Flow docs were referenced by other interns onboarding into the codebase.

### Project 9: Coursera Flutter Development Certification

- **Date:** 28 December 2025 -- 16 February 2026 (~7 weeks)
- **Objective:** Formal external certification to strengthen Flutter / Dart fundamentals.
- **Modules Completed (5):**

7.  Introduction to Flutter and Dart
8.  Exploring Dart language internals
9.  Working with Flutter (widget system, UI)
10. Advanced Flutter (state, navigation, patterns)
11. Final Project (capstone)

- **Deliverables:** Course completion + **3 self-authored cheat sheets** (cheet code advance flutter.pdf, cheet code working with flutter.pdf, code sheet exploring dart lang.pdf) and course notes (courcera course flutter.docx).
- **Outcome:** Strengthened understanding of Dart language features (mixins, isolates, futures/streams, null safety), advanced widget composition, and Flutter rendering pipeline --- directly applied on EnergieBee.

### Project 10: React Native + Expo Learning Track

- **Date:** 11 -- 17 November 2025 (15-day structured plan)
- **Objective:** Acquire React Native + Expo proficiency for upcoming client work.
- **What I Did:**

- Authored a **15-day learning schedule** (15 day schedule.docx)
- Completed Day-1 React Fundamentals, Day-2 Modern JavaScript (ES6+), Day-3 TypeScript fundamentals --- each with its own DOCX deliverable
- Built practice apps:

- **TodoApp** (React, 12 Nov 2025) --- task CRUD
- **DailyNotes** (Expo / React Native, 13 -- 17 Nov 2025) --- notes app with persistence

- **Outcome:** Sufficient RN proficiency to be productive on the CRIS client project two months later.

### Project 11: Dart Practice Projects

- **Date:** 24 December 2025 -- 16 January 2026
- **Projects (5):**

  -----------------------------------------------------------------------
  **Project**             **Date**                **Purpose**
  ----------------------- ----------------------- -----------------------
  dart_debug              24 Dec 2025             Debugging practice ---
                                                  complex breakpoint
                                                  scenarios

  first_project           29 Dec 2025             Dart language
                                                  fundamentals

  socond_task             30 Dec 2025             Second practice
                                                  exercise

  dependency_injection    1 Jan 2026              Hand-coded DI pattern
                                                  for Flutter

  snake                   13 Jan 2026             Snake game --- game
                                                  loop, collision
                                                  detection, OOP
  -----------------------------------------------------------------------

- **Outcome:** Built fluency in Dart-specific patterns (sealed classes, extension methods, isolates) that directly transferred to EnergieBee work.

### Project 12: Code Scanner App (React Native / Expo)

- **Date:** 28 January 2026
- **Objective:** Practice React Native camera and native module integration before CRIS work began in earnest.
- **What I Built:** Barcode / QR code scanner using Expo's camera API in TypeScript.
- **Outcome:** Working scanner app + experience with native permission handling on Android/iOS.

### Project 13: CRIS (PTIQCS) --- Inspection Management Mobile App (Client Project)

- **Duration:** 28 January 2026 -- 28 February 2026 (~1 month active development)
- **Client:** PTIQCS
- **My Role:** Mobile App Developer (collaborator with team member Aminul vai)
- **Tech Stack:** React Native (Expo), TypeScript, feature-based architecture, EAS Build, SQL backend
- **Objective:** Build a mobile inspection-management application enabling inspectors to manage assigned inspections, capture data, and review reports.

**Modules I Contributed To:**

  -----------------------------------------------------------------------
  **Module**                          **What I Built**
  ----------------------------------- -----------------------------------
  Authentication                      Sign-in and Sign-up screens with
                                      secure auth flow integration

  Dashboard                           Data visualization with custom
                                      hooks and dedicated service layer

  Inspection Management               List view, detail view, components,
                                      hooks, services, utilities --- full
                                      module wiring

  Profile Management                  User profile screen and edit flow

  Tab Navigation                      Bottom-tab navigation layout for
                                      the authenticated app shell

  Android Build                       Configured EAS Build pipeline for
                                      Android APK output
  -----------------------------------------------------------------------

- **Collaboration:** Worked alongside Aminul vai across two repository iterations (Cris-Aminul-vai/, cris-mobile-app/). Performed feature integration, bug fixes, and consolidated work into the main mobile app repo. Also explored a Flutter migration variant (Cris-Mobile-App/).
- **Bug-Fix Documentation:** Authored cris-fix.docx (27 Feb 2026) documenting reported issues, root-cause analysis, and resolutions.
- **Outcome:** Functional inspection-management mobile app delivered for client review with EAS-built Android APK; module-level ownership of auth, dashboard, inspection, and profile flows.

### Project 14: EnergieBee --- Energy Management Mobile App (Major Client Project)

- **Duration:** 18 February 2026 -- March 2026 (and continuing post-internship)
- **Client:** EnergieBee® (international energy-management platform)
- **My Role:** Mobile App Developer --- major contributor to the core architecture and 12+ feature modules
- **Tech Stack:** Flutter, Dart, **Riverpod**, **GoRouter**, **FVM**, **flutter_screenutil**, **HugeIcons**, **flutter_map**, **Better-Auth** (backend), **Prisma ORM**, **SQLite**, **GitHub Actions CI/CD**, l10n (multi-language)
- **Objective:** Build a full-featured cross-platform mobile app (Android + iOS) for an energy-management platform --- covering authentication, home dashboard, device/room management, energy performance certificate (EPC), insights, settings, and onboarding.

**Visual Identity — Brand and Feature Graphic:**

![EnergieBee feature graphic with phone mockup](./energiebee_media_small/eb_feature_graphic.png){width="6.5in"}

*Figure 14.1 — EnergieBee® feature graphic. A phone mockup of the live "Good Morning" Energy Performance Certificate (EPC) screen sits beside the Energiebee® brand mark on a soft honeycomb backdrop. This is the cross-platform image we ship to the Play Store and the App Store.*

**App Foundation I Set Up (the core scaffolding from which all features were built):**

  -----------------------------------------------------------------------
  **Layer**                           **What I Built**
  ----------------------------------- -----------------------------------
  Project Setup                       Initial Flutter project with
                                      FVM-locked SDK version

  Navigation                          **GoRouter** declarative routing
                                      with named routes

  State Management                    **Riverpod** provider
                                      architecture + DI migration

  Theming                             Light/dark themes, typography
                                      scale, color palette

  Responsive Sizing                   flutter_screenutil for
                                      density-independent sizing

  CI/CD                               **GitHub Actions** pipeline for
                                      automated builds

  Splash & App Icon                   Native splash and launcher icon
  -----------------------------------------------------------------------

**Authentication & Onboarding (full flow):**

- Welcome screen
- Sign-in screen
- Sign-up screen with form validation, obscure password fields, input-field error states
- Forgot Password flow
- OTP Verification screen
- Create Account form
- Modal navigation + Material 3 bottom-sheet animations
- Social auth icons
- Auth + onboarding UI polishing (light theme, colors, typography)

**Home Dashboard:**

The Home Dashboard is the EnergieBee app's primary surface — the screen the user lands on after sign-in. It coordinates parent/child scroll behaviour, surfaces the live EPC summary, and acts as the entry point to all device, room, solar, heating, and insulation flows.

![EnergieBee Home Dashboard — Energy tab with EPC (Android)](./energiebee_media_small/eb_android_1.png){width="3.2in"}

*Figure 14.2 — Home Dashboard "Energy" tab on Android: greeting header, Energy / Solar / Heating / Insulation / Smart Saving tab strip, Energy Performance Certificate card (Current "D" → Potential "B"), per-year cost (£1,890/yr current, £1,490/yr potential, £400/yr savings), full A-to-G EPC band visualization, "Last EPC: Feb 2025" metadata, and the Tariff & provider section below.*

- Main dashboard screen with **scroll handling (parent/child scroll coordination)**
- **Thermostat dial widget** + thermostat card UI
- Room detail screen
- Boost heating screen
- **Geofencing screen**
- Room-temperature screen
- Category tabs
- Room-card gradient colors
- Holiday mode (initial implementation)

**Device & Room Management:**

- Room & Device Detail page **API integration** (REST endpoints with Dio)
- Room / device screen icons
- Select-Room bottom sheet (UI + fixes)

**Solar, Heating & Insights Feature Modules:**

The EnergieBee app is organized around four user-facing energy domains, each surfaced through its own dashboard tab and backed by its own feature module under `lib/features/`.

![EnergieBee Solar tab — EPC Solar potential + Installed solar (iOS)](./energiebee_media_small/eb_ios_3.png){width="3.2in"}

*Figure 14.3 — Solar Intelligence (iOS). The Solar tab shows EPC solar potential (Current "D" → Potential "A", £540/yr → £1,033/yr, £493/yr Save), full A-to-G ranking, "Last EPC: Feb 2025", and an Installed solar block listing the "Sunsync 5kW Hybrid (no battery)" inverter with 15 panels at 300W installed in 2017 — system 1.5 kWp, no battery, 3.6 kW inverter.*

![EnergieBee Heating tab — Heating system + Recommended optimizations (iPad)](./energiebee_media_small/eb_ipad_4.png){width="6.0in"}

*Figure 14.4 — Efficient Heating on iPad. EPC heating potential (Current "D" → Potential "B"), £900/yr → £700/yr with £150 – £250/yr savings, then the user's installed heating system ("Mitsubishi Electric — Air-source heat pump · Ecodan 8 kW · Installed 2021 · 5 yrs old") with performance (8 kW Power, 3.2 COP) and Recommended Optimizations (e.g., "Move to a heat-pump tariff — £100–£180/yr annual saving, Immediate payback, Best ROI"; "Improve loft & wall insulation — Long-term").*

![EnergieBee Live Energy Overview — solar cycle + live power flow (Android)](./energiebee_media_small/eb_android_5.png){width="3.2in"}

*Figure 14.5 — Live Energy Overview (Android). "Welcome back — all set up" verification banner, "Today's solar cycle" (Tuesday 14 May, partly cloudy) with Sunrise 06:42, Peak 13:00 · 3.0 kW, Sunset 20:18, an hour-by-hour solar production bar chart, a "Live · NOW 13:24" stamp, and an "Energy flow now" section.*

**Settings & "More" Section:**

- Sign-out feature
- **Edit Tariff** screen --- provider selection, search, field updates
- Account input fields with validation
- **Complete localization** for the "More" section (multiple languages via lib/l10n/)
- **Theme state persistence** via SharedPreferences

**Shared / Global Widgets I Built (reusable across the app):**

- PrimaryButton
- SecondaryButton
- AppLogoFooter
- InputField
- **HugeIcons migration** --- replaced legacy icons across every screen
- **AppBar & NavBar hide-on-scroll** behavior
- **Location picker with flutter_map**
- **Frosted-glass UI effects** (Glassmorphism)
- Localization for location picker
- EPC (Energy Performance Certificate) screen updates

**Refactoring Contributions:**

- Centralized SharedPrefsService for all app preferences (one service instead of scattered calls)
- Migrated multiple widgets to ConsumerWidget for Riverpod API readiness
- Replaced inline button code with reusable PrimaryButton

**Architecture Layers Contributed To (`lib/app/`):**

- Dependency Injection (lib/app/di/)
- Environment Configuration (lib/app/env/)
- Network Layer (lib/app/network/)
- Router setup (lib/app/router/)
- Services layer (lib/app/services/)
- App Shell / Navigation (lib/app/shell/)
- Theme system (lib/app/theme/)
- Utilities (lib/app/utils/)

**Feature Modules Built (`lib/features/`) --- 12+ modules:**

  -----------------------------------------------------------------------
  **Module**                          **Folder**
  ----------------------------------- -----------------------------------
  Authentication                      lib/features/auth/

  Home Dashboard                      lib/features/home_dashboard/

  EPC (Energy Performance             lib/features/epc/
  Certificate)                        

  Holiday Mode                        lib/features/holiday_mode/

  Insights                            lib/features/insights/

  Mode Toggle                         lib/features/mode_toggle/

  Settings                            lib/features/settings/

  Onboarding                          lib/features/onboarding/

  Welcome Home                        lib/features/welcome_home/

  Debug Tools                         lib/features/debug/

  More section                        lib/features/more/

  Global widgets                      lib/global_widgets/

  Localization                        lib/l10n/
  -----------------------------------------------------------------------

**Backend Contribution (R&D + Documentation):**

- Conducted **R&D** to choose the backend stack --- selected **Node.js + TypeScript + Prisma ORM + Better-Auth + SQLite** after evaluating alternatives.
- Set up the **EnergieBee backend server** (backend/energybee-backend/) --- initial scaffold, configuration, database migrations.
- Built the **Auth microservice** (eb-auth/) with Better-Auth.
- Wrote the comprehensive **`SETUP_GUIDE.md`** so teammates could onboard onto the backend without my involvement.

**Cross-Platform Deployment:**

- Android (full build, runs on physical devices)
- iOS --- created an **iOS Deployment Checklist** documenting code-signing, provisioning profiles, App Store Connect prerequisites
- **GitHub Actions CI/CD** for automated build artifacts on every push

**Outcome:** Major contribution to a live, ongoing client product --- touching the core architecture and the majority of user-facing features. EnergieBee is the centerpiece project of my internship and the deliverable I most often demonstrate when explaining what I learned. A complete screenshot inventory across Android phone, iOS phone, iPad, and Android tablet form factors is provided in **Appendix F-2**.

### Project 15 (Brief Mention): Independent / Parallel Work

While the focus of this internship report is on my Technext work, two parallel projects ran alongside the internship and reinforced the skills I developed at Technext:

- **SaaS Gym Iron** --- Independently designed and developed a multi-tenant gym management SaaS (Laravel 12 + React 18 / Inertia.js + MySQL) **delivered in September 2025 and currently serving 4 gyms in production**. Demonstrates multi-tenant architecture, RBAC (4 roles), reporting with Excel/PDF export, and cron-based automation.
- **NutriAI (Undergraduate Thesis)** --- End-to-end AI-driven personalized diet planning system: two-stage ML pipeline (Random Forest 78.80% + LightGBM 99.05%), Flutter mobile app, AdonisJS backend, two FastAPI ML microservices, deployed on AWS EC2.

These are explicitly **not part of the Technext internship** and are mentioned here only to provide complete context on technologies I worked with during the same period.

## 8.4 Development Process / Workflow

The mobile team at Technext follows an **iterative, PR-based, sprint-driven workflow**:

### Daily Workflow

12. **Pick up assigned tasks** from the **OneSuite** task-management platform each morning.
13. **Sync with team lead** on priorities and blockers.
14. **Pull latest `main`** branch and create a feature branch (feature/\<name\>).
15. **Implement the feature** locally using FVM-locked Flutter SDK.
16. **Run local checks** --- flutter analyze, flutter test, Husky pre-commit hooks (lint + format on commit).
17. **Push branch** and open a **GitHub Pull Request** with description + screenshots / demo APK.
18. **Senior code review** --- address comments, push fixes.
19. **CI/CD verification** --- **GitHub Actions** pipeline runs the build automatically.
20. **Merge** into main after approval.
21. **Update OneSuite** task status.

### Iteration Pattern

- Features are typically delivered in **3 -- 5 iterations**: initial implementation → review feedback → bug-fix pass → polish → final approval. The QuizTech app's **5 APK releases in 7 days** is a textbook example of this loop.

### Code-Quality Enforcement

- **Husky pre-commit hooks** automatically run linting / formatting on every commit --- bad code physically cannot be committed.
- **Commitlint** enforces Conventional Commit messages (feat:, fix:, chore:).
- **FVM** ensures everyone on the team runs the exact same Flutter SDK version --- eliminates "works on my machine" issues.
- **GitHub Actions CI/CD** runs the build on every push to catch regressions before review.

### Client Communication

- Client requirement changes were channelled through the team lead and project manager --- never directly to me as an intern.
- Demo APKs / build artifacts were the primary medium for showing progress to stakeholders.
- Bug reports came back through OneSuite tickets, which I then triaged and resolved.

# 9. Learning Outcomes

## 9.1 Technical Skills Gained

A complete inventory of the technical skills I either learned from scratch or significantly strengthened during the internship:

### Mobile Development (Primary)

  -----------------------------------------------------------------------
  **Skill**               **Level Reached**       **Where Demonstrated**
  ----------------------- ----------------------- -----------------------
  **Flutter / Dart**      Advanced                EnergieBee (12+
                                                  modules), QuizTech,
                                                  theme system, practice
                                                  apps

  **Riverpod state        Advanced                EnergieBee ---
  management**                                    providers across all
                                                  12+ feature modules

  **GoRouter declarative  Proficient              EnergieBee navigation
  navigation**                                    graph

  **FVM (Flutter Version  Proficient              All Flutter projects
  Management)**                                   

  **Clean architecture /  Advanced                EnergieBee, CRIS
  feature-based folders**                         

  **Localization (l10n)** Proficient              EnergieBee ---
                                                  multi-language support

  **Material 3 +          Proficient              EnergieBee
  Glassmorphism UI**                              frosted-glass screens

  **React Native / Expo** Intermediate            CRIS, Code Scanner,
                                                  DailyNotes

  **TypeScript**          Intermediate            CRIS, Code Scanner,
                                                  EnergieBee backend

  **Cross-platform        Proficient              EnergieBee, QuizTech,
  deployment (Android +                           CRIS
  iOS)**                                          
  -----------------------------------------------------------------------

### Backend (Secondary)

- **Node.js + TypeScript** --- server setup for EnergieBee backend
- **Prisma ORM** --- schema definition, migrations, type-safe queries
- **Better-Auth** --- modern Node.js authentication library
- **REST API design and integration**
- **SQLite** for embedded storage

### Tooling & DevOps

- **Git workflows** --- feature branches, PRs, rebasing, conflict resolution
- **GitHub Actions CI/CD** --- pipeline setup for automated builds
- **EAS Build** --- Expo cloud builds for Android/iOS
- **Husky + Commitlint** --- pre-commit quality gates
- **iOS deployment chain** --- certificates, provisioning profiles, App Store Connect

### Knowledge Domains

- Mobile App Security (OWASP Mobile Top 10, secure storage, certificate pinning)
- Authentication (OAuth 2.0, JWT internals, refresh-token rotation, MFA, biometric auth)
- Dependency Injection patterns
- Storage strategies (SharedPreferences vs Flutter Secure Storage decision matrix)
- Native vs Cross-Platform trade-offs

## 9.2 Soft Skills Gained

### Teamwork

- Worked alongside Aminul vai on the CRIS app --- split responsibilities, integrated work, resolved merge conflicts.
- Participated in **code reviews** --- both submitting work for senior review and reading senior PRs to learn from feedback.
- Onboarded other interns onto the boilerplate by writing the **BoilerPlate Flow** documentation.

### Communication

- Wrote **20+ formal technical documents** --- research reports, developer documentation, setup guides, architecture docs. Communication through written deliverables was as important as code.
- Documented bug fixes in dedicated files (cris-fix.docx) so the same issues could be referenced later.
- Sent **status updates** through OneSuite --- concise, factual, non-blocking.

### Time Management

- Authored a personal **time-management plan** (Personal time management.docx, 17 Nov 2025) early in the internship to handle parallel responsibilities (research tasks + learning + practice apps + later, two client projects + thesis).
- Successfully ran the **CRIS and EnergieBee client projects in parallel during February 2026** --- my single highest-output month.

### Problem Solving

- When stuck on an unfamiliar framework I defaulted to a **research-first approach**: read docs, build the smallest possible reproducer, then scale up. The MySQL Crash Recovery Guide was authored after I encountered and resolved a database crash on my own development machine --- turning a personal blocker into a team-reference document.

### Professional Ethics

- Met every research-task deadline with both DOCX and PDF deliverables.
- Used OneSuite religiously --- every task assigned was a task closed (or explicitly handed back).
- Took ownership of bugs introduced by my own commits and documented the resolutions.

# 10. Challenges Faced and Solutions

## Challenge 1: Switching from Solo Coding to PR-Based Team Workflow

- **Problem:** Before the internship I had built projects (notably the Gym Iron SaaS) entirely solo --- git commit was a save button. At Technext every change had to go through a feature branch, a PR, a senior code review, and a CI pipeline.
- **Solution:** Studied the company boilerplate's commit-message conventions, set up Husky + commitlint locally, and adopted small focused PRs (one feature per PR). Senior reviewers' early feedback was harsh-but-fair; I treated each review as free mentorship.
- **Outcome:** By the EnergieBee phase, my PRs were merged with significantly fewer revision rounds than they were during the QuizTech phase.

## Challenge 2: Understanding a Large Pre-Existing Codebase (EnergieBee)

- **Problem:** EnergieBee was not a greenfield project --- it had existing architecture (lib/app/di/, lib/app/network/, lib/app/router/, etc.) that I had to understand before contributing.
- **Solution:** Spent the first week purely reading code, drawing the navigation graph and the data-flow on paper, and authored the **BoilerPlate Flow** documentation as my way of forcing myself to internalize how data moved through the layers.
- **Outcome:** By the second week I was independently building feature modules following the existing patterns.

## Challenge 3: Riverpod Learning Curve

- **Problem:** Riverpod's compile-time-safe provider model was significantly different from setState and Provider patterns I had used in QuizTech.
- **Solution:** Built a dedicated **dependency-injection practice project** (dependency_injection, Jan 2026), then authored a personal reference document (flutter riverpod filefolder.docx, 26 Feb 2026) on Riverpod folder structure conventions.
- **Outcome:** Riverpod became my default state-management choice --- used across all 12+ EnergieBee modules.

## Challenge 4: Running Two Client Projects in Parallel (Feb 2026)

- **Problem:** February 2026 had both CRIS active work and EnergieBee kickoff. Context-switching between React Native and Flutter daily was draining.
- **Solution:** Strict time-blocking --- mornings on one project, afternoons on the other --- and using the same git/branch discipline on both projects so context lost on one was not multiplied by tooling confusion.
- **Outcome:** Both projects met their February milestones.

## Challenge 5: iOS Deployment Configuration (No Prior Mac Experience)

- **Problem:** EnergieBee required iOS deployment, but I had limited prior exposure to the Apple toolchain --- certificates, provisioning profiles, App Store Connect.
- **Solution:** Built an **iOS Deployment Checklist** as I learned, so each step had to be documented as I executed it. This converted a one-off task into a team-reference asset.
- **Outcome:** iOS build configuration was completed and the checklist became the team's iOS-release reference.

## Challenge 6: Tight Iteration Cycles (QuizTech --- 5 APKs in 7 Days)

- **Problem:** QuizTech required 5 successive APK builds within a single week, each addressing review feedback from the previous build.
- **Solution:** Treated each build as a mini-release --- short PRs, focused fixes, no scope creep, immediate build-and-share. Wrote a developer-doc per release to track what changed.
- **Outcome:** Final v5 build was approved; the iteration-velocity itself became a documented strength.

## Challenge 7: MySQL Database Crash During Development

- **Problem:** My local MySQL instance crashed during development, blocking client work.
- **Solution:** Diagnosed, recovered the data, and wrote up the entire recovery procedure as the **MySQL Crash Recovery Guide** (Mysql Crash Recovery Guide.docx/.pdf, 30 Jan 2026) so the team would have a playbook next time.
- **Outcome:** Recovered without data loss. The guide remains a team reference.

## Challenge 8: Choosing a Backend Stack for EnergieBee (R&D)

- **Problem:** EnergieBee needed a backend, and no decision had been made on stack. As the assigned R&D owner I had to evaluate options.
- **Solution:** Compared Express, AdonisJS, Fastify, and Nest.js across auth-library support, TypeScript ergonomics, ORM compatibility, and learning-curve. Recommended **Node.js + TypeScript + Prisma + Better-Auth + SQLite** and authored the SETUP_GUIDE.md to lock in the decision.
- **Outcome:** Backend direction was approved; teammate continued the implementation against the guide I wrote.

# 11. Comparison with Academic Knowledge

## How University Knowledge Helped

The BSc Software Engineering curriculum prepared me strongly in several areas that directly translated to the internship:

  -----------------------------------------------------------------------
  **Academic Subject**                **How It Helped on the Job**
  ----------------------------------- -----------------------------------
  **Object-Oriented Programming**     Dart is OOP-heavy --- classes,
                                      mixins, generics, inheritance all
                                      transferred directly

  **Data Structures & Algorithms**    Quiz scoring, list filtering,
                                      timer-based state transitions in
                                      QuizTech

  **Software Engineering / SDLC**     Understood Agile-style iteration
                                      loops; PR-based workflow felt
                                      natural

  **Database Systems (SQL)**          EnergieBee backend schema work and
                                      CRIS SQL database setup

  **Web Technologies**                TypeScript / JavaScript fluency for
                                      React Native projects

  **Software Design / Design          Recognized DI, Repository,
  Patterns**                          Singleton patterns in the company
                                      boilerplate

  **Requirements Engineering**        Translating client feature requests
                                      into module-level deliverables
  -----------------------------------------------------------------------

## Skills That Were Missing from Academic Coverage

The following were either absent or under-covered in the university curriculum, and I had to learn them on the job:

- **Modern reactive state management** (Riverpod, Provider, BLoC) --- university programs typically stop at MVC.
- **Cross-platform mobile frameworks** specifically --- Flutter and React Native were self-learned.
- **Pre-commit hooks and code-quality tooling** (Husky, commitlint, FVM, lint configurations) --- never encountered in coursework.
- **CI/CD pipelines** --- GitHub Actions, EAS Build were entirely new.
- **Git-based team workflows** --- feature branches, PR reviews, rebasing, conflict resolution at industrial scale.
- **Mobile-specific concerns** --- battery optimization, offline-first storage, secure storage on Keystore / Keychain, code signing, app store deployment.
- **Authentication libraries in production** --- JWT, OAuth 2.0, Better-Auth had to be self-researched.
- **Live-client iteration cadence** --- academic projects have a single submission; client projects have continuous releases.

## Gap Between Theory and Industry

The largest gaps I observed were not in *concepts* (academia covered these well) but in **tooling, workflow, and scale**:

- Academic projects are typically **single-developer** --- industry is collaborative from day one.
- Academic code is graded **once** --- industry code is **reviewed by peers continuously**.
- Academic deadlines are **soft** --- client deadlines are tied to billable hours.
- Academic projects rarely exceed **5,000 lines of code** --- production codebases routinely run into **tens of thousands**.
- Academia teaches **what a framework is** --- industry teaches **how to onboard onto an existing one in a week**.

The internship was, in effect, the bridge across all of these gaps.

# 12. Conclusion

## Overall Experience

The six months at **Technext Limited** (September 2025 -- March 2026) constitute the most concentrated period of professional growth I have experienced as a software engineer. I entered the internship with theoretical knowledge, a Coursera-level interest in Flutter, and a SaaS side-project under my belt. I exit it with **two client mobile applications**, a **completed Coursera certification**, **7 published research reports**, **8+ practice apps**, and **20+ technical documents** --- and, more importantly, with the practical instincts of a working mobile developer.

The structure of the internship --- research → learning → practice → client work --- turned out to be exactly the scaffolding I needed. The early research phase (Tasks 1 -- 6) gave me the vocabulary and mental models of mobile development before I wrote a single line of production code. The QuizTech build (Task 7) was the bridge into hands-on Flutter. The Coursera course and Dart practice projects deepened my Dart fluency. By the time CRIS and EnergieBee landed, I was ready to deliver.

## Career Impact

Concretely, this internship:

- Established **Flutter and Riverpod** as my primary mobile stack --- a marketable specialization.
- Gave me hands-on **client-facing project experience**, which is rare to obtain before graduation.
- Built my **public portfolio** --- research reports, APK builds, Git history --- that I can demonstrate to future employers.
- Taught me the **PR-based collaborative workflow** that every modern engineering team uses.
- Strengthened my **cross-platform capability** --- I am now productive in both Flutter and React Native.
- Validated my interest in **mobile app engineering** as a career direction.

## Importance of the Internship Experience

For BSc Software Engineering students, the internship is **the single highest-leverage component of the entire degree program**. Theoretical coursework is necessary but insufficient --- it cannot replicate working inside a real engineering team, on real client codebases, under real deadlines, with real consequences for the code I ship.

Without this internship I would not have known:

- What clean architecture *feels* like at scale
- How Git workflows operate when more than one person commits
- How code reviews shape engineering judgment
- How to onboard onto an unfamiliar codebase in one week
- How CI/CD pipelines change the meaning of "done"

These are not abstract benefits --- they are the difference between a fresh graduate who can be assigned a task and one who cannot.

# 13. Recommendations

## 13.1 For the Company (Technext Limited)

I am grateful for the experience and offer these suggestions in the spirit of contribution, not critique:

22. **Maintain the research → learning → practice → client work onboarding structure.** This was the single most effective aspect of my internship. New interns should continue to receive the same scaffolded ramp-up.
23. **Maintain a public-internal "intern wall"** showcasing the apps and research that current and past interns have delivered. The QuizTech APK iterations and the BoilerPlate Flow docs are examples of artifacts other interns could learn from on day one.
24. **Formalize a knowledge-sharing session schedule** --- short weekly or biweekly knowledge shares (15 -- 20 minutes) where one engineer presents a tool, pattern, or recent learning. I would have benefitted from this during the Riverpod learning curve.
25. **Standardize the "first PR" experience** --- a starter ticket on the boilerplate repo that every new intern resolves in their first week. This shortens the time-to-first-merged-PR significantly.
26. **Expand the BoilerPlate Flow documentation** I authored into the official onboarding doc, so future interns have a written walkthrough of the data-flow patterns from day one.

## 13.2 For the University (Metropolitan University)

Based on the gaps I observed between academic coverage and industry expectations:

27. **Introduce a mandatory mobile-app development course** covering at least one of Flutter / React Native. Mobile is no longer a niche --- it is one of the dominant deployment targets for modern software.
28. **Teach Git as a multi-developer workflow**, not as git commit and git push. Feature branches, pull requests, code review, rebasing, and conflict resolution should be required curriculum.
29. **Introduce CI/CD into a senior-year project course.** Even a basic GitHub Actions pipeline that runs tests on push would prepare students for industry expectations.
30. **Add code-quality tooling to coursework** --- linters, formatters, pre-commit hooks. Students should encounter Husky / ESLint / Prettier / flutter analyze before graduation, not after.
31. **Encourage parallel projects in the final year** --- small, scoped industry-style projects with iterative submission rather than single big-bang submissions. This better matches industry iteration cadence.
32. **Strengthen the internship-supervision feedback loop** --- periodic check-ins between the company supervisor, university supervisor, and student during the internship (not only at the end) would help identify learning gaps early.

# 14. References

The following resources were consulted during the internship and the preparation of research deliverables:

## Official Documentation

33. **Flutter Official Documentation** --- https://docs.flutter.dev
34. **Dart Language Tour** --- https://dart.dev/guides/language/language-tour
35. **Riverpod Documentation** --- https://riverpod.dev
36. **GoRouter Documentation** --- https://pub.dev/packages/go_router
37. **React Native Documentation** --- https://reactnative.dev
38. **Expo Documentation** --- https://docs.expo.dev
39. **TypeScript Handbook** --- https://www.typescriptlang.org/docs
40. **Node.js Documentation** --- https://nodejs.org/docs
41. **Prisma ORM Documentation** --- https://www.prisma.io/docs
42. **Better-Auth Documentation** --- https://better-auth.com

## Security & Authentication

43. **OWASP Mobile Top 10** --- https://owasp.org/www-project-mobile-top-10
44. **RFC 7519 --- JSON Web Tokens (JWT)** --- https://datatracker.ietf.org/doc/html/rfc7519
45. **OAuth 2.0 Framework --- RFC 6749**

## Courses

46. **Coursera Flutter Development Specialization** (5 modules, Dec 2025 -- Feb 2026)

## Tools & Platforms

47. **GitHub Actions Documentation** --- https://docs.github.com/actions
48. **EAS Build Documentation** --- https://docs.expo.dev/build/introduction
49. **FVM (Flutter Version Management)** --- https://fvm.app
50. **Husky** --- https://typicode.github.io/husky
51. **Commitlint** --- https://commitlint.js.org

## Internally Authored Deliverables (Self-Reference)

52. Task 1 -- Task 7 research reports (Technext internal)
53. Quiz Tech Flutter App Developer Documentation
54. BoilerPlate Flow Documentation (Full Data Flow, Logic Writing Flow)
55. EnergieBee Backend SETUP_GUIDE.md
56. iOS Deployment Checklist (EnergieBee)
57. MySQL Crash Recovery Guide

# 15. Appendices

## Appendix A --- Project Inventory Summary

  -----------------------------------------------------------------------
  **Metric**                          **Count**
  ----------------------------------- -----------------------------------
  Research tasks completed            7

  Client projects contributed to      2 (EnergieBee, CRIS / PTIQCS)

  Apps built (research + practice +   8+
  client)                             

  Feature modules developed in        12+
  EnergieBee                          

  Architecture layers contributed to  8 (di, env, network, router,
  in EnergieBee                       services, shell, theme, utils)

  APK builds released                 6+

  Boilerplate / template projects     4
  contributed to                      

  Technical documents authored        20+

  Cheat sheets created                3

  Courses completed                   1 (Coursera Flutter --- 5 modules)

  Languages used                      5 (Dart, TypeScript, JavaScript,
                                      Python, SQL)

  Frameworks used                     10+ (Flutter, Riverpod, GoRouter,
                                      Dio, Freezed, React Native, Expo,
                                      Node.js, Prisma, Better-Auth, ...)
  -----------------------------------------------------------------------

## Appendix B --- Complete Timeline (Month-by-Month)

  -----------------------------------------------------------------------
  **Month**                           **Key Deliverables**
  ----------------------------------- -----------------------------------
  **Sep 2025**                        Joined Technext. Task 1 (Native vs
                                      Cross-Platform). Task 2 (Mobile Dev
                                      Approaches --- 7 deliverables).
                                      Internship Work Log started.

  **Oct 2025**                        Tasks 3 -- 6 (Security, Auth &
                                      Authz, JWT, SharedPref vs Secure
                                      Storage). First Flutter
                                      Login/Signup practice app. Flutter
                                      Common Widgets reference. Test APK
                                      build (rt.apk).

  **Nov 2025**                        **Task 7 --- QuizTech app (5 APKs,
                                      18 screens, full documentation).**
                                      React Native + Expo 15-day learning
                                      plan executed. TodoApp + DailyNotes
                                      practice apps. Flutter
                                      mobile-app-template configured.

  **Dec 2025**                        BoilerPlate Flow documentation
                                      authored. OueDyan Boilerplate
                                      configured. Coursera Flutter
                                      Modules 1 -- 4. 3 cheat sheets.
                                      Dart practice projects (dart_debug,
                                      first_project, socond_task).

  **Jan 2026**                        Dart practice continued
                                      (dependency_injection, snake game).
                                      BoilerplateFlutter practice clone.
                                      Code Scanner Expo app. MySQL Crash
                                      Recovery Guide. **CRIS project
                                      setup.**

  **Feb 2026**                        **CRIS active development** (auth,
                                      dashboard, inspections, profile,
                                      EAS build). **EnergieBee kickoff**
                                      (8+ modules + Riverpod + FVM +
                                      assets pipeline). Coursera Module 5
                                      complete. Riverpod & Architecture
                                      documentation.

  **Mar 2026**                        **EnergieBee major development**
                                      --- Settings, global widgets, app
                                      shell, theming, EPC, debug tools,
                                      CI/CD, iOS deployment config.
                                      **EnergieBee backend R&D +
                                      SETUP_GUIDE.md.** Flutter
                                      default-theme projects.
  -----------------------------------------------------------------------

## Appendix C --- EnergieBee Feature-Module Inventory

> lib/\
> ├── app/\
> │ ├── di/ --- Dependency injection\
> │ ├── env/ --- Environment configuration\
> │ ├── network/ --- REST/Dio network layer\
> │ ├── router/ --- GoRouter routes\
> │ ├── services/ --- App-wide services (e.g. SharedPrefsService)\
> │ ├── shell/ --- App shell / navigation skeleton\
> │ ├── theme/ --- Light/dark/typography/colors\
> │ └── utils/ --- Utility helpers\
> ├── features/\
> │ ├── auth/ --- Sign-in, Sign-up, Forgot Password, OTP\
> │ ├── home_dashboard/ --- Thermostat, room cards, scroll handling\
> │ ├── epc/ --- Energy Performance Certificate module\
> │ ├── holiday_mode/ --- Holiday mode feature\
> │ ├── insights/ --- Data analytics\
> │ ├── mode_toggle/ --- App mode switching\
> │ ├── settings/ --- Settings, edit tariff, theme persistence\
> │ ├── onboarding/ --- User onboarding flow\
> │ ├── welcome_home/ --- Welcome screen\
> │ ├── debug/ --- Debug/developer tools\
> │ └── more/ --- More section (fully localized)\
> ├── global_widgets/ --- PrimaryButton, SecondaryButton, InputField, AppLogoFooter\
> └── l10n/ --- Multi-language support

## Appendix D --- QuizTech Release Iteration Log

  --------------------------------------------------------------------------------
  **Release**       **Filename**               **Date**          **Highlights**
  ----------------- -------------------------- ----------------- -----------------
  v1                quiz-rajon.apk             31 Oct 2025       First playable
                                                                 build --- login +
                                                                 quiz display

  v2                quiztech-rajon.apk         1 Nov 2025        Post-review bug
                                                                 fixes

  v3                quiztech-rajon-two.apk     4 Nov 2025        Feature additions
                                                                 (history, search)

  v4                quiztech-rajon-third.apk   5 Nov 2025        UX refinements +
                                                                 animations

  v5                quiztech-rajon-four.apk    6 Nov 2025        Final stable
                                                                 build, complete
                                                                 documentation
  --------------------------------------------------------------------------------

## Appendix E --- Research Deliverables Inventory

  -----------------------------------------------------------------------
  **Task**                **Deliverable(s)**      **Date**
  ----------------------- ----------------------- -----------------------
  Task 1                  Native vs               19 Sep 2025
                          Cross-Platform (DOCX +  
                          PDF)                    

  Task 2                  Flutter / Native        24 -- 26 Sep 2025
                          Android / Native iOS /  
                          Native React +          
                          All-in-One +            
                          AI-Enhanced             

  Task 3                  Mobile App Security     3 -- 7 Oct 2025
                          Best Practices (draft + 
                          final DOCX + PDF)       

  Task 4                  Authentication &        7 -- 8 Oct 2025
                          Authorization in Mobile 
                          Apps (DOCX + PDF)       

  Task 5                  Login/Signup Plan +     8 -- 10 Oct 2025
                          Day-by-Day Breakdown +  
                          JWT Deep Dive           

  Task 6                  SharedPreferences vs    13 Oct 2025
                          Flutter Secure Storage  
                          (DOCX)                  

  Task 7                  QuizTech                31 Oct -- 21 Nov 2025
                          Documentation + 5       
                          APKs + 18 Screenshots   
  -----------------------------------------------------------------------

## Appendix F --- QuizTech Application Screenshots (18 Screens)

The following 18 screenshots capture every screen of the **QuizTech Flutter application** I built as Research Task 7 (October -- November 2025). Each is a JPG capture from the final v5 (quiztech-rajon-four.apk) build.

### F.1 --- App Icon & Launch

![](./extracted_media/media/image1.jpg){width="3.2in"}

*Figure F.1 --- Custom app launcher icon configured via `flutter_launcher_icons`.*

### F.2 --- Login Screen

![](./extracted_media/media/image2.jpg){width="3.2in"}

*Figure F.2 --- Login screen with email/password authentication and JWT-based session.*

### F.3 --- Home Screen

![](./extracted_media/media/image3.jpg){width="3.2in"}

*Figure F.3 --- Home screen showing available quiz categories and entry points.*

### F.4 --- Quiz Display

![](./extracted_media/media/image4.jpg){width="3.2in"}

*Figure F.4 --- Quiz question rendering with multi-option layout.*

### F.5 --- Quiz Start

![](./extracted_media/media/image5.jpg){width="3.2in"}

*Figure F.5 --- Quiz session initialization screen.*

### F.6 --- Correct Answer Feedback

![](./extracted_media/media/image6.jpg){width="3.2in"}

*Figure F.6 --- Visual feedback for correct answer selection (green indicator).*

### F.7 --- Wrong Answer Feedback

![](./extracted_media/media/image7.jpg){width="3.2in"}

*Figure F.7 --- Visual feedback for incorrect answer (red indicator).*

### F.8 --- Submit Button

![](./extracted_media/media/image8.jpg){width="3.2in"}

*Figure F.8 --- Quiz submission UI with submit call-to-action.*

### F.9 --- Submit Score

![](./extracted_media/media/image9.jpg){width="3.2in"}

*Figure F.9 --- Score submission screen showing final result.*

### F.10 --- Quiz History

![](./extracted_media/media/image10.jpg){width="3.2in"}

*Figure F.10 --- Past quiz attempts persisted locally via Hive NoSQL storage.*

### F.11 --- Search

![](./extracted_media/media/image11.jpg){width="3.2in"}

*Figure F.11 --- Search functionality across quiz catalog.*

### F.12 --- Continue Pending Quiz

![](./extracted_media/media/image12.jpg){width="3.2in"}

*Figure F.12 --- Resume an in-progress quiz from saved state.*

### F.13 --- Time-Over Auto-Submit

![](./extracted_media/media/image13.jpg){width="3.2in"}

*Figure F.13 --- Auto-submit triggered when per-question timer expires.*

### F.14 --- Drawer Navigation

![](./extracted_media/media/image14.jpg){width="3.2in"}

*Figure F.14 --- Side-drawer navigation for global app sections.*

### F.15 --- Scores Screen

![](./extracted_media/media/image15.jpg){width="3.2in"}

*Figure F.15 --- Detailed scores listing with per-attempt breakdown.*

### F.16 --- Score Animation

![](./extracted_media/media/image16.jpg){width="3.2in"}

*Figure F.16 --- Animated score reveal using Flutter implicit animations.*

### F.17 --- Profile Screen

![](./extracted_media/media/image17.jpg){width="3.2in"}

*Figure F.17 --- User profile management with editable fields.*

### F.18 --- Additional Screen

![](./extracted_media/media/image18.jpg){width="3.2in"}

*Figure F.18 --- Supporting confirmation/edge-case screen.*

## Appendix F-2 --- EnergieBee® Smart Home Visual Asset Inventory (Flagship Client Project)

This appendix presents the complete visual asset inventory for the **EnergieBee® Smart Home** Flutter application — the centrepiece client deliverable of this internship. The same five-screen store-listing sequence (EPC dashboard → feature list → solar → heating → live overview) is rendered for **four distinct form factors**: Android phone, iOS phone, iPad tablet, and Android tablet. This evidences the cross-platform deployment capability described in §8.3 / Project 14.

### F-2.1 --- Brand and Identity Assets

#### F-2.1.1 --- App Logo

![EnergieBee app logo (honeycomb + bee silhouette, yellow on dark)](./energiebee_media_small/eb_logo.png){width="2.8in"}

*Figure F-2.1 --- EnergieBee® app launcher icon. Honeycomb cluster with a stylised bee at the centre, rendered in EnergieBee yellow on a dark charcoal background. Used as the app launcher icon on Android and iOS, and as the favicon for the backend admin surfaces.*

#### F-2.1.2 --- App Store Cover

![EnergieBee App Store listing cover banner](./energiebee_media_small/eb_app_store_cover.png){width="6.5in"}

*Figure F-2.2 --- EnergieBee® App Store cover banner: app title, "Smart Home" category, "Free · In-App Purchases", a Share affordance, and three live phone mockups demonstrating the EPC dashboard.*

#### F-2.1.3 --- Feature Graphic (Play Store)

![EnergieBee feature graphic with phone mockup + logotype](./energiebee_media_small/eb_feature_graphic.png){width="6.5in"}

*Figure F-2.3 --- Play Store feature graphic. Phone mockup of the live "Good Morning" EPC dashboard alongside the Energiebee® logotype on a honeycomb backdrop.*

### F-2.2 --- Android Phone Store Screenshots (5 frames)

These are the 5 portrait-oriented Play Store screenshots shipped for Android phones.

![Android phone — EPC dashboard "Smart Home" listing screenshot](./energiebee_media_small/eb_android_1.png){width="3.2in"}

*Figure F-2.4 — Android #1 — "Energiebee® Smart Home" hero. EPC card with D → B rating, £1,890/yr current → £1,490/yr potential → £400/yr saving, full A–G ranking, Last EPC Feb 2025, Tariff & provider section visible below.*

![Android phone — "Everything You Need in One App" feature list](./energiebee_media_small/eb_android_2.png){width="3.2in"}

*Figure F-2.5 — Android #2 — "Everything You Need in One App" feature list: Real-time Energy Tracking, Solar Performance Insights, Smart Heating Control, Savings Recommendations, EPC Rating Analysis — set against the EnergieBee honeycomb brand mark.*

![Android phone — Solar Intelligence (EPC solar potential + installed solar)](./energiebee_media_small/eb_android_3.png){width="3.2in"}

*Figure F-2.6 — Android #3 — "Solar Intelligence". Solar tab of the dashboard: EPC · Solar potential (D → A, £540/yr → £1,033/yr, £493/yr Save) and "Installed solar — Sunsync 5kW Hybrid (no battery), 15 panels · 300W · installed 2017".*

![Android phone — Efficient Heating (dual-phone composition)](./energiebee_media_small/eb_android_4.png){width="3.2in"}

*Figure F-2.7 — Android #4 — "Efficient Heating". Two phones composed side-by-side: left phone shows the Heating tab with EPC heating potential (D → B, £800/yr → £550/yr, £200–£250/yr saving) and the installed "Mitsubishi Electric — Air-source heat pump" system; right phone shows the Smart Saving recommendation list (one-degree thermostat drop, pre-heat hot water at noon, standby kills, agile tariff usage, hot wash at 40 °C).*

![Android phone — Live Energy Overview (solar cycle + live flow)](./energiebee_media_small/eb_android_5.png){width="3.2in"}

*Figure F-2.8 — Android #5 — "Live Energy Overview". "Welcome back — all set up" verification banner; "Today's solar cycle" for Tuesday 14 May, partly cloudy, with Sunrise 06:42, Peak 13:00 · 3.0 kW, Sunset 20:18, hour-by-hour solar production bars, and a live NOW · 13:24 stamp.*

### F-2.3 --- iOS Phone Store Screenshots (5 frames)

These five screenshots are the App Store equivalents, optimized for iPhone form factors with the iOS notch/Dynamic Island clearly visible.

![iOS phone — EPC dashboard listing screenshot](./energiebee_media_small/eb_ios_1.png){width="3.2in"}

*Figure F-2.9 — iOS #1 — EnergieBee® Smart Home hero on an iPhone form factor. Same EPC dashboard content as the Android frame, optimized for an iPhone with rounded corners and Dynamic Island.*

![iOS phone — Everything You Need in One App](./energiebee_media_small/eb_ios_2.png){width="3.2in"}

*Figure F-2.10 — iOS #2 — Feature pillar list with the iPhone safe-area treatment.*

![iOS phone — Solar Intelligence](./energiebee_media_small/eb_ios_3.png){width="3.2in"}

*Figure F-2.11 — iOS #3 — Solar Intelligence on iPhone: EPC solar potential D → A, £540/yr → £1,033/yr · £493/yr Save, Installed solar block with system summary (1.5 kWp / No battery / 3.6 kW inverter), and the iOS bottom-tab bar visible.*

![iOS phone — Efficient Heating (dual-phone composition)](./energiebee_media_small/eb_ios_4.png){width="3.2in"}

*Figure F-2.12 — iOS #4 — Efficient Heating dual-iPhone composition. Left iPhone: Heating tab with EPC heating potential and installed Mitsubishi heat pump. Right iPhone: Smart Saving recommendation list.*

![iOS phone — Live Energy Overview](./energiebee_media_small/eb_ios_5.png){width="3.2in"}

*Figure F-2.13 — iOS #5 — Live Energy Overview on iPhone: verification banner, "Today's solar cycle" with sunrise/peak/sunset, hour-by-hour bar chart, "Live · NOW 13:24" stamp, and the "Energy flow now — Where your power is going" header.*

### F-2.4 --- iPad Store Screenshots (Tablet Layout)

The iPad screenshots demonstrate that the same Flutter codebase scales gracefully from a phone form factor to a tablet layout — the dashboard expands to a wider grid, the EPC ranking bars use horizontal real estate, and the bottom tab bar remains anchored.

![iPad — EnergieBee Smart Home dashboard](./energiebee_media_small/eb_ipad_1.png){width="6.0in"}

*Figure F-2.14 — iPad #1 — "Energiebee® Smart Home" dashboard on iPad. The Energy tab now exposes the full EPC card, Tariff & provider (Octopus Energy at £1,840/yr current), and an "Energy at a glance" panel — all visible without scrolling.*

![iPad — "Everything You Need" feature pillars](./energiebee_media_small/eb_ipad_2.png){width="6.0in"}

*Figure F-2.15 — iPad #2 — Feature pillar pills laid out in iPad-scale typography.*

![iPad — Solar Intelligence (full-width)](./energiebee_media_small/eb_ipad_3.png){width="6.0in"}

*Figure F-2.16 — iPad #3 — Solar Intelligence on iPad. EPC card (D → A, £540 → £1,033/yr, £493/yr Save), Installed solar block (Sunsync 5kW Hybrid · 1.5 kWp · No battery · 3.6 kW Inverter), and "Today's solar cycle" with hourly production bars — all visible in a single tablet viewport.*

![iPad — Efficient Heating with Recommended Optimizations](./energiebee_media_small/eb_ipad_4.png){width="6.0in"}

*Figure F-2.17 — iPad #4 — Efficient Heating on iPad. EPC heating potential (D → B, £900/yr → £700/yr, £150–£250/yr Save), Heating system summary (Mitsubishi Electric Air-source heat pump, Ecodan 8 kW · 5 yrs old, 8 kW Power / 3.2 COP), and the Recommended Optimizations list (heat-pump tariff move with Immediate payback and Best ROI badge; loft & wall insulation improvement, Long-term).*

![iPad — Live Energy Overview (tablet)](./energiebee_media_small/eb_ipad_5.png){width="6.0in"}

*Figure F-2.18 — iPad #5 — Live Energy Overview on iPad: verification banner, today's solar cycle for Tuesday 14 May, sunrise/peak/sunset timings, full-width hourly bar chart, and the live energy-flow panel.*

### F-2.5 --- Android Tablet Store Screenshots

The Android tablet screenshots target Play Store tablet listings; layout matches the iPad treatment with the platform-appropriate navigation chrome.

![Android tablet — Smart Home hero (Energy tab)](./energiebee_media_small/eb_tab_1.png){width="3.2in"}

*Figure F-2.19 — Android tablet #1 — Smart Home hero with the EPC dashboard, Tariff & provider, and an "Energy at a glance" panel.*

![Android tablet — Everything You Need feature list](./energiebee_media_small/eb_tab_2.png){width="3.2in"}

*Figure F-2.20 — Android tablet #2 — Feature pillar list.*

![Android tablet — Solar Intelligence](./energiebee_media_small/eb_tab_3.png){width="3.2in"}

*Figure F-2.21 — Android tablet #3 — Solar Intelligence rendering on Android tablet.*

![Android tablet — Efficient Heating](./energiebee_media_small/eb_tab_4.png){width="3.2in"}

*Figure F-2.22 — Android tablet #4 — Efficient Heating with installed system and recommended optimizations.*

![Android tablet — Live Energy Overview](./energiebee_media_small/eb_tab_5.png){width="3.2in"}

*Figure F-2.23 — Android tablet #5 — Live Energy Overview with today's solar cycle and live energy flow.*

### F-2.6 --- Summary of Visual Asset Inventory

  -----------------------------------------------------------------------
  **Asset Category**                  **Count**
  ----------------------------------- -----------------------------------
  Brand / identity assets             3 (Logo, App Store Cover, Feature
                                      Graphic)

  Android phone store screenshots     5

  iOS phone store screenshots         5

  iPad store screenshots              5

  Android tablet store screenshots    5

  **Total EnergieBee visual assets**  **23 images**
  -----------------------------------------------------------------------

These store-listing screenshots double as a high-fidelity record of the production EnergieBee UI as it stood at the close of my internship.

## Appendix G --- Daily Work Log (Excerpt from Original Log)

The official **`Internship Work Log.docx`** was maintained on company premises and submitted to my company supervisor. The first ten days of entries are reproduced verbatim below as a representative sample of the granular task-level reporting that continued throughout the internship.

**Header (from original log):**

> **Technext --- Software Engineering (Mobile App Development)**
> **Internship Work Log**
> Name: Rajon Talukdar | ID: 213-134-004
> Supervisor: Farhan Mahbub
> Duration: From 17 Sep 2025 onwards

### Day 1 --- 17 September 2025

- **Topic:** Organization Environment Set-up
- **Environment Set-up:** Technical setup (ID, Fingerprint).
- **Microsoft Teams:** Microsoft Teams access to connect with the team.
- **Supervisor Assigned:** Farhan Mahbub (connected to the team hierarchy).

### Day 2 --- 18 September 2025

- **Topic:** Native vs Cross-Platform Mobile App Development
- **Research Areas (Task 1):**
- Native App Development: Pros & Cons (iOS with Swift/Objective-C, Android with Kotlin/Java).
- Cross-Platform Development: Pros & Cons (React Native, Flutter).
- My Recommendation: Based on my findings, React Native is recommended.

### Day 3 --- 19 September 2025

- **Topic:** Submit Task 1
- **Activity:** Enhanced the outcome and submitted the final Task 1 deliverable.

### Day 4 --- 22 September 2025

- **Topic:** Native Android (Kotlin / Java)
- **Research Areas (Task 2):**
- Development Environment: typical setup (IDE, SDKs, system requirements).
- Ecosystem & Community: size, activity, maturity of libraries/plugins.
- Performance & Scalability: strengths and limitations for large apps.
- Platform Feature Access: native APIs (camera, fingerprint, face unlock).
- Maintenance & Updates: ease of long-term maintenance.
- Companies/Apps Using It: at least 3 well-known examples.

### Day 5 --- 23 September 2025

- **Topic:** Native iOS (Swift)
- **Research Areas (Task 2):** Same six-point framework applied to native iOS (development environment, ecosystem, performance, platform access, maintenance, sample apps).

### Day 6 --- 24 September 2025

- **Topic:** React Native
- **Research Areas (Task 2):** Same six-point framework applied to React Native.

### Day 7 --- 25 September 2025

- **Topic:** Flutter
- **Research Areas (Task 2):** Same six-point framework applied to Flutter.

### Day 8 --- 26 September 2025

- **Topic:** Submit Task 2
- **Activity:**
- Cross-checked all parts with reference material to ensure nothing was missed.
- Merged all four platform-specific reports into one consolidated document.
- Submitted the final Task 2 deliverable.

*The work log continued in the same per-day, per-task format through March 2026. Subsequent entries covered: October security/auth/JWT/storage research (Tasks 3 -- 6), November QuizTech build iterations (Task 7 --- 5 APK releases), December Coursera Flutter modules, January Dart practice + CRIS kickoff, February CRIS / EnergieBee parallel work, and March EnergieBee module expansion + backend R&D + iOS deployment setup. The full log is available on request from Technext.*

## Appendix H --- Code Samples

This appendix presents representative code samples from work I authored during the internship.

### H.1 --- QuizTech: JWT Login via REST API (`ApiService.login`)

A representative code sample from the QuizTech app showing JWT-based authentication against the backend, with secure token persistence via flutter_secure_storage:

> // From QuizTech Developer Documentation - Login flow\
> final response = await http.post(\
> Uri.parse('\$baseUrl/auth/login'),\
> headers: {'Content-Type': 'application/json'},\
> body: jsonEncode({"email": email, "password": password}),\
> );\
> \
> if (response.statusCode == 200) {\
> final data = jsonDecode(response.body);\
> final token = data['token'];\
> \
> // Persist JWT in OS-level secure storage (Keystore / Keychain)\
> await secureStorage.write(key: 'jwt_token', value: token);\
> \
> // Update reactive state -> UI rebuilds to home screen\
> authProvider.setLoggedIn(true);\
> } else {\
> throw Exception('Login failed: \${response.statusCode}');\
> }

### H.2 --- QuizTech: Provider-based State Management

> class AuthProvider extends ChangeNotifier {\
> bool \_isLoggedIn = false;\
> String? \_userEmail;\
> \
> bool get isLoggedIn => \_isLoggedIn;\
> String? get userEmail => \_userEmail;\
> \
> void setLoggedIn(bool value, {String? email}) {\
> \_isLoggedIn = value;\
> \_userEmail = email;\
> notifyListeners(); // triggers reactive rebuild across all listeners\
> }\
> \
> Future\<void\> logout() async {\
> await secureStorage.delete(key: 'jwt_token');\
> \_isLoggedIn = false;\
> \_userEmail = null;\
> notifyListeners();\
> }\
> }

### H.3 --- QuizTech: Folder Architecture

> lib/\
> ├── constants/ App-wide constants, enums, static config\
> ├── data/ Local/mock data for quizzes and entities\
> ├── layout/ Layouts, navigation structures, app scaffolds\
> ├── models/ Data models (Quiz, User, Score, ...)\
> ├── services/ API calls (http) + local storage (Hive)\
> ├── screens/ UI pages (Login, Home, Quiz, Score, Profile, ...)\
> ├── widgets/ Reusable UI components\
> ├── utils/ Helpers (score calc, date format, validation)\
> ├── provider/ ChangeNotifier state (Auth, Score, Sound)\
> └── main.dart Entry point + initialization (Flutter, Hive, Providers)

### H.4 --- EnergieBee: Riverpod Provider Pattern (Representative)

> // Service definition + provider exposure\
> final sharedPrefsServiceProvider = Provider\<SharedPrefsService\>((ref) {\
> return SharedPrefsService();\
> });\
> \
> // Theme state --- persisted via SharedPrefsService\
> final themeModeProvider =\
> StateNotifierProvider\<ThemeModeNotifier, ThemeMode\>((ref) {\
> final prefs = ref.watch(sharedPrefsServiceProvider);\
> return ThemeModeNotifier(prefs);\
> });\
> \
> class ThemeModeNotifier extends StateNotifier\<ThemeMode\> {\
> final SharedPrefsService \_prefs;\
> ThemeModeNotifier(this.\_prefs) : super(\_prefs.loadThemeMode());\
> \
> Future\<void\> toggle() async {\
> state = state == ThemeMode.dark ? ThemeMode.light : ThemeMode.dark;\
> await \_prefs.saveThemeMode(state);\
> }\
> }\
> \
> // Widget consumption via ConsumerWidget\
> class SettingsScreen extends ConsumerWidget {\
> @override\
> Widget build(BuildContext context, WidgetRef ref) {\
> final themeMode = ref.watch(themeModeProvider);\
> return Switch(\
> value: themeMode == ThemeMode.dark,\
> onChanged: (\_) => ref.read(themeModeProvider.notifier).toggle(),\
> );\
> }\
> }

### H.5 --- EnergieBee: GoRouter Configuration (Representative)

> final appRouterProvider = Provider\<GoRouter\>((ref) {\
> return GoRouter(\
> initialLocation: '/welcome',\
> routes: \[\
> GoRoute(path: '/welcome', builder: (\_, \_\_) => const WelcomeScreen()),\
> GoRoute(path: '/signin', builder: (\_, \_\_) => const SignInScreen()),\
> GoRoute(path: '/signup', builder: (\_, \_\_) => const SignUpScreen()),\
> GoRoute(path: '/otp', builder: (\_, \_\_) => const OtpScreen()),\
> ShellRoute(\
> builder: (\_, \_\_, child) => AppShell(child: child),\
> routes: \[\
> GoRoute(path: '/home', builder: (\_, \_\_) => const HomeDashboard()),\
> GoRoute(path: '/insights', builder: (\_, \_\_) => const InsightsScreen()),\
> GoRoute(path: '/more', builder: (\_, \_\_) => const MoreScreen()),\
> \],\
> ),\
> \],\
> );\
> });

### H.6 --- EnergieBee Backend: Prisma Schema (Representative)

> // schema.prisma - Better-Auth + Prisma + SQLite\
> generator client {\
> provider = "prisma-client-js"\
> }\
> \
> datasource db {\
> provider = "sqlite"\
> url = env("DATABASE_URL")\
> }\
> \
> model User {\
> id String @id @default(cuid())\
> email String @unique\
> emailVerified Boolean @default(false)\
> name String?\
> image String?\
> createdAt DateTime @default(now())\
> updatedAt DateTime @updatedAt\
> sessions Session\[\]\
> accounts Account\[\]\
> }\
> \
> model Session {\
> id String @id @default(cuid())\
> userId String\
> expiresAt DateTime\
> token String @unique\
> user User @relation(fields: \[userId\], references: \[id\], onDelete: Cascade)\
> }

### H.7 --- CI/CD: GitHub Actions Workflow (Representative --- EnergieBee)

> name: Flutter CI\
> \
> on:\
> push:\
> branches: \[main, develop\]\
> pull_request:\
> branches: \[main\]\
> \
> jobs:\
> build:\
> runs-on: ubuntu-latest\
> steps:\
> - uses: actions/checkout@v4\
> - uses: subosito/flutter-action@v2\
> with:\
> flutter-version: '3.x'\
> channel: 'stable'\
> - run: flutter pub get\
> - run: flutter analyze\
> - run: flutter test\
> - run: flutter build apk --release\
> - uses: actions/upload-artifact@v4\
> with:\
> name: energiebee-apk\
> path: build/app/outputs/flutter-apk/app-release.apk

## Appendix I --- Certificates and Verification Documents

The following supporting documents are appended physically to the printed copy of this report:

58. **Internship Completion Certificate** --- issued by Technext Limited at the end of the internship period.
59. **Coursera Flutter Development Course Completion Certificate** --- 5-module course completed between 28 December 2025 and 16 February 2026.
60. **Coursera per-module records** --- Module 1 (Introduction to Flutter & Dart), Module 2 (Exploring Dart), Module 3 (Working with Flutter), Module 4 (Advanced Flutter), Module 5 (Final Project).
61. **Self-authored cheat sheets** --- cheet code advance flutter.pdf, cheet code working with flutter.pdf, code sheet exploring dart lang.pdf.

## Appendix J --- Source Repository Reference

  -------------------------------------------------------------------------------------
  **Project**                         **Repository (illustrative)**
  ----------------------------------- -------------------------------------------------
  QuizTech                            github.com/rtrajon-dev/QuizTech-Technext-Intern

  EnergieBee Mobile App               ClientFlutterProjects/energiebeemobile/ (Technext
                                      internal)

  EnergieBee Backend                  backend/energybee-backend/ (Technext internal)

  CRIS / PTIQCS                       React Native Projects/cris-mobile-app/ (Technext
                                      internal)

  Flutter Mobile App Template         Flutter Projects/flutter-mobile-app-template/
                                      (Technext internal)

  BoilerplateFlutter                  BoilerplateFlutter/boilerplate_flutter/

  OueDyan Boilerplate                 OueDyan Boilerplate/flutter-mobile-app-template/

  Dart Practice                       Dart practice/ (5 sub-projects)

  React Native Roadmap                React Native Roadmap/ (TodoApp, DailyNotes)
  -------------------------------------------------------------------------------------

*Report prepared by: **Rajon Talukdar** (ID 213-134-004)*

*Department of Software Engineering, Metropolitan University*

*Submitted: April 2026*

*Internship period covered: September 2025 -- March 2026 (6 months) at Technext Limited*
