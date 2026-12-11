# Developer Portfolio Website

**A multilingual, real-time portfolio built with Flutter Web and Firebase, with its own admin app to manage everything without redeploying.**

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)
![Cloudflare Pages](https://img.shields.io/badge/Cloudflare%20Pages-F38020?logo=cloudflare&logoColor=white)
![Cloudinary](https://img.shields.io/badge/Cloudinary-3448C5?logo=cloudinary&logoColor=white)

**Live site:** [your-final-site.pages.dev](https://your-final-site.pages.dev)
**Type:** Personal project &nbsp;·&nbsp; **Development:** Solo &nbsp;·&nbsp; **Version:** 1.0.0 (Flutter 3.38)

---

## About this repository

The source code for this project is in a **private repository**. This public repository documents the project: what it does, how it is designed, the technology behind it, and the engineering decisions I made along the way.

I am happy to walk through the code, architecture and trade-offs in an interview or a screen-share.

---

## Screenshots

| Portfolio (desktop) | Portfolio (mobile) | Admin app |
|:---:|:---:|:---:|
| ![Portfolio desktop](screenshots/portfolio-desktop.png) | ![Portfolio mobile](screenshots/portfolio-mobile.png) | ![Admin app](screenshots/admin-app.png) |

---

## Overview

This project is two Flutter applications that share one Firebase backend:

1. **Portfolio website** (Flutter Web): the public site that visitors see.
2. **Admin app** (Flutter): a private app I use to update every part of the site, moderate reviews, view analytics, translate text and schedule greetings.

Because the site reads its content from Cloud Firestore in real time, a change made in the admin app appears on the live site immediately, with no rebuild or redeploy.

---

## Features

### Portfolio website

- **Live content:** hero, about, skills, education, projects and contact details all come from Cloud Firestore.
- **8 languages:** English, Hindi, Marathi, Spanish, French, German, Japanese and Portuguese, with a language switcher.
- **Responsive design:** layouts adapted for mobile, tablet, laptop and desktop, including a custom animated loading screen.
- **Project details:** each project shows its tech stack, features, images and labels (company or personal project, solo or collaborative development).
- **Visitor reviews:** visitors can leave a rating and review. Reviews appear on the site only after I approve them.
- **Occasion greetings:** a festive popup (for example Independence Day or Diwali) with custom colours, highlighted text and animation. It appears on the scheduled dates and expires automatically.
- **Per-section maintenance mode:** any section can be switched to a maintenance state without taking the whole site down.
- **Power-user touches:** command palette, keyboard shortcuts, custom cursor, sound effects and a dark/light theme.
- **Easter eggs:** a Konami code, a hidden terminal and a "Behind the Code" panel.
- **Resilience:** offline banner, custom 404 page and loading skeletons.
- **SEO:** meta tags, social sharing tags and JSON-LD structured data.

### Admin app

- **Secure login** with Firebase Authentication.
- **Content management:** edit personal info, hero stats, about, skills, additional skills and education.
- **Project management:** create, edit, reorder and delete projects, with image upload to Cloudinary.
- **Bulk import:** add projects, skills and education quickly from JSON (pasted or from a file), with a review step before saving.
- **Review moderation:** approve, hide or delete visitor reviews.
- **Analytics dashboard:** visits, popular sections and project interest.
- **Translation editor:** English on the left, translation on the right, for every language. It covers both website content and fixed interface text, and it supports JSON import and export.
- **Occasions and greetings:** a festival calendar with ready-made greetings, a live preview and automatic scheduling in Indian time.
- **Maintenance controls** for each section of the site.

---

## Architecture

```mermaid
flowchart LR
    V([Visitor]) --> P["Portfolio website<br/>Flutter Web on Cloudflare Pages"]
    A([Admin]) --> M["Admin app<br/>Flutter"]
    P <-->|real-time content, reviews, analytics| F[("Cloud Firestore")]
    M <-->|manage content| F
    M -->|login| U["Firebase Authentication"]
    M -->|image upload| C["Cloudinary"]
    P -->|optimised images| C
```

**Data stored in Cloud Firestore**

| Collection | Purpose |
|---|---|
| `portfolio_config` | Site settings and content, section maintenance flags, translations per language, scheduled greetings |
| `portfolio_projects` | Projects shown on the site |
| `reviews` | Visitor reviews, with an approval flag |
| `visits` and `analytics` | Visit tracking and counters for the dashboard |

---

## Tech stack

| Area | Technology |
|---|---|
| Framework and language | Flutter (Web), Dart |
| State management | GetX |
| Responsive UI | flutter_screenutil, responsive_framework |
| Animation and visuals | animate_do, Lottie, flutter_svg, Google Fonts, Font Awesome |
| Interaction | audioplayers (sound effects), visibility_detector, skeletonizer |
| Backend | Firebase Authentication, Cloud Firestore |
| Media | Cloudinary (upload and optimised delivery) |
| Hosting | Cloudflare Pages |
| Local storage | shared_preferences |
| Internationalisation | GetX translations plus Firestore-managed translations |

---

## Engineering highlights

**Real-time content without redeploys.** The site subscribes to Firestore streams, so content, maintenance flags and greetings update live. Controllers hold the state, and sections rebuild only when their own data changes.

**A translation system that covers everything.** The English text itself is the key, so a changed sentence simply shows up as "needs translation" in the editor. Fixed interface text and database content go through one pipeline. Translations are loaded for the visitor's language only and merged into the app at runtime.

**Scheduled greetings with correct dates.** Greetings start and end on Indian calendar days, whatever the device's time zone. The popup shows once per visitor, never over another dialog, and stays out of the way when a section is under maintenance.

**Safe public writes.** Visitors can only submit reviews and analytics events. Anything that changes content requires an authenticated admin.

**Fast images.** Uploads are resized on the device before they are sent. Cloudinary delivers them optimised, so project images stay light on slow connections.

**Mobile rendering fix.** I investigated and fixed a rendering glitch that appeared only on some phones during loading, by reducing graphics-heavy effects.

**Maintainability.** Content, images, translations and greetings are managed from an app instead of code, so updating the portfolio takes minutes.

---

## High-level structure (portfolio app)

```
lib/
├── main.dart               App start-up and service registration
├── HeroSection/            Landing section
├── about_section.dart      About section
├── SkillsSection/          Skills and skill details
├── ProjectSection/         Projects, project details, models and services
├── EducationSection/       Education timeline
├── review/                 Visitor reviews
├── ContactSection/         Contact section
├── FooterSection/          Footer
├── LoadingSection/         Animated loading screen
├── Maintenance/            Per-section maintenance mode
├── greetings/              Scheduled occasion greetings
├── languages&Strings/      Translations and language switching
├── customWidgets/          Navigation bar, settings panel, shared widgets
├── others/                 Command palette, keyboard shortcuts, easter eggs, analytics
├── theme/                  Colours and theme controller
└── utils/                  Helpers, connectivity, shared utilities
```

---

## What I learned

- Designing a content system around Firestore real-time streams
- Building a translation workflow for both dynamic and static text
- Structuring two apps around one shared backend
- Securing public and admin access with authentication and security rules
- Finding and fixing performance and rendering issues that only appear on mobile browsers

---

## About the developer

**Jaydeep**, Flutter Developer, Navi Mumbai, India

- Portfolio: [your-final-site.pages.dev](https://your-final-site.pages.dev)
- LinkedIn: [linkedin.com/in/your-username](https://linkedin.com/in/your-username)
- GitHub: [github.com/your-username](https://github.com/your-username)
- Email: your-email@example.com

---

## License and usage

This repository contains documentation only. The project source code is private and all rights are reserved. Please contact me if you would like to discuss it.
