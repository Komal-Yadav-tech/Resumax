# 🚀 Resumax — 100% Free AI-Powered Resume Builder & Career Toolkit

> **Master Technical & Academic Project Documentation**
> *Single Source of Truth for System Architecture, Implementation Details, API Specifications, Database/Storage Design, Deployment, and BCA Final-Year Project Reporting.*

---

## 📑 Table of Contents

1. [Project Title](#1-project-title)
2. [Project Overview](#2-project-overview)
3. [Abstract](#3-abstract)
4. [Introduction](#4-introduction)
5. [Problem Statement](#5-problem-statement)
6. [Proposed Solution](#6-proposed-solution)
7. [Project Objectives](#7-project-objectives)
8. [Scope of the Project](#8-scope-of-the-project)
9. [Existing System and Its Limitations](#9-existing-system-and-its-limitations)
10. [Proposed System and Advantages](#10-proposed-system-and-advantages)
11. [Target Users](#11-target-users)
12. [Key Features and Functionalities](#12-key-features-and-functionalities)
13. [Detailed Module Description](#13-detailed-module-description)
14. [Functional Requirements](#14-functional-requirements)
15. [Non-Functional Requirements](#15-non-functional-requirements)
16. [Technology Stack](#16-technology-stack)
17. [Frontend Architecture](#17-frontend-architecture)
18. [Backend Architecture](#18-backend-architecture)
19. [Database Design and Schema](#19-database-design-and-schema)
20. [System Architecture](#20-system-architecture)
21. [Data Flow and Application Workflow](#21-data-flow-and-application-workflow)
22. [Use Case Description](#22-use-case-description)
23. [User Roles and Permissions](#23-user-roles-and-permissions)
24. [API Documentation](#24-api-documentation)
25. [Authentication and Security](#25-authentication-and-security)
26. [AI/ML Implementation](#26-aiml-implementation)
27. [Third-Party Integrations](#27-third-party-integrations)
28. [Folder and Project Structure](#28-folder-and-project-structure)
29. [Installation and Setup Guide](#29-installation-and-setup-guide)
30. [Environment Variables Configuration](#30-environment-variables-configuration)
31. [How to Run the Project](#31-how-to-run-the-project)
32. [Deployment Process](#32-deployment-process)
33. [Testing and Validation](#33-testing-and-validation)
34. [Limitations of the Project](#34-limitations-of-the-project)
35. [Future Enhancements](#35-future-enhancements)
36. [Expected Outcomes](#36-expected-outcomes)
37. [Conclusion](#37-conclusion)
38. [References and Resources](#38-references-and-resources)
39. [License](#39-license)

---

## 1. Project Title

**Resumax — 100% Free AI-Powered Resume Builder, ATS Strength Checker & Career Toolkit**

---

## 2. Project Overview

**Resumax** is a modern, web-only AI career platform designed to help job seekers transition from a blank page to a downloadable, ATS-optimized resume in one seamless session.

All features are **100% free with unlimited access for every user** — no paywalls, no subscriptions, and no hidden limitations.

Built as a responsive Single Page Web Application (SPA) with **React 18**, **Vite**, and **Vanilla CSS (CSS Custom Properties)** backed by a **Node.js + Express** API gateway and **Google Gemini AI (`gemini-1.5-flash`)**, Resumax unifies five core career workflows into a single cohesive platform:

1. **Guided Conversational Resume Builder & Multi-Resume Manager:** A 7-step interactive Q&A wizard with live split-screen preview, multi-resume versioning/duplication/renaming, drag-and-drop section reordering, custom sections, and a Design Studio toolbar.
2. **12 Live Resume Templates:** Five explicitly ATS-safe templates (`Classic`, `ATS Pro`, `ATS Simple`, `ATS Compact`, `Academic`) and seven modern/visual templates (`Modern`, `Minimal`, `TechStack`, `Corporate`, `Sidebar Pro`, `Timeline`, `Creative`).
3. **Multi-Format Document Export:** Client-side export to **PDF** (`html2pdf.js`), **Word DOCX** (`docx`), and **Plain Text** (`.txt`) gated by a pre-export Resume Quality Inspection modal.
4. **Hybrid ATS Strength Checker & External Resume Parser:** A 0–100 weighted ATS scoring engine (40% rule-based formatting + 60% AI/content evaluation), job description keyword-gap matcher, simulated plain-text extraction viewer, and external file upload/paste parser (`.pdf`, `.docx`, `.txt`).
5. **AI Career Advisor & Admin Control Center:** A resume-context-aware career coaching chat interface (`#advisor`), a 5-star session feedback system, and an administrative dashboard (`#admin` / `/admin`) for analytics, live website copy/announcement management, site-wide theme presets, and user directory inspection.

---

## 3. Abstract

In contemporary recruitment pipelines, Applicant Tracking Systems (ATS) filter out a majority of submitted resumes before human review due to non-standard formatting, missing role-specific keywords, and weak, passive achievement descriptions. Conversely, commercial online resume builders frequently restrict essential features—such as multiple templates, ATS diagnostics, or clean PDF/DOCX exports—behind recurring paywalls, while generic generative AI chat tools lack structured layout guarantees and ATS compliance auditing.

**Resumax** addresses these challenges by providing a completely free, web-based, full-stack career automation platform. The frontend is engineered using **React 18** and **Vite** with a custom CSS design token system supporting Light/Dark modes and dynamic theme presets. The backend is implemented using **Node.js** and **Express 5**, acting as a secure API gateway to the **Google Gemini API (`@google/generative-ai`)** while ensuring API keys remain isolated on the server. To ensure uninterrupted availability in offline or unconfigured development environments, every AI service, authentication flow, and career chat engine incorporates a deterministic local fallback mechanism.

Automated Node.js verification scripts included in the repository cover multi-resume state management, structured DOCX/TXT generation, weighted ATS compliance scoring, intent-aware career coaching continuity, and live administrative content/theme synchronization.

---

## 4. Introduction

A candidate's resume remains the primary gateway to employment opportunities, yet crafting an effective resume requires simultaneous mastery of three distinct disciplines: **persuasive technical writing**, **document typography and layout**, and **ATS keyword optimization**. Most applicants—especially university students, recent graduates, and career transitioners—struggle with blank-page syndrome, unclear achievement phrasing, and opaque automated rejection criteria.

Traditional word processors (such as Microsoft Word or Google Docs) offer total formatting freedom but provide zero guidance on content impact, action verbs, or ATS parseability. Meanwhile, modern SaaS resume platforms often lure users through the creation flow only to lock downloads behind paid tiers or inject watermarks.

**Resumax** eliminates both barriers by offering an end-to-end, zero-cost, browser-accessible toolkit. Users begin either by answering a structured 7-step conversational questionnaire or by uploading an existing `.pdf`, `.docx`, or `.txt` resume into the ATS Checker. Resumax transforms raw experience notes into quantifiable bullet points modeled on the **Google XYZ formula** (*Accomplished [X], as measured by [Y], by doing [Z]*), renders the output in real time across 12 customizable templates with active page-overflow monitoring, evaluates ATS compatibility against any pasted Job Description, and provides an interactive AI Career Advisor grounded in the candidate's active resume profile.

---

## 5. Problem Statement

Job seekers face four interconnected obstacles when preparing job applications:

1. **Difficulty Translating Experience into Impact Statements:** Candidates often write passive, duty-based descriptions (e.g., *"Responsible for building web pages"*) rather than metric-driven achievement bullets required by technical recruiters.
2. **Silent Rejection by Applicant Tracking Systems (ATS):** Complex multi-column layouts, embedded graphics, non-standard section headers, and missing domain keywords cause enterprise ATS parsers (such as Workday, Taleo, Greenhouse, and iCIMS) to misread or discard otherwise qualified resumes.
3. **Lack of Job-Specific Keyword Alignment:** Candidates submit generic resumes without systematically comparing their skills and phrasing against target job descriptions.
4. **Paywalls, Friction, and Fragmented Tooling:** Existing platforms fragment resume building, ATS checking, file format exporting (`.pdf`/`.docx`/`.txt`), and career coaching across separate paid products or enforce lengthy onboarding gates (phone verification, OTPs, subscription prompts).

---

## 6. Proposed Solution

Resumax resolves the above challenges through an integrated, modular web architecture:

- **Guided Conversational Builder (`QAStepForm` + `Builder`):** Replaces intimidating blank documents with a 7-step flow (Contact → Target Role → Work Experience → Education → Skills → Projects & Credentials → AI Review & Generation) paired with a live scaled preview.
- **Dual-Mode AI Content Engine (`server/geminiService.js` + `src/services/aiService.js`):** Calls Google Gemini (`gemini-1.5-flash`) via the Express backend to draft tailored summaries and Google XYZ bullet points, with an automatic built-in deterministic fallback engine if no API key or backend server is available.
- **Explicit ATS-Safe Template Catalog (`templateConstants.js`):** Clearly labels 5 single-column/scholarly templates as **ATS Safe** and 7 stylized layouts as **Not ATS Safe**, preventing accidental parser breakage.
- **Transparent Hybrid ATS Scoring (`atsService.js`):** Combines a 100-point rule-based formatting audit (40% weight) with a 100-point AI/heuristic content audit (60% weight), supplemented by a simulated plain-text extraction preview and category-by-category compliance checks.
- **In-Browser Multi-Format Export (`exportService.js`):** Generates crisp PDFs (`html2pdf.js`), editable Word documents (`docx`), and ATS-ready plain text (`.txt`) directly in the browser after a pre-download Quality Inspection check.
- **Context-Grounded AI Career Advisor (`careerChatEngine.js` + `ChatPanel.jsx`):** Reads the candidate's active draft (`targetJobTitle`, `skills`, `experience`) to offer bullet rewrites, employment-gap scripts, and STAR interview prep.
- **Zero-Friction Access & Live Admin CMS:** Eliminates paywalls, phone fields, and OTP delays while giving administrators a live control center (`AdminPanel.jsx`) for analytics, copy updates, announcement banners, and global theme presets.

---

## 7. Project Objectives

| Objective ID | Objective Description | Implementation Verification |
|---|---|---|
| **OBJ-01** | Enable candidates to go from a blank page to a downloadable resume in one session without paywalls or OTP friction. | Implemented in `Builder.jsx`, `QAStepForm.jsx`, `RegisterForm.jsx` |
| **OBJ-02** | Provide real-time multi-template visualization with full typographic, color, spacing, and section-order customization. | Implemented in `ResumePreview.jsx`, `ResumeCustomizerToolbar.jsx`, `ResumeCanvasWrapper.jsx`, 12 templates |
| **OBJ-03** | Prevent multi-page formatting accidents via live page-boundary and overflow detection. | Implemented via `ResizeObserver` in `ResumeCanvasWrapper.jsx` and 1-click fixes in `ResumePreview.jsx` |
| **OBJ-04** | Deliver transparent, actionable ATS scoring with external file upload and Job Description keyword-gap matching. | Implemented in `AtsChecker.jsx`, `atsService.js`, `resumeParserService.js` |
| **OBJ-05** | Offer a resume-aware AI Career Advisor chatbot with persistent session history and structured coaching modes. | Implemented in `CareerAdvisor.jsx`, `ChatPanel.jsx`, `careerChatEngine.js`, `chatService.js` |
| **OBJ-06** | Support client-side multi-format exports (PDF, DOCX, TXT) with pre-export validation and post-export feedback. | Implemented in `exportService.js`, `ExportQualityModal.jsx`, `FeedbackModal.jsx` |
| **OBJ-07** | Maintain strict server-side isolation of AI API keys and provide resilient offline/fallback execution. | Implemented in `server/server.js`, `server/geminiService.js`, `src/services/aiService.js`, `src/services/firebase.js` |
| **OBJ-08** | Provide an administrative portal for monitoring metrics and updating site content/themes without redeployment. | Implemented in `AdminPanel.jsx`, `SiteConfigContext.jsx`, `server/adminService.js` |

---

## 8. Scope of the Project

### In-Scope (Implemented in Codebase)
- Web-based responsive Single Page Application (Desktop, Tablet, Mobile breakpoints).
- Instant email/password registration, login, demo login, and password reset (Firebase Auth + `localStorage` dev fallback).
- 7-step Q&A Resume Builder with Multi-Resume Manager (create, switch, duplicate, rename, delete, versioning).
- 12 dynamic resume templates with live preview, custom HEX palette generator, 10 fonts, A4/US Letter sizes, margins, spacing, drag-and-drop section ordering, custom sections, and optional candidate photo/avatar.
- Client-side PDF, DOCX, and TXT export with pre-download quality inspection.
- ATS Strength Checker supporting both in-app drafts and external uploaded/pasted resumes (`.pdf`, `.docx`, `.txt`, `.md`).
- Full-page AI Career Advisor chatbot (`#advisor`) with starter prompts, markdown rendering, copy button, and `localStorage` chat history.
- Light/Dark theme toggle + 5 site-wide theme presets (`default`, `emerald`, `violet`, `sunset`, `ocean`).
- 5-star session feedback modal (`sessionStorage` once-per-session gating).
- Admin Control Center (`#admin` / `/admin`) with analytics overview, live content editor, theme switcher, and user directory.

### Explicitly Out of Scope (Project Boundaries Verified in `PRD.md` & `Memory.md`)
- Native mobile applications (Android/iOS/React Native) — web-only by design.
- Payment gateways, subscriptions, credit systems, or locked premium tiers — permanently excluded.
- Phone number fields, SMS OTP, or email verification delays during registration.
- Multi-language resume generation — currently English-only.
- Recruiter/employer multi-tenant hiring portals — focused on job seekers + single platform admin.

---

## 9. Existing System and Its Limitations

| Aspect | Traditional Word Processors (Word / Docs) | Commercial Freemium Resume Builders | Limitation Summary |
|---|---|---|---|
| **Cost & Access** | Free/licensed general tools | Freemium; exports/templates often locked behind paywalls | Financial barrier and export watermarks |
| **Formatting Effort** | Manual alignment, margins, and spacing adjustments | Fixed templates with limited structural overrides | High risk of broken layouts across edits |
| **ATS Compatibility** | No built-in ATS check; tables/columns often fail parsing | Opaque scores or paid-only ATS scans | Candidates cannot verify plain-text parseability |
| **AI Writing Support** | No structured Google XYZ resume coaching | Rate-limited or paid AI rewrites | Passive phrasing reduces recruiter impact |
| **Resilience** | Offline capable, no AI | Strictly cloud-dependent | Fails completely without external API connectivity |

---

## 10. Proposed System and Advantages

Resumax improves upon existing systems through the following architectural and functional advantages:

1. **Zero-Cost, Unlimited Access:** Every template, ATS evaluation, AI generation, chatbot query, and PDF/DOCX/TXT export is unlocked without subscriptions or usage caps.
2. **Real-Time Overflow & Print Fidelity:** `ResumeCanvasWrapper` uses a live `ResizeObserver` to measure exact A4 (`1122.5px` at 96 DPI) and US Letter (`1056px`) height boundaries, rendering a visual page-break line and offering 1-click `Compact Spacing`, `Narrow Margins`, and `Small Font` adjustments instead of silently shrinking text into unreadability.
3. **Hybrid ATS Transparency:** Displays the exact formatting breakdown (Headers `/35`, Contact `/30`, Template `/20`, Density `/15`), AI content scores (Action Verbs, Metrics, Keywords), missing vs. matched keyword pills, a simulated ATS plain-text extraction modal, and an ethical disclaimer.
4. **Resilient Dual-Mode Execution:** Automatically connects to Google Gemini AI and Firebase Authentication when configured, while seamlessly falling back to deterministic built-in engines and `localStorage` storage during local development or backend downtime.
5. **Privacy-Preserving Client-Side Exports:** PDF, DOCX, and plain-text files are compiled directly in the user's browser without uploading finished resume binaries to third-party document conversion servers.

---

## 11. Target Users

| User Persona | Primary Needs | How Resumax Serves Them |
|---|---|---|
| **College Students & Freshers** | First resume creation without prior job history; highlighting coursework & projects | `ATS Simple` & `Academic` templates, step-by-step Q&A wizard, starter skill chips |
| **Software Engineers & Tech Specialists** | Highlighting tech stack, GitHub/portfolio links, and measurable engineering metrics | `TechStack` & `ATS Pro` templates, Google XYZ bullet enhancement, JetBrains Mono / Inter fonts |
| **Experienced Professionals & Executives** | Condensing multi-year history cleanly onto 1 page; executive typography | `ATS Compact` & `Corporate` templates, Multi-Resume Manager, overflow alerts |
| **Career Switchers & Gap Candidates** | Reframing transferable skills and explaining employment gaps confidently | `AI Career Advisor` gap scripts, STAR interview simulator, JD keyword-gap matcher |
| **External Resume Reviewers** | Auditing an existing PDF/Word resume against a target job posting | External Resume upload/paste parser + Import-to-Builder workflow |
| **Platform Administrators** | Monitoring usage metrics and updating landing copy/themes live | Protected `/admin` (`#admin`) Control Center |

---

## 12. Key Features and Functionalities

### Implementation Status Legend
- **Implemented:** Fully built and active in the application runtime.
- **Partially Implemented:** Implemented in codebase with specific static/disconnected portions noted transparently.
- **Planned:** Documented in design/architecture specifications (`Architecture.md` / future roadmap) but not yet wired in active code.

### Core Implemented Features (Preserved & Expanded from Original Specification)

- **⚡ Conversational Resume Builder (Implemented):** Guided, 7-step Q&A flow (`StepIndicator` + `QAStepForm`) collecting contact info, target job title & experience level, work experience, education, skills, projects/certifications/languages, and AI review. Automatically rewrites raw answers into high-impact bullet points using power action verbs and the Google XYZ metrics formula via `/api/resume/generate` (with local fallback).
- **🎨 12 Free Resume Templates (Implemented):** Expanded from the original 3 layouts (`Classic`, `Modern`, `Minimal`) to 12 live-rendered templates with filterable full-screen/modal gallery (`TemplateGalleryModal`):
  - **ATS-Safe Templates (5):** `Classic`, `ATS Pro`, `ATS Simple`, `ATS Compact`, `Academic`.
  - **Modern & Visual Templates (7):** `Modern`, `Minimal`, `TechStack`, `Corporate`, `Sidebar Pro`, `Timeline`, `Creative`.
- **🎛️ Design Studio & Multi-Resume Manager (Implemented):**
  - Customize theme presets (8 colors) or any custom HEX palette (auto-generates harmonic `primaryDark`, `primaryLight`, `accent`, `border`), 10 font families, font scale, body/heading weights, line height, A4/US Letter paper sizes, margins, section spacing, single/two-column layout overrides, heading styles, divider lines, header alignment, icons visibility, and candidate photo/avatar upload.
  - Drag-and-drop section reordering, section show/hide toggles, custom section creation, and multi-resume CRUD (create, switch, duplicate, rename, delete, version tracking) in `resumeStorageService.js`.
- **📄 Multi-Format Instant Export (Implemented):**
  - **PDF (`.pdf`):** High-resolution client-side export powered by `html2pdf.js` (`scale: 2`, selectable text, clickable links, sanitized filenames).
  - **Word Document (`.docx`):** Editable structured Microsoft Word generation via `docx` supporting custom sections.
  - **Plain Text (`.txt`):** Clean ASCII layout formatted for online job portal paste fields.
  - **Pre-Export Quality Inspection Modal (`ExportQualityModal`):** Checks contact completeness, experience, education, skills count, and single-page fit before download.
- **🛡️ ATS Strength Checker & External Resume Parser (Implemented):**
  - Comprehensive 0–100 score combining rule-based layout checks (40%) and AI/heuristic content scoring (60%): action verb power, quantifiable metrics detection, and target job description keyword-gap analysis (with 3 quick JD presets).
  - External resume evaluation via drag-and-drop/browse file upload (`.pdf`, `.docx`, `.doc`, `.txt`, `.md`) or raw text paste, plus 1-click **Import into Resumax Builder** and a **Simulated ATS Plain-Text Extraction** viewer.
- **💬 AI Career Advisor Chatbot (Implemented on `#advisor` Page; Floating Widget Unmounted):**
  - 24/7 personalized coaching grounded in the candidate's active resume data (`targetJobTitle`, `skills`, `experience`). Helps explain employment gaps, rewrite difficult bullet points, and simulate role-tailored interview questions (STAR framework), with full-screen toggle, starter prompt chips, markdown formatting, copy-to-clipboard, and `localStorage` chat history.
  - *Note:* `FloatingChatWidget.jsx` is implemented as a component file but is currently not mounted in `App.jsx` (Partially Integrated).
- **🌓 Light / Dark Mode Toggle & Scroll Experience (Implemented):** Instant theme switching across all pages with system preference detection on first visit and `localStorage` persistence, scroll progress bar, scroll-to-top button, and `IntersectionObserver` scroll-reveal animations.
- **🔐 Immediate Authentication (Implemented):** Instant registration with full name, email, and password (no phone field, no OTP/verification delay), quick demo login (`demo@resumax.com`), and password reset powered by Firebase Authentication with `localStorage` development fallback.
- **⭐ Session Review & Feedback Popup (Implemented):** 5-star interactive rating modal (`FeedbackModal`) triggered once per session (`sessionStorage`) after resume export or ATS scan, persisted to `localStorage` and `POST /api/feedback`. *(Note: `FeedbackContext.jsx` reads `currentUser` instead of `user` from `useAuth()`, so reviews default to `'guest_user'` / `'anonymous'` unless aligned.)*
- **🛡️ Admin Control Center (Implemented with Partial Static Metrics):** Dedicated `#admin` / `/admin` portal behind `AdminLoginModal` featuring analytics cards, resume completion funnel, live website content/banner editor (`PUT /api/admin/content`), global theme preset switcher (`PUT /api/admin/theme`), and user directory (`GET /api/admin/users`). *(Note: The "Popular Template Selection" chart in `AdminPanel.jsx` currently displays static counts, and `recordEvent` is not yet triggered automatically from `Builder.jsx` or `RegisterForm.jsx`.)*

---

## 13. Detailed Module Description

| Module Name | Primary Files | Responsibilities & Key Functions | Status |
|---|---|---|---|
| **Welcome & Routing Shell** | `src/App.jsx`, `src/pages/WelcomeScreen.jsx`, `src/components/layout/Navbar.jsx` | 3-second animated splash screen (`WelcomeScreen`) with cursive heading and ambient orbs; hash-based SPA routing (`#welcome`, `#login`, `#register`, `#dashboard`, `#builder`, `#templates`, `#ats`, `#advisor`, `#admin`); responsive desktop/mobile navbar; dismissible top announcement banner. | Implemented |
| **Authentication Module** | `src/context/AuthContext.jsx`, `src/services/firebase.js`, `src/components/auth/LoginForm.jsx`, `RegisterForm.jsx` | Email/password signup and login, forgot-password modal, quick demo login (`demo@resumax.com` / `Password123!`), automatic switch between Firebase Auth and `localStorage` mock DB (`resumax_users_db`). | Implemented |
| **Dashboard & Feature Showcase** | `src/pages/Dashboard.jsx` | Functional Hero UI (`Create Professional Resumes with AI`), 4 clickable feature highlights, primary CTA (`Build Your Resume Now`), and 3 serial showcase sections with interactive mockups for Builder, ATS Checker, and AI Advisor. | Implemented |
| **Conversational Builder & Multi-Resume Storage** | `src/pages/Builder.jsx`, `src/components/builder/QAStepForm.jsx`, `StepIndicator.jsx`, `src/services/resumeStorageService.js` | 7-step form wizard with validation, multi-resume switcher (create, duplicate, rename, delete, version tracking), auto-sync to `localStorage`, and AI generation trigger. | Implemented |
| **Template & Canvas Engine** | `src/components/templates/*`, `ResumeCanvasWrapper.jsx`, `TemplateGalleryModal.jsx`, `TemplatePicker.jsx` | 12 React resume templates normalized via `normalizeResumeData`, live `ResizeObserver` page-overflow detection for A4/Letter, visual page-break line, searchable/filterable template gallery. | Implemented |
| **Design Studio Customizer** | `src/components/builder/ResumeCustomizerToolbar.jsx`, `src/components/templates/themeConstants.js` | Custom HEX palette generator (`generatePaletteFromHex`), 8 preset colors, 10 font families, body/heading weights, spacing, margins, heading/divider styles, header alignment, photo/avatar upload, drag-and-drop section reordering, custom sections. | Implemented |
| **AI Assistant Modal** | `src/components/builder/AiAssistantModal.jsx` | 5-tab optimization modal (Summary Generator, Bullet Optimizer, Grammar & Polish, Keywords, Template Match) with strict Before/After diff approval workflow. *(Uses client-side heuristic/template logic.)* | Implemented (Client-Side Rules) |
| **Multi-Format Export & Quality Gate** | `src/components/builder/ExportQualityModal.jsx`, `DownloadDropdown.jsx`, `src/services/exportService.js`, `pdfService.js`, `docxService.js`, `txtService.js` | Pre-export 5-point inspection checklist; client-side PDF (`html2pdf.js`), Word `.docx` (`docx` library), and ASCII `.txt` download with filename sanitization. | Implemented |
| **ATS Checker & Resume Parser** | `src/pages/AtsChecker.jsx`, `src/components/ats/ScoreCard.jsx`, `SuggestionsList.jsx`, `src/services/atsService.js`, `resumeParserService.js` | Weighted 0–100 scoring (`40%` format + `60%` content), 6-category compliance audit, simulated plain-text extraction modal, JD keyword matcher with presets, and `.pdf`/`.docx`/`.txt` external file parser + import-to-builder. | Implemented |
| **AI Career Advisor** | `src/pages/CareerAdvisor.jsx`, `src/components/chatbot/ChatPanel.jsx`, `ChatMessage.jsx`, `FloatingChatWidget.jsx`, `src/services/chatService.js`, `careerChatEngine.js` | Context-grounded career coaching, 4 starter prompt chips, intent-based fallback engine (Modes A–G), full-screen chat mode, markdown message formatter, and `localStorage` persistence. | Implemented (`FloatingChatWidget` unmounted) |
| **Theme & Animation System** | `src/context/ThemeContext.jsx`, `src/components/theme/ThemeToggle.jsx`, `src/hooks/useScrollAnimation.js`, `src/components/common/ScrollControls.jsx` | Light/dark toggle (`data-theme`), system `prefers-color-scheme` listener, 5 CSS theme presets (`data-theme-preset`), scroll progress bar, scroll-to-top FAB, and `IntersectionObserver` reveal physics. | Implemented |
| **Feedback & Review Module** | `src/context/FeedbackContext.jsx`, `src/components/feedback/FeedbackModal.jsx` | Once-per-session 5-star review popup after exports or ATS checks; dual save to `localStorage` and `POST /api/feedback`. | Implemented (Minor auth-prop mismatch) |
| **Backend AI & Admin Services** | `server/server.js`, `server/geminiService.js`, `server/adminService.js`, `server/adminStore.json`, `src/pages/AdminPanel.jsx`, `src/context/SiteConfigContext.jsx`, `AdminContext.jsx` | Express 5 REST API for Gemini AI (`gemini-1.5-flash`), feedback storage, admin authentication, analytics store, live content/banner CMS, and site-wide theme presets. | Implemented (Admin stats UI partly static) |

---

## 14. Functional Requirements

| Req ID | Requirement Name | Description |
|---|---|---|
| **FR-01** | Immediate User Registration & Login | Users must be able to register with Full Name, Email, and Password (minimum 6 characters) without OTP or phone verification, log in, use Quick Demo Login, and request password reset. |
| **FR-02** | Guided 7-Step Resume Creation | Users must be able to input contact details, target job title/level, multiple work experiences, education entries, skills, projects, certifications, and languages across a step-validated wizard. |
| **FR-03** | AI Resume Enhancement | Clicking "Generate Professional Resume" must produce a tailored Professional Summary and Google XYZ bullet points via `/api/resume/generate` or the local fallback engine. |
| **FR-04** | Multi-Template Switching & Live Preview | Users must be able to switch among 12 resume templates with instant live preview and zero data loss across template changes. |
| **FR-05** | Design & Section Customization | Users must be able to customize colors (presets + HEX), fonts, sizes, weights, margins, spacing, A4/Letter dimensions, heading/divider styles, photo, section visibility, section order (drag/arrows), and custom sections. |
| **FR-06** | Multi-Resume Management | Users must be able to create, switch, duplicate, rename, and manage multiple versioned resumes in local storage. |
| **FR-07** | Multi-Format Export & Quality Check | Users must be able to run a pre-export quality check and download resumes in `.pdf`, `.docx`, or `.txt` formats. |
| **FR-08** | ATS Strength & Keyword Analysis | Users must be able to evaluate in-app drafts or uploaded/pasted external resumes against optional Job Descriptions to receive a 0–100 score, compliance audit, plain-text extraction preview, and keyword gap recommendations. |
| **FR-09** | Context-Aware AI Career Chatbot | Users must be able to chat with an AI Career Advisor preloaded with their active resume context, use starter prompts, view formatted replies, copy responses, and persist/clear chat history. |
| **FR-10** | Site-Wide Theme & Accessibility Toggle | Users must be able to toggle Light/Dark mode on any page with system preference fallback and persistent selection. |
| **FR-11** | Session Feedback Collection | Users must be prompted at most once per session after export or ATS evaluation to submit a 1–5 star rating and optional comment. |
| **FR-12** | Administrative CMS & Analytics | Administrators must be able to authenticate at `#admin`/`/admin`, view platform stats and user directory, and update website copy, announcement banners, and global theme presets live. |

---

## 15. Non-Functional Requirements

| Category | Requirement & Verification in Codebase |
|---|---|
| **Usability & Responsiveness** | Responsive layout across desktop (`>= 769px`), tablet (`<= 768px`), and mobile (`<= 480px`) breakpoints in `src/index.css`; mobile form/preview toggle in `Builder.jsx`; collapsible mobile nav drawer in `Navbar.jsx`. |
| **Availability & Fault Tolerance** | Graceful degradation: if `GEMINI_API_KEY` is absent or the Express backend is unreachable, `aiService.js` and `careerChatEngine.js` provide immediate local fallback responses; if Firebase env vars are absent, `firebase.js` uses `localStorage` auth; if `/api/admin/*` is unreachable, `SiteConfigContext` uses `DEFAULT_SITE_CONTENT` and cached `localStorage`. |
| **Performance** | Vite bundler for fast HMR and tree-shaken production builds; dynamic lazy import of `html2pdf.js` on export (`pdfService.js`); `IntersectionObserver` for viewport-triggered CSS animations (`useScrollAnimation.js`). |
| **Security & Key Isolation** | `GEMINI_API_KEY` is loaded strictly on the Node.js server (`dotenv` in `server/server.js` and `server/geminiService.js`), never bundled in `VITE_*` client variables. `vercel.json` enforces `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, and `X-XSS-Protection: 1; mode=block`. |
| **Maintainability** | Modular separation across `pages/`, `components/`, `context/`, `services/`, and `server/`; centralized resume normalization (`normalizeResumeData`) and template registry (`TEMPLATES`). |
| **Browser & Print Compatibility** | Print-isolated A4 (`297mm`) and US Letter (`279.4mm`) resume sheets (`ResumeCanvasWrapper.jsx`) preserve exact candidate document colors regardless of the user's Light/Dark UI theme. |

---

## 16. Technology Stack

| Layer | Technology | Version (from `package.json`) | Purpose |
|---|---|---|---|
| **Frontend Framework** | React + ReactDOM | `^18.3.1` | Component-based Single Page Web Application |
| **Build Tool & Dev Server** | Vite + `@vitejs/plugin-react` | `^5.4.3` / `^4.3.1` | Fast ES module bundling and `/api` dev proxy to port `5000` |
| **Styling & Typography** | Vanilla CSS + CSS Custom Properties + Google Fonts | — | Light/Dark theme tokens, 5 admin theme presets, `Inter`, `Plus Jakarta Sans`, `Dancing Script`, `Caveat`, `Pacifico` |
| **Icons** | `lucide-react` | `^0.441.0` | Crisp SVG UI iconography across all pages and modals |
| **PDF Export** | `html2pdf.js` | `^0.14.0` | Client-side high-resolution A4 / US Letter PDF generation |
| **Word Export** | `docx` | `^9.7.1` | Client-side `.docx` Word document generation with headings, bullets, and custom sections |
| **Backend Runtime & Server** | Node.js + Express | `^5.2.1` | Private REST API gateway for AI calls, feedback, and admin CMS |
| **Middleware & Config** | `cors` + `dotenv` | `^2.8.6` / `^17.4.2` | Cross-origin resource sharing and `.env` environment loading |
| **AI Provider SDK** | `@google/generative-ai` | `^0.24.1` | Google Gemini (`gemini-1.5-flash`) integration for resume generation, ATS scoring, and career chat |
| **Authentication** | Firebase (`firebase/auth`) + LocalStorage fallback | `^10.13.2` | Email/password auth, session listener, password reset |
| **Persistence** | Browser `localStorage`/`sessionStorage` + Server JSON (`adminStore.json`) + In-memory array | — | Client-side resume/chat/theme storage; server-side admin CMS/analytics storage; in-memory feedback list |
| **Hosting Config** | Vercel (`vercel.json`) | Config v2 | SPA rewrites and HTTP security headers |

---

## 17. Frontend Architecture

The frontend is an ES-module React 18 application rooted at `src/main.jsx`.

### Provider Hierarchy (`src/main.jsx`)
Global state is composed through five nested React Context providers:
1. `SiteConfigProvider` — Loads live copy, announcement banner, and global theme preset from `/api/admin/content` and `/api/admin/theme` (with `localStorage` cache and `DEFAULT_SITE_CONTENT` fallback).
2. `ThemeProvider` — Manages Light/Dark mode (`data-theme="light" | "dark"`), system `prefers-color-scheme` detection, and `data-theme-preset`.
3. `AuthProvider` — Subscribes to `authService.onAuthStateChanged` and exposes `user`, `loading`, `authError`, `isFirebaseConfigured`, `login`, `register`, `logout`, and `resetPassword`.
4. `AdminProvider` — Manages admin session state (`resumax_admin_session`), `loginAdmin`, `logoutAdmin`, `fetchStats`, and `fetchUsers`.
5. `FeedbackProvider` — Controls the once-per-session `FeedbackModal` (`triggerFeedback`, `dismissFeedback`, `submitFeedback`).

### Routing & Navigation (`src/App.jsx`)
Resumax uses lightweight state- and hash-based SPA routing without `react-router-dom`:
- **Valid Hash Routes:** `welcome`, `login`, `register`, `dashboard`, `builder`, `ats`, `advisor`, `templates`, `admin`.
- **Direct Admin Access:** Accessing `#admin`, `/admin`, or `/admin/*` opens `AdminPanel` directly.
- **Auth Guard Behavior:** Unauthenticated users attempting to access `#dashboard` are redirected to `#login`. Tools (`#builder`, `#templates`, `#ats`, `#advisor`) remain accessible directly via hash navigation, while authenticated users visiting `#login` or `#register` are redirected to `#dashboard`.
- **Welcome Splash Behavior:** Initial loads without a specific tool hash render `WelcomeScreen`, which auto-transitions after `3000ms` (+ `650ms` fade) to `#dashboard` (if signed in) or `#login` (if signed out).

### Template Rendering Pipeline
All 12 templates wrap their markup inside `ResumeCanvasWrapper.jsx`, which injects dynamic CSS variables (`--theme-primary`, `--user-base-font-scale`, `--user-section-gap`, `--user-line-height`, `--user-body-weight`, `--user-heading-weight`, `--user-header-align`) and monitors page height via `ResizeObserver` to detect A4/Letter overflow in real time.

---

## 18. Backend Architecture

The backend (`server/server.js`) is a **Node.js + Express 5** application using ES modules (`"type": "module"` in `package.json`).

### Core Responsibilities
- **Middleware:** Configures `cors()` and `express.json({ limit: '10mb' })`.
- **Static & SPA Serving:** Serves built frontend assets from `../dist` via `express.static` and provides a `GET` catch-all fallback to `dist/index.html` for non-`/api` paths.
- **AI Gateway (`server/geminiService.js`):** Initializes `GoogleGenerativeAI` with `process.env.GEMINI_API_KEY` targeting the `gemini-1.5-flash` model. Exposes three async functions:
  - `generateResumeWithAI(answers)`
  - `analyzeAtsWithAI(resumeData, jobDescription)`
  - `chatWithCareerAI(message, resumeContext, chatHistory)`
  Each function catches SDK/network failures or unconfigured API keys and degrades gracefully to a built-in deterministic engine.
- **Admin Store Service (`server/adminService.js`):** Reads and writes JSON configuration, analytics counters, theme settings, credentials, and user records from `server/adminStore.json`.
- **Feedback Storage:** Stores submitted user ratings and comments in the server-side in-memory array `FEEDBACK_STORE`.
- **Direct Execution Guard:** Starts `app.listen(PORT)` only when `server/server.js` is executed directly, allowing test suites (`test_ai_phase6.js`, `test_export_feedback.js`, `test_responsive_admin_landing.js`) to import `app` cleanly and bind ephemeral test ports.

---

## 19. Database Design and Schema

> **Verification Note (Actual Persistence vs. Initial `Architecture.md`):**
> Although the early planning document `Architecture.md` proposed Firebase Firestore or Supabase PostgreSQL collections (`users`, `resumes`, `atsReports`, `chats`), **no external SQL or NoSQL database is currently connected in the source code**. Instead, Resumax uses a **hybrid JSON-file + Browser Storage + In-Memory persistence model** documented below directly from the source code.

### 19.1 Server-Side Persistence (`server/adminStore.json` & In-Memory)

1. **`server/adminStore.json` (Persistent JSON File Store):**
   - `adminCredentials`: `{ email, password, name, role }`
   - `analytics`: `{ totalResumesCreated, totalResumesCompleted, totalRegisteredUsers, resumesToday, resumesThisWeek, resumesThisMonth, popularTemplates: { classic, ats-pro, modern, minimal, other }, lastUpdated }`
   - `content`: `{ hero: { welcomeHeading, welcomeTagline, badgeText, dashboardHeading, dashboardSubtext }, features: { builderTitle, builderDesc, atsTitle, atsDesc, advisorTitle, advisorDesc }, announcementBanner: { enabled, text, linkText, linkTarget }, pricing: { title, subtitle, highlightBadge, features[] }, footer: { copyrightText, companyTagline } }`
   - `theme`: `{ defaultMode, preset, accentColor, radius }`
   - `users[]`: `[{ uid, email, displayName, role, resumesCount, createdAt }]`

2. **`FEEDBACK_STORE` (`server/server.js` In-Memory Array):**
   - `[{ id, rating, comment, userId, userEmail, source, timestamp }]` *(Resets when the Node.js server restarts.)*

### 19.2 Client-Side Browser Storage (`localStorage` & `sessionStorage`)

| Storage Key | Storage Type | Managed By | Schema / Purpose |
|---|---|---|---|
| `resumax_resumes_list` | `localStorage` | `resumeStorageService.js` | Array of resume objects: `{ id, title, templateId, answers, customizations, createdAt, updatedAt, version }` |
| `resumax_active_resume_id` | `localStorage` | `resumeStorageService.js` | String ID of currently selected resume in Builder |
| `resumax_builder_draft` | `localStorage` | `Builder.jsx` / `resumeStorageService.js` | Legacy/compatibility JSON mirror of active resume `answers` (read by `AtsChecker.jsx` & `CareerAdvisor.jsx`) |
| `resumax_builder_customizations` | `localStorage` | `Builder.jsx` / `resumeStorageService.js` | JSON mirror of active resume `customizations` |
| `resumax_selected_template` | `localStorage` | `Builder.jsx` / `AtsChecker.jsx` | Active template ID string (e.g., `'classic'`, `'ats-pro'`) |
| `resumax_users_db` | `localStorage` | `firebase.js` | Mock user directory when Firebase is unconfigured: `[{ uid, email, password, displayName, createdAt }]` |
| `resumax_current_user` | `localStorage` | `firebase.js` | Active mock auth session `{ uid, email, displayName }` |
| `resumax_admin_session` | `localStorage` | `AdminContext.jsx` | Active admin session `{ uid, email, displayName, role, token }` |
| `resumax_chat_history` | `localStorage` | `chatService.js` | Array of chat messages `[{ id, role, content, timestamp }]` |
| `resumax_reviews` | `localStorage` | `FeedbackContext.jsx` | Array of submitted reviews `[{ id, rating, comment, userId, userEmail, source, timestamp }]` |
| `resumax_theme` | `localStorage` | `ThemeContext.jsx` | `'light'` or `'dark'` |
| `resumax_theme_manual` | `localStorage` | `ThemeContext.jsx` | `'true'` flag once user manually overrides system theme |
| `resumax_site_content` | `localStorage` | `SiteConfigContext.jsx` | Cached copy of `/api/admin/content` |
| `resumax_admin_theme` | `localStorage` | `SiteConfigContext.jsx` | Cached copy of `/api/admin/theme` |
| `resumax_feedback_shown` | `sessionStorage` | `FeedbackContext.jsx` | `'true'` flag preventing more than one feedback popup per browser session |

### 19.3 Entity Relationship Diagram (ER Diagram)

```mermaid
erDiagram
    USER_ACCOUNT {
        string uid PK
        string email
        string displayName
        string role
        int resumesCount
        string createdAt
    }

    RESUME_DOCUMENT {
        string id PK
        string title
        string templateId
        int version
        json answers
        json customizations
        string createdAt
        string updatedAt
    }

    CHAT_MESSAGE {
        string id PK
        string role
        string content
        string timestamp
    }

    FEEDBACK_REVIEW {
        string id PK
        int rating
        string comment
        string userId FK
        string userEmail
        string source
        string timestamp
    }

    SITE_CONFIG {
        json hero
        json features
        json announcementBanner
        json pricing
        json footer
        json theme
    }

    PLATFORM_ANALYTICS {
        int totalResumesCreated
        int totalResumesCompleted
        int totalRegisteredUsers
        int resumesToday
        int resumesThisWeek
        int resumesThisMonth
        json popularTemplates
        string lastUpdated
    }

    USER_ACCOUNT ||--o{ RESUME_DOCUMENT : "owns in browser localStorage"
    USER_ACCOUNT ||--o{ CHAT_MESSAGE : "converses with context"
    USER_ACCOUNT ||--o{ FEEDBACK_REVIEW : "submits rating"
    RESUME_DOCUMENT ||--o{ CHAT_MESSAGE : "provides context to"
    SITE_CONFIG ||--|| PLATFORM_ANALYTICS : "stored alongside in adminStore.json"
```

---

## 20. System Architecture

Resumax follows a **Client-Server Decoupled Web Architecture** with automatic client-side fallbacks. In development, Vite (`localhost:5173`) proxies `/api/*` requests to Express (`localhost:5000`). In unified Node hosting, Express serves both `/api/*` and the compiled Vite `dist/` bundle.

```mermaid
flowchart TD
    User["Job Seeker / Admin (Web Browser)"] --> UI["React 18 SPA (Vite + Vanilla CSS)"]

    subgraph Frontend["Client-Side Browser Layer"]
        UI --> Contexts["React Contexts (Auth, Theme, SiteConfig, Admin, Feedback)"]
        UI --> BuilderMod["Builder + Design Studio + 12 Templates"]
        UI --> AtsMod["ATS Checker + External File Parser"]
        UI --> ChatMod["AI Career Advisor ChatPanel"]
        UI --> ExportMod["Client-Side Exporters (html2pdf.js, docx, TXT)"]
        Contexts --> LocalDB["Browser Storage (localStorage & sessionStorage)"]
        BuilderMod --> LocalDB
        ChatMod --> LocalDB
    end

    Contexts -->|"Firebase SDK (if configured)"| Firebase["Firebase Authentication"]
    Contexts -->|"Fallback if unconfigured"| LocalDB

    UI -->|"HTTP JSON (/api/* via Vite Proxy or Direct)"| ExpressAPI["Node.js + Express 5 Backend Server (server.js)"]

    subgraph Backend["Backend Server Layer"]
        ExpressAPI --> GeminiSvc["Gemini Service (geminiService.js)"]
        ExpressAPI --> AdminSvc["Admin Service (adminService.js)"]
        ExpressAPI --> FeedbackMem["In-Memory FEEDBACK_STORE"]
        AdminSvc --> AdminJSON["server/adminStore.json"]
    end

    GeminiSvc -->|"HTTPS API (@google/generative-ai)"| GeminiCloud["Google Gemini 1.5 Flash API"]
    GeminiSvc -->|"Fallback Engine if no API key/error"| LocalEngine["Deterministic Resume / ATS / Chat Fallback"]
```

---

## 21. Data Flow and Application Workflow

### 21.1 Data Flow Diagram (DFD)

```mermaid
flowchart LR
    Candidate["Candidate"] -->|"1. Q&A Input / Uploaded File (PDF, DOCX, TXT)"| AppUI["Resumax Frontend UI"]
    AppUI -->|"2. Save Draft & Customizations"| BrowserStore["localStorage (resumax_resumes_list)"]
    AppUI -->|"3. POST /api/resume/generate, /api/ats/check, /api/chatbot/message"| ExpressGW["Express API Gateway"]
    ExpressGW -->|"4. Prompt + Resume Context"| Gemini["Google Gemini API (or Fallback Engine)"]
    Gemini -->|"5. Summary, XYZ Bullets, Keyword Gaps, Advice"| ExpressGW
    ExpressGW -->|"6. Structured JSON Response"| AppUI
    AppUI -->|"7. Render Template & Quality Check"| Exporter["Client Exporter (PDF / DOCX / TXT)"]
    Exporter -->|"8. Download File"| Candidate
    AppUI -->|"9. POST /api/feedback (5-Star Rating)"| ExpressGW
    Admin["Administrator"] -->|"10. Login & Update Content/Theme"| ExpressGW
    ExpressGW <-->|"11. Read/Write Config & Stats"| AdminStore["adminStore.json"]
```

### 21.2 End-to-End Application Workflow Diagram

```mermaid
flowchart TD
    Start(["Open Resumax Web App"]) --> DirectCheck{"Direct URL / Hash?"}
    DirectCheck -->|"#admin or /admin"| AdminGate["AdminLoginModal -> AdminPanel"]
    DirectCheck -->|"#builder / #ats / #advisor / #templates"| TargetPage["Open Requested Tool Directly"]
    DirectCheck -->|"Default Load"| Welcome["WelcomeScreen (3s Splash + Logo)"]

    Welcome --> AuthCheck{"User Authenticated?"}
    AuthCheck -->|"Yes"| Dash["Dashboard (Hero UI & 3 Feature Showcases)"]
    AuthCheck -->|"No"| AuthPage["Login / Register (Instant, No OTP)"]
    AuthPage -->|"Success / Demo Login"| Dash

    Dash --> Choice{"Select Workflow"}
    Choice -->|"Build Resume"| BuilderFlow["7-Step Q&A Wizard + Live Split Preview"]
    BuilderFlow --> AIGen["Click Generate -> Gemini AI / Fallback Rewrite"]
    AIGen --> Customize["Design Studio + 12 Templates + Overflow Check"]
    Customize --> QualityGate["ExportQualityModal Verification"]
    QualityGate --> Download["Download PDF / DOCX / TXT"]
    Download --> Feedback["5-Star FeedbackModal (Once per Session)"]

    Choice -->|"Check ATS Score"| AtsFlow["Paste JD + Choose Draft or Upload PDF/DOCX/TXT"]
    AtsFlow --> AtsScore["Weighted 0-100 Score + Compliance Audit + Plain Text Preview"]
    AtsScore --> Feedback

    Choice -->|"Career Coaching"| AdvisorFlow["AI Career Advisor Chat (Grounded in Active Resume)"]
```

---

## 22. Use Case Description

### Use Case Diagram

```mermaid
flowchart LR
    Guest(["Guest / Unauthenticated User"])
    User(["Authenticated User"])
    Admin(["System Administrator"])

    subgraph ResumaxSystem["Resumax Web Platform"]
        UC1["UC1: Register / Login / Demo Login / Reset Password"]
        UC2["UC2: Build Resume via 7-Step Q&A & AI Generation"]
        UC3["UC3: Manage Multiple Resumes & Customize Design"]
        UC4["UC4: Switch Among 12 Resume Templates"]
        UC5["UC5: Export Resume (PDF, DOCX, TXT)"]
        UC6["UC6: Run ATS Check & Upload External Resume"]
        UC7["UC7: Chat with AI Career Advisor"]
        UC8["UC8: Toggle Light / Dark Theme"]
        UC9["UC9: Submit 5-Star Feedback"]
        UC10["UC10: View Analytics & User Directory"]
        UC11["UC11: Edit Live Content, Banner & Global Theme Preset"]
    end

    Guest --> UC1
    Guest --> UC2
    Guest --> UC4
    Guest --> UC6
    Guest --> UC8

    User --> UC1
    User --> UC2
    User --> UC3
    User --> UC4
    User --> UC5
    User --> UC6
    User --> UC7
    User --> UC8
    User --> UC9

    Admin --> UC10
    Admin --> UC11
```

### Use Case Specifications

| Use Case ID | Actor | Precondition | Main Flow Summary |
|---|---|---|---|
| **UC1** | Guest / User | None | User registers with name, email, password (no OTP) or clicks Quick Demo Login; session persists via Firebase or `localStorage`. |
| **UC2** | User / Guest | Builder open (`#builder`) | User completes 7 steps, triggers `/api/resume/generate`, and views AI summary + Google XYZ bullets in live preview. |
| **UC3** | User / Guest | Active resume in `localStorage` | User creates/duplicates/renames resumes, drags sections, adds custom sections, or edits fonts/colors/margins. |
| **UC5** | User / Guest | Resume ready in Preview | User clicks Download → passes `ExportQualityModal` inspection → downloads `.pdf`, `.docx`, or `.txt`. |
| **UC6** | User / Guest | ATS Checker open (`#ats`) | User selects draft or uploads/pastes external resume + pastes JD → receives 0–100 score, missing keywords, and plain-text extraction. |
| **UC7** | User / Guest | Career Advisor open (`#advisor`) | User sends question or starter prompt → receives response from Gemini or `careerChatEngine` grounded in `resumax_builder_draft`. |
| **UC10–UC11** | Administrator | Accesses `#admin` or `/admin` and signs in | Admin views stats/users and publishes live content, announcement banner, or global color presets to `adminStore.json`. |

---

## 23. User Roles and Permissions

| Role | Access Path & Auth Mechanism | Allowed Actions (Verified in `App.jsx`, `Navbar.jsx`, `AdminPanel.jsx`) | Restrictions |
|---|---|---|---|
| **Unauthenticated Visitor** | Default entry; direct hash access (`#builder`, `#ats`, `#advisor`, `#templates`) | View Welcome Screen, Login/Register, use Builder, Template Gallery, ATS Checker, Career Advisor, and Light/Dark Toggle. | Accessing `#dashboard` redirects to `#login`; `Navbar` hides center dashboard/tool links until signed in; `FloatingChatWidget` (if mounted) requires `user`. |
| **Authenticated Standard User** | Firebase Auth or `localStorage` user (`role: 'user'`) | Full access to `#dashboard`, `#builder`, `#templates`, `#ats`, `#advisor`, multi-resume CRUD, exports, and feedback submission. | Cannot access `#admin` without admin credentials; no admin link is shown in `Navbar`. |
| **Administrator** | `#admin` or `/admin` + `AdminLoginModal` (`POST /api/admin/login`, `role: 'admin'`) | Access Admin Control Center: view analytics, user directory, publish live content/banners (`PUT /api/admin/content`), and change site-wide theme presets (`PUT /api/admin/theme`). | Admin session stored separately in `resumax_admin_session`. |

---

## 24. API Documentation

Base URL (local development via Vite proxy): `http://localhost:5173/api` → proxied to `http://localhost:5000/api`.

### Endpoint Summary Table

| Method | Endpoint | Purpose | Request Body / Params | Response (Success) |
|---|---|---|---|---|
| `GET` | `/api/health` | Backend health & Gemini configuration status | None | `200 OK`: `{ status, service, timestamp, aiConfigured }` |
| `POST` | `/api/resume/generate` | Generate AI summary & Google XYZ experience bullets | `{ fullName, targetJobTitle, experience[], education[], skills[] }` | `200 OK`: `{ summary, experience[], skills[], generatedAt, provider }` |
| `POST` | `/api/ats/check` | AI/fallback ATS content & JD keyword gap evaluation | `{ resumeData, jobDescription }` | `200 OK`: `{ targetKeywords[], matchedKeywords[], missingKeywords[], bulletStrength, actionVerbsScore, quantifiableMetricsScore, keywordMatchScore }` |
| `POST` | `/api/chatbot/message` | Context-aware AI Career Advisor reply | `{ message, resumeContext, chatHistory[] }` | `200 OK`: `{ reply, timestamp }` |
| `POST` | `/api/feedback` | Submit 1–5 star review & optional comment | `{ rating (1-5), comment, userId, userEmail, source, timestamp }` | `201 Created`: `{ success: true, message, review }` |
| `GET` | `/api/feedback` | Retrieve all in-memory reviews | None | `200 OK`: `{ total, reviews[] }` |
| `POST` | `/api/admin/login` | Authenticate administrator against `adminStore.json` | `{ email, password }` | `200 OK`: `{ success: true, user: { uid, email, displayName, role, token } }` (`401` on invalid credentials) |
| `GET` | `/api/admin/stats` | Retrieve analytics, feedback summary, & user count | None | `200 OK`: `{ analytics, feedback: { total, averageRating }, registeredUsersCount }` |
| `POST` | `/api/admin/event` | Record analytics event (`resume_created`, `resume_completed`, `user_registered`) | `{ eventType, details }` | `200 OK`: `{ success: true, analytics }` |
| `GET` | `/api/admin/content` | Fetch live website copy, features, banner, pricing, footer | None | `200 OK`: `store.content` JSON object |
| `PUT` | `/api/admin/content` | Update live website content in `adminStore.json` | Partial/full `content` object (`hero`, `features`, `announcementBanner`, `pricing`, `footer`) | `200 OK`: `{ success: true, message, content }` |
| `GET` | `/api/admin/theme` | Fetch global theme preset & default mode | None | `200 OK`: `{ defaultMode, preset, accentColor, radius }` |
| `PUT` | `/api/admin/theme` | Update global theme preset & default mode in `adminStore.json` | `{ defaultMode, preset, accentColor, radius }` | `200 OK`: `{ success: true, message, theme }` |
| `GET` | `/api/admin/users` | Fetch registered users directory from `adminStore.json` | None | `200 OK`: `{ total, users[] }` |

---

## 25. Authentication and Security

### Authentication Flow (`src/services/firebase.js` & `src/context/AuthContext.jsx`)
- **Live Firebase Mode:** Activated when `VITE_FIREBASE_API_KEY` (not `'YOUR_FIREBASE_API_KEY'`) and `VITE_FIREBASE_PROJECT_ID` are set. Uses `createUserWithEmailAndPassword`, `updateProfile`, `signInWithEmailAndPassword`, `signOut`, `sendPasswordResetEmail`, and `onAuthStateChanged`.
- **Local Development Fallback Mode:** Automatically engages when Firebase env vars are absent. Persists mock accounts in `localStorage` (`resumax_users_db`) and auto-seeds a default demo user:
  - **Demo Email:** `demo@resumax.com`
  - **Demo Password:** `Password123!`
  - *(Note: On initial load in local fallback mode when `resumax_current_user` is empty, `onAuthStateChanged` automatically signs in `DEFAULT_DEMO_USER` so evaluators can explore immediately.)*

### Admin Authentication (`AdminContext.jsx` & `server/server.js`)
- Validates credentials against `server/adminStore.json` (`DEFAULT_STORE` credentials: `admin@resumax.com` / `admin123`), with an offline fallback in `AdminContext.jsx` for local testing.
- *Security Advisory for Production Deployment:* Change default admin credentials before public deployment and add token-verification middleware to `/api/admin/*` routes (see [Limitations](#34-limitations-of-the-project)).

### Platform Security Measures
1. **API Key Isolation:** `GEMINI_API_KEY` is read exclusively by Node.js (`server/geminiService.js`) and never exposed to client bundles.
2. **HTTP Security Headers (`vercel.json`):** Enforces `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, and `X-XSS-Protection: 1; mode=block`.
3. **Payload Size Bound:** Express JSON parser caps request payloads at `10mb`.
4. **Sanitized Export Filenames:** `sanitizeResumeFilename` strips non-alphanumeric characters before saving `.pdf`/`.docx`/`.txt` files.

---

## 26. AI/ML Implementation

Resumax integrates **Google Gemini 1.5 Flash** (`@google/generative-ai`) with structured prompt engineering and a multi-layer local fallback architecture:

1. **AI Resume Generator (`generateResumeWithAI`):**
   - **Prompt Strategy:** Instructs Gemini as an *"elite executive resume writer and ATS specialist"* to output strict JSON containing a 2-sentence Professional Summary and rewritten work experience bullets using power verbs and the **Google XYZ formula** (`Accomplished [X], as measured by [Y], by doing [Z]`).
   - **Fallback (`Built-in Engine`):** Generates a role-and-skills-grounded summary and rewrites bullets missing power verbs using structured templates.

2. **AI ATS Evaluator (`analyzeAtsWithAI` + `evaluateResumeAtsStrength`):**
   - **Hybrid Formula:** `overallScore = Math.round((formattingScore * 0.40) + (contentScore * 0.60))`, where `contentScore = (actionVerbsScore * 0.35) + (quantifiableMetricsScore * 0.35) + (keywordMatchScore * 0.30)`.
   - **Gemini Mode:** When `model` is initialized and `jobDescription.trim().length > 20`, prompts Gemini for `targetKeywords`, `matchedKeywords`, `missingKeywords`, `bulletStrength`, `actionVerbsScore`, `quantifiableMetricsScore`, and `keywordMatchScore`.
   - **Fallback Engine:** Scans 26+ industry keywords + capitalized JD terms via regex, scores 29 strong action verbs vs. 8 weak passive phrases, and detects numeric/percentage/currency metrics.

3. **AI Career Advisor (`chatWithCareerAI` + `src/services/careerChatEngine.js`):**
   - **System Instruction (`CHATBOT_SYSTEM_INSTRUCTION`):** Uses `temperature: 0.2`, `maxOutputTokens: 1000`, last 8 messages of history, and active candidate profile context. Enforces 7 intent modes (**Mode A:** Resume Line Writing/Rewriting, **Mode B:** Summary/Objective, **Mode C:** ATS Advice, **Mode D:** Explanations, **Mode E:** General Factual Questions, **Mode F:** Follow-up Continuity, **Mode G:** Experience Summary) without hallucinating unearned credentials.
   - **Local Fallback Engine (`processCareerChatMessage`):** Evaluates user queries through a 10-stage priority pipeline (general factual/math → follow-up option shortening → broad claim correction → hackathon rewrites → experience lookup → ATS explanations → domain skills → bullet rewriting → gap/interview STAR coaching → contextual fallback).

4. **Builder AI Assistant Modal (`AiAssistantModal.jsx`):**
   - Provides 5 interactive tabs (Summary Generator, Bullet Optimizer, Grammar & Polish, Keywords, Template Match) with a mandatory Before/After diff review before mutating resume state. Currently executes deterministic client-side rules/templates.

---

## 27. Third-Party Integrations

| Integration / Package | Purpose | Configuration / Usage |
|---|---|---|
| **Google Gemini API (`@google/generative-ai`)** | Generative AI for resume writing, ATS JD analysis, and career chat | Server-side via `GEMINI_API_KEY` (`gemini-1.5-flash`) |
| **Firebase Authentication (`firebase`)** | Managed user authentication and password reset emails | Client-side via `VITE_FIREBASE_*` environment variables |
| **html2pdf.js** | Renders DOM resume sheet to multi-page/single-page PDF | Dynamic import in `src/services/pdfService.js` (`scale: 2`, `letterRendering: true`) |
| **docx** | Generates OOXML Word documents (`.docx`) | `Document`, `Packer`, `Paragraph`, `TextRun` in `src/services/docxService.js` |
| **Lucide React (`lucide-react`)** | Vector icons across UI | Imported across components and pages |
| **Google Fonts CDN** | Web typography (`Inter`, `Plus Jakarta Sans`, `Dancing Script`, `Caveat`, `Pacifico`) | Loaded in `index.html` and `src/index.css` |
| **Unsplash Image URLs** | Optional preset candidate avatars in Design Studio | 4 preset URLs in `ResumeCustomizerToolbar.jsx` |
| **Vercel** | Static SPA hosting & security headers | Configured via `vercel.json` |

---

## 28. Folder and Project Structure

```
Resumax/
├── public/
│   ├── assets/
│   │   └── resumax-promotional-poster.jpg
│   └── logo.png
├── server/
│   ├── adminService.js               # JSON store reader/writer & analytics event tracker
│   ├── adminStore.json               # Persistent store for admin credentials, stats, content, theme, users
│   ├── geminiService.js              # Google Gemini 1.5 Flash client & prompt/fallback handlers
│   └── server.js                     # Express 5 API server, routes, and SPA dist handler
├── src/
│   ├── assets/
│   │   ├── hero-rudra-avatar.jpg
│   │   ├── hero-student.jpg
│   │   ├── logo.png
│   │   └── resumax-promotional-poster.jpg
│   ├── components/
│   │   ├── admin/
│   │   │   └── AdminLoginModal.jsx   # Admin authentication modal
│   │   ├── ats/
│   │   │   ├── ScoreCard.jsx         # 0-100 ATS gauge & 4 metric breakdown cards
│   │   │   └── SuggestionsList.jsx   # Target/matched/missing keyword pills & actionable fixes
│   │   ├── auth/
│   │   │   ├── LoginForm.jsx         # Email/password login, demo login, forgot-password modal
│   │   │   └── RegisterForm.jsx      # Instant registration form (no OTP/phone)
│   │   ├── builder/
│   │   │   ├── AiAssistantModal.jsx  # 5-tab AI enhancement modal with Before/After diff approval
│   │   │   ├── ExportQualityModal.jsx# Pre-download 5-point resume inspection modal
│   │   │   ├── QAStepForm.jsx        # 7-step guided conversational resume form
│   │   │   ├── ResumeCustomizerToolbar.jsx # Design Studio (colors, fonts, spacing, drag sections)
│   │   │   ├── ResumePreview.jsx     # Live scaled sheet preview, zoom, & overflow alert bar
│   │   │   └── StepIndicator.jsx     # Interactive 7-step progress bar
│   │   ├── chatbot/
│   │   │   ├── ChatMessage.jsx       # Markdown-formatted chat bubble with copy action
│   │   │   ├── ChatPanel.jsx         # Full/compact AI Career Advisor chat panel
│   │   │   └── FloatingChatWidget.jsx# Floating quick-chat drawer (implemented, unmounted in App.jsx)
│   │   ├── common/
│   │   │   └── ScrollControls.jsx    # ScrollProgressBar & ScrollToTop FAB
│   │   ├── feedback/
│   │   │   └── FeedbackModal.jsx     # 5-star session rating modal
│   │   ├── layout/
│   │   │   └── Navbar.jsx            # Responsive top bar & mobile drawer (no Admin link)
│   │   ├── templates/
│   │   │   ├── AcademicTemplate.jsx  # ATS-safe scholarly CV layout
│   │   │   ├── AtsCompactTemplate.jsx# ATS-safe space-efficient 1-page layout
│   │   │   ├── AtsProTemplate.jsx    # ATS-safe ALL-CAPS keyword-dense layout
│   │   │   ├── AtsSimpleTemplate.jsx # ATS-safe fresher-first layout
│   │   │   ├── ClassicTemplate.jsx   # ATS-safe traditional serif-header layout
│   │   │   ├── CorporateTemplate.jsx # Executive navy-header layout
│   │   │   ├── CreativeTemplate.jsx  # Portfolio-style color-block layout
│   │   │   ├── MinimalTemplate.jsx   # High-whitespace editorial layout
│   │   │   ├── ModernTemplate.jsx    # Gradient header & skill pill layout
│   │   │   ├── SidebarProTemplate.jsx# Two-column sidebar layout
│   │   │   ├── TechStackTemplate.jsx # Developer-focused skills-first layout
│   │   │   ├── TimelineTemplate.jsx  # Vertical chronological timeline layout
│   │   │   ├── DownloadDropdown.jsx  # PDF / DOCX / TXT export dropdown
│   │   │   ├── ResumeCanvasWrapper.jsx # A4/Letter canvas + ResizeObserver overflow detector
│   │   │   ├── TemplateGalleryModal.jsx # Searchable/filterable 12-template gallery
│   │   │   ├── TemplatePicker.jsx    # Quick popular template selector bar
│   │   │   ├── TemplateThumbnail.jsx # Wireframe preview cards for gallery
│   │   │   ├── index.js              # Barrel exports for templates & helpers
│   │   │   ├── templateConstants.js  # Metadata & ATS-safety flags for all 12 templates
│   │   │   ├── templateData.js       # Section definitions, defaults & normalizeResumeData()
│   │   │   └── themeConstants.js     # Font map, 8 preset palettes & custom HEX generator
│   │   └── theme/
│   │       └── ThemeToggle.jsx       # Sun/Moon theme switcher button
│   ├── context/
│   │   ├── AdminContext.jsx          # Admin auth & analytics/users API state
│   │   ├── AuthContext.jsx           # User auth state & actions
│   │   ├── FeedbackContext.jsx       # Session feedback modal trigger & submission
│   │   ├── SiteConfigContext.jsx     # Live content, banner & global theme preset sync
│   │   └── ThemeContext.jsx          # Light/Dark mode & system preference sync
│   ├── hooks/
│   │   └── useScrollAnimation.js     # IntersectionObserver + MutationObserver reveal engine
│   ├── pages/
│   │   ├── AdminPanel.jsx            # 4-tab Admin Control Center
│   │   ├── AtsChecker.jsx            # ATS Checker, JD Matcher & External Resume Uploader
│   │   ├── Builder.jsx               # Multi-resume workspace & Q&A split builder
│   │   ├── CareerAdvisor.jsx         # Full-page AI Career Advisor hub
│   │   ├── Dashboard.jsx             # Functional Hero UI & serial feature showcases
│   │   ├── Login.jsx                 # Login page wrapper
│   │   ├── Register.jsx              # Register page wrapper
│   │   └── WelcomeScreen.jsx         # 3-second animated entry splash screen
│   ├── services/
│   │   ├── aiService.js              # Backend AI API client with local fallback
│   │   ├── atsService.js             # Hybrid ATS scoring & compliance engine
│   │   ├── careerChatEngine.js       # System prompt & 10-stage local career chat engine
│   │   ├── chatService.js            # Chat starter prompts & localStorage history
│   │   ├── docxService.js            # Structured Word .docx generator
│   │   ├── exportService.js          # Master PDF/DOCX/TXT export orchestrator
│   │   ├── firebase.js               # Firebase Auth client + localStorage dev fallback
│   │   ├── pdfService.js             # html2pdf.js A4/Letter exporter
│   │   ├── resumeParserService.js    # Client-side PDF/DOCX/TXT text & field extractor
│   │   ├── resumeStorageService.js   # Multi-resume CRUD & legacy draft migration
│   │   └── txtService.js             # ASCII plain-text resume exporter
│   ├── App.jsx                       # Hash router, auth guard & global UI mount
│   ├── index.css                     # Design system tokens, light/dark modes & responsive CSS
│   └── main.jsx                      # React DOM entry & context provider tree
├── .env.example                      # Environment variables template
├── .gitignore                        # Ignored files (node_modules, dist, .env)
├── Architecture.md                   # Initial architecture blueprint
├── Memory.md                         # Persistent project context & milestone history
├── PRD.md                            # Product Requirements Document
├── README.md                         # Master project documentation (this file)
├── design.md                         # Visual design guidelines
├── index.html                        # HTML shell & Google Fonts
├── package.json                      # Dependencies & npm scripts
├── phases.md                         # Build phase specifications
├── rules.md                          # Engineering & quality rules
├── test_*.js (14 scripts)            # Automated Node.js verification suites
├── vercel.json                       # Vercel SPA rewrites & security headers
└── vite.config.js                    # Vite config & /api proxy to localhost:5000
```

---

## 29. Installation and Setup Guide

### 1. Prerequisites
- **Node.js** (v18 or higher recommended — supports native `fetch` and ES modules used by the test suites and Express 5)
- **npm** (v9 or higher)

### 2. Installation
Clone the repository and install all dependencies:
```bash
git clone https://github.com/your-username/resumax.git
cd resumax
npm install
```

### 3. Environment Variables Setup
Copy the `.env.example` file to `.env`:
```bash
cp .env.example .env
```
*(On Windows PowerShell: `Copy-Item .env.example .env`)*

Populate your environment variables (optional for local fallback mode):
```env
PORT=5000
GEMINI_API_KEY=your_gemini_api_key_here

# Firebase Config (Optional - will use mock local auth if not supplied)
VITE_FIREBASE_API_KEY=
VITE_FIREBASE_AUTH_DOMAIN=
VITE_FIREBASE_PROJECT_ID=
VITE_FIREBASE_STORAGE_BUCKET=
VITE_FIREBASE_MESSAGING_SENDER_ID=
VITE_FIREBASE_APP_ID=
```

---

## 30. Environment Variables Configuration

| Variable | Scope | Required? | Default / Fallback Behavior | Description |
|---|---|---|---|---|
| `PORT` | Backend (`server.js`) | Optional | `5000` | Port on which the Express API server listens |
| `GEMINI_API_KEY` | Backend (`geminiService.js`) | Optional | Built-in deterministic AI/ATS/Chat fallback engine | Google Gemini API key (`gemini-1.5-flash`) |
| `VITE_FIREBASE_API_KEY` | Frontend (`firebase.js`) | Optional | LocalStorage mock auth (`resumax_users_db`) | Firebase Web App API Key |
| `VITE_FIREBASE_AUTH_DOMAIN` | Frontend (`firebase.js`) | Optional | LocalStorage mock auth | Firebase Auth Domain |
| `VITE_FIREBASE_PROJECT_ID` | Frontend (`firebase.js`) | Optional | LocalStorage mock auth | Firebase Project ID |
| `VITE_FIREBASE_STORAGE_BUCKET` | Frontend (`firebase.js`) | Optional | LocalStorage mock auth | Firebase Storage Bucket |
| `VITE_FIREBASE_MESSAGING_SENDER_ID` | Frontend (`firebase.js`) | Optional | LocalStorage mock auth | Firebase Cloud Messaging Sender ID |
| `VITE_FIREBASE_APP_ID` | Frontend (`firebase.js`) | Optional | LocalStorage mock auth | Firebase App ID |

---

## 31. How to Run the Project

### Development Mode (Frontend + Backend Concurrently)
Start the backend AI server and frontend client in two terminals:

**Terminal 1 (Backend API — Port 5000):**
```bash
npm run server
```

**Terminal 2 (Frontend Dev Server — Port 5173):**
```bash
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser. All `/api/*` requests from Vite are automatically proxied to `http://localhost:5000` via `vite.config.js`.

- **Access Admin Panel:** Navigate to [http://localhost:5173/#admin](http://localhost:5173/#admin) or [http://localhost:5173/admin](http://localhost:5173/admin) (default dev credentials: `admin@resumax.com` / `admin123`).

### Production Build & Single-Server Preview
Build the frontend bundle (`dist/`) and serve both static assets and API routes from Express:
```bash
npm run build
npm run start
```
Or preview the static Vite bundle alone:
```bash
npm run preview
```

---

## 32. Deployment Process

### 🌐 Step-by-Step Instructions to Deploy to Vercel

Follow these steps to deploy Resumax for free on [Vercel](https://vercel.com/):

#### Method A: Deploy via GitHub (Recommended)

1. **Push your code to GitHub**:
   ```bash
   git init
   git add .
   git commit -m "Initial commit - Resumax v1.0"
   git branch -M main
   git remote add origin https://github.com/<your-username>/resumax.git
   git push -u origin main
   ```

2. **Import Project into Vercel**:
   - Log in to your [Vercel Dashboard](https://vercel.com/).
   - Click **"Add New..."** > **"Project"**.
   - Select your `resumax` GitHub repository and click **"Import"**.

3. **Configure Project Settings**:
   - **Framework Preset**: `Vite` (automatically detected).
   - **Root Directory**: `./`
   - **Build Command**: `npm run build`
   - **Output Directory**: `dist`
   - **Install Command**: `npm install`

4. **Add Environment Variables**:
   In the **Environment Variables** section on Vercel, add:
   - `GEMINI_API_KEY`: Your Google Gemini API Key.
   - `PORT`: `5000` (optional).
   - *(Optional)* Add your Firebase client variables if using live Firebase Authentication (`VITE_FIREBASE_API_KEY`, etc.).

5. **Deploy**:
   - Click **"Deploy"**.
   - Vercel will build and publish your site in ~30 seconds, generating a live production URL (e.g. `https://resumax.vercel.app`).

#### Method B: Deploy via Vercel CLI

1. Install Vercel CLI globally:
   ```bash
   npm install -g vercel
   ```

2. Log in and deploy:
   ```bash
   vercel
   ```

3. Deploy to production:
   ```bash
   vercel --prod
   ```

> **Important Production Hosting Note:** `vercel.json` currently routes `/(.*)` to `/index.html` for static SPA hosting without a Vercel `api/` serverless directory. Consequently, deploying only via `vercel.json` serves the React frontend (which remains fully functional via its built-in client-side fallback engines). To enable live server-side Gemini AI, persistent `adminStore.json` CMS updates, and `/api/feedback` in production, host `server/server.js` on a Node.js host (such as Render, Railway, or Fly.io) or convert the `/api/*` handlers into Vercel Serverless Functions, and configure frontend API routing accordingly.

---

## 33. Testing and Validation

Resumax includes **14 standalone Node.js verification scripts** covering every phase and upgrade without requiring external test frameworks (built with Node's native `node:assert`, `node:http`, and `node:child_process`).

### Master Test Runners
Run the core phases suite (Phases 0–8 + Deployment file checks):
```bash
node test_all_phases.js
```

Run the comprehensive upgrades suite (Design Studio, Page Sizes, Multi-Resume Manager, ATS Compliance, DOCX Custom Sections):
```bash
node test_all_upgrades.js
```

### Individual Verification Suites

| Script File | Coverage Scope | Command |
|---|---|---|
| `test_auth_phase0.js` | Registration, login, logout, password reset, session persistence | `node test_auth_phase0.js` |
| `test_builder_phase1.js` | Conversational Q&A AI resume generation (`generateResumeContent`) | `node test_builder_phase1.js` |
| `test_templates_phase2.js` | All 12 templates, ATS-safe flags, popular template IDs | `node test_templates_phase2.js` |
| `test_ats_phase3.js` | Formatting rules engine & hybrid ATS evaluation | `node test_ats_phase3.js` |
| `test_chatbot_phase4.js` | Welcome message, 4 starter prompts, career chatbot replies | `node test_chatbot_phase4.js` |
| `test_chatbot_accuracy.js` | Modes A–G accuracy, follow-up continuity, formatting rules | `node test_chatbot_accuracy.js` |
| `test_theme_phase5.js` | Light/dark theme resolution & `localStorage` persistence | `node test_theme_phase5.js` |
| `test_ai_phase6.js` | Express server `/api/health`, `/api/resume/generate`, `/api/ats/check`, `/api/chatbot/message` | `node test_ai_phase6.js` |
| `test_export_feedback.js` | TXT/DOCX generation, filename sanitization, `POST/GET /api/feedback` | `node test_export_feedback.js` |
| `test_responsive_admin_landing.js` | Admin login/stats/events/content/theme/users APIs, WelcomeScreen, Navbar & CSS breakpoints | `node test_responsive_admin_landing.js` |
| `test_theme_redesign.js` | Brand color palette CSS tokens (`#2563EB`, `#7C3AED`, `#0F172A`, `#16A34A`) | `node test_theme_redesign.js` |
| `test_hero_poster_ui.js` | Dashboard Hero UI headings, 4 feature highlights, and CTA navigation | `node test_hero_poster_ui.js` |

### Production Bundle Validation
```bash
npm run build
```

---

## 34. Limitations of the Project

The following limitations were directly observed in the current source code and should be considered during academic evaluation or production hardening:

1. **No External Cloud Database:** User resumes, customizations, and chat histories live in browser `localStorage` rather than a centralized database (such as Firestore or MongoDB), meaning data does not sync across different browsers or devices.
2. **In-Memory Feedback Storage:** `FEEDBACK_STORE` in `server/server.js` is an in-memory array; submitted reviews on the server are lost upon server restart.
3. **Unauthenticated Admin API Routes & Plaintext Dev Credentials:** `adminStore.json` stores `adminCredentials` in plaintext (`admin@resumax.com` / `admin123`), and `GET/PUT/POST /api/admin/*` endpoints do not currently enforce bearer token verification middleware on the server.
4. **Static Template Popularity Chart & Unwired Event Calls:** While `POST /api/admin/event` exists on the backend, `Builder.jsx` and `RegisterForm.jsx` do not invoke `recordEvent`, and the "Popular Template Selection" bars in `AdminPanel.jsx` display static numbers instead of reading `stats.analytics.popularTemplates`.
5. **Heuristic External PDF/DOCX Parsing:** `resumeParserService.js` extracts PDF text via `BT...ET` stream regex and DOCX text by stripping XML from raw UTF-8 buffers without `pdfjs-dist` or `mammoth`; compressed binary PDFs or scanned image PDFs fall back to a placeholder notice.
6. **Client-Side AI Assistant Modal:** `AiAssistantModal.jsx` simulates processing with local template/regex transformations rather than calling `/api/resume/generate` or `/api/chatbot/message`.
7. **Minor UI Wiring Gaps:**
   - `FloatingChatWidget.jsx` is implemented but not mounted in `App.jsx` (Career Advisor is accessed via `#advisor` / Navbar / Dashboard).
   - `FeedbackContext.jsx` destructures `currentUser` from `useAuth()` instead of `user`, causing feedback payloads to default to `userId: 'guest_user'` and `userEmail: 'anonymous'`.
   - `Dashboard.jsx` hero text states `"9+ professional styles"` while the actual template gallery contains **12** templates (`5` ATS-safe, `7` visual).
8. **Single-Language Support:** Resume generation, ATS keyword dictionaries, and chatbot intents currently target English-language resumes only.

---

## 35. Future Enhancements

1. **Cloud Database Integration:** Persist user profiles, multi-resume versions, ATS reports, chat histories, and feedback reviews in **MongoDB** or **Firebase Firestore** (as originally outlined in `Architecture.md`) for cross-device synchronization.
2. **Admin API Middleware & Credential Hashing:** Protect `/api/admin/*` endpoints with signed JWT or Firebase Admin SDK token verification and hash stored passwords with `bcrypt`/`scrypt`.
3. **Production Binary Document Parsing:** Integrate `pdfjs-dist` and `mammoth` in `resumeParserService.js` for reliable text extraction from compressed PDFs and multi-part `.docx` archives.
4. **Live Gemini Wiring in `AiAssistantModal` & Analytics Hooks:** Connect `AiAssistantModal.jsx` tabs to dedicated Gemini endpoints and trigger `recordEvent('resume_created' | 'resume_completed' | 'user_registered')` from `Builder.jsx`, `ExportQualityModal.jsx`, and `RegisterForm.jsx`.
5. **UI Bug Fixes & Polish:** Mount `FloatingChatWidget` globally in `App.jsx`, bind `AdminPanel.jsx` popular template bars dynamically to `stats.analytics.popularTemplates`, and fix `FeedbackContext.jsx` to read `user` from `useAuth()`.
6. **Vercel Serverless Backend Adaptation:** Expose Express routes under `/api/` serverless functions or configure `VITE_API_BASE_URL` for split Vercel + Render/Railway deployment.
7. **Multi-Language & Cover Letter Generation:** Extend prompt templates to generate matching cover letters and support international resume locales.

---

## 36. Expected Outcomes

Upon deploying and utilizing **Resumax**, the following educational, technical, and user-centric outcomes are achieved:

- **Reduced Resume Authoring Time:** Candidates convert raw career notes into a structured, ATS-ready resume in a single guided session.
- **Improved ATS Readability & Keyword Alignment:** Candidates gain measurable visibility into formatting compliance, action-verb density, quantifiable impact, and missing job description keywords prior to submitting applications.
- **Zero-Barrier Accessibility:** Students and job seekers obtain unlimited multi-format exports (`.pdf`, `.docx`, `.txt`) and AI coaching without financial barriers.
- **Demonstrated Full-Stack Engineering:** Serves as a complete, verifiable BCA capstone implementation showcasing modern React SPA architecture, RESTful Express API design, generative AI prompt engineering with deterministic fallbacks, client-side document generation, and automated testing.

---

## 37. Conclusion

**Resumax** successfully delivers a cohesive, 100% free, AI-powered career toolkit that bridges the gap between candidate potential and automated recruitment screening. By combining a 7-step conversational resume builder, 12 customizable templates with active overflow protection, client-side PDF/DOCX/TXT export, a hybrid rule-and-AI ATS Strength Checker, a context-aware AI Career Advisor, and an administrative CMS into one responsive web platform, the project eliminates both the formatting complexity of traditional editors and the paywalls of commercial builders. Its dual-mode fallback architecture guarantees reliability across both cloud-connected production setups and offline academic demonstrations.

---

## 38. References and Resources

### External Technical Documentation
- **React 18 Documentation:** https://react.dev/
- **Vite Build Tool Guide:** https://vitejs.dev/
- **Express.js 5 API Reference:** https://expressjs.com/
- **Google Gemini API (`@google/generative-ai`):** https://ai.google.dev/
- **Firebase Authentication Docs:** https://firebase.google.com/docs/auth
- **html2pdf.js Library:** https://ekoopmans.github.io/html2pdf.js/
- **docx (Word Document Generator for JS):** https://docx.js.org/
- **Lucide React Icons:** https://lucide.dev/
- **Vercel Deployment Documentation:** https://vercel.com/docs

### Internal Project Documentation
- [PRD.md](file:///c:/Users/Loq/OneDrive/Desktop/Resumax/PRD.md) — Product Requirements Document
- [Architecture.md](file:///c:/Users/Loq/OneDrive/Desktop/Resumax/Architecture.md) — High-level architecture blueprint
- [Memory.md](file:///c:/Users/Loq/OneDrive/Desktop/Resumax/Memory.md) — Persistent decision history and phase completion log
- [design.md](file:///c:/Users/Loq/OneDrive/Desktop/Resumax/design.md) — Design system guidelines
- [phases.md](file:///c:/Users/Loq/OneDrive/Desktop/Resumax/phases.md) — Phased implementation specifications
- [rules.md](file:///c:/Users/Loq/OneDrive/Desktop/Resumax/rules.md) — Engineering and quality rules

---

## 39. License

MIT License — free for personal and commercial educational use.
