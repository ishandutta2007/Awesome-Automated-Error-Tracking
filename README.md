![Awesome Automated Error Tracking Banner](assets/banner.svg)

# Awesome-Automated-Error-Tracking

## Top Automated Error Tracking & Crash Reporting Ecosystem



<div align="center">



<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>

[![Awesome](https://awesome.re/badge.svg)](https://github.com/ishandutta2007/Awesome-Awesome-Awesome)

[![GitHub_Stars](https://shields.io)](https://github.com)

[![GitHub forks](https://shields.io)](https://github.com)

[![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg?style=flat-square)](CONTRIBUTING.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)

<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>



</div>



---



# 🚀 Awesome Automated Error Tracking



> 🌟 A curated directory of leading SaaS error monitoring platforms, mobile & web crash reporters, open-source self-hosted Sentry alternatives, native minidump/symbolication servers, and session-replay debugging toolkits for **Automated Exception Grouping**, **Root-Cause Stack Traces**, and **Release Health Monitoring**.



---



## 📌 Overview



As modern distributed applications span React/Next.js frontends, iOS/Android mobile binaries, serverless functions, and microservices, **Automated Error Tracking & Crash Reporting** captures unhandled exceptions in real time, de-duplicates noisy stack traces via intelligent fingerprinting, de-obfuscates minified source maps and native debug symbols (`dSYM`, `ProGuard`, `Breakpad`), and routes actionable alerts directly to engineering teams.



This repository tracks the end-to-end automated error tracking and crash diagnostics stack:

- ☁️ **SaaS / Hosted Platforms**: Developer-first application error monitoring leaders (**Sentry**, **Bugsnag / SmartBear**, **Rollbar**, **Raygun**, **Airbrake**, **Honeybadger**, **TrackJS**) and observability-suite error inboxes (**Datadog Error Tracking**, **New Relic Errors Inbox**, **GlitchTip Hosted**).

- 🛠️ **Open-Source GitHub Projects**: Full-featured self-hosted error tracking servers (**Sentry Self-Hosted**, **GlitchTip**, **Highlight.io**, **Bugsink**, **Errbit**, **Exceptionless**, **Telebugs**), open-source APM/observability suites with native exception tracking (**SigNoz**, **Uptrace**, **HyperDX**, **Apache SkyWalking**, **OpenObserve**, **Pinpoint**), and native crash/symbolication engines (**Crashpad**, **Breakpad**, **Symbolic**, **Sentry CLI**).

- 📑 **Telemetry & Symbolication Standards**: Open instrumentation and debugging formats (`OpenTelemetry Exceptions`, `Source Maps v3`, `Apple dSYM`, `Android ProGuard/R8`, `Google Breakpad Minidump`, `Sentry Envelope Protocol`) enabling deterministic stack-trace grouping and release regression detection.



---



## 📑 Table of Contents



- [💡 What is Automated Error Tracking?](#-what-is-automated-error-tracking)

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)

- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)

- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)

  - [Top Open-Source Repositories (Ranked by Stars)](#-top-open-source-repositories-ranked-by-stars)

- [📈 Star History](#-star-history)

- [💖 Support](#-support)

- [🤝 How to Contribute](#-how-to-contribute)

- [⚖️ Disclaimer](#️-disclaimer)



---



## 💡 What is Automated Error Tracking?



| Capability / Layer | Technical Mechanism | Primary Focus |

|:---|:---|:---|

| **Exception Fingerprinting & Grouping** | Stack-Trace Hashing & Suspect Commits | 🎯 Collapsing millions of raw runtime crashes into distinct, deduplicated issues and linking regressions directly to the responsible Git commit (`git blame`). |

| **Source Maps & Native Symbolication** | JS Source Maps, `dSYM`, `ProGuard`, `Minidump` | 🔍 Translating minified browser bundles and compiled C++/Swift/Kotlin binary memory addresses back into human-readable file names and line numbers. |

| **Session Replay & Release Health** | DOM Snapshots, Breadcrumbs & Crash-Free % | 🎬 Replaying the exact user clicks, console logs, and network requests leading up to an error while tracking crash-free user/session rates per release. |



---



## 📊 Sector Overview & Market Dynamics



> The global application performance monitoring (APM) and automated error tracking market exceeds **$9 billion** annually. The sector is **moderately concentrated**: **Sentry** leads standalone developer error tracking while **Datadog** and **New Relic** lead enterprise full-stack observability, alongside a long tail of specialized SaaS tools and **OpenTelemetry**-native platforms. Concurrently, data-privacy-conscious engineering teams and high-volume startups increasingly deploy lightweight, Sentry-SDK-compatible open-source backends such as **GlitchTip**, **Bugsink**, **SigNoz**, and **Highlight.io** to avoid per-event overage spikes.



---



## ☁️ SaaS / Hosted Platforms



Below is a detailed comparison of commercial SaaS platforms for automated error tracking, crash reporting, and exception monitoring. Companies are **sorted by size (market cap/valuation/revenue, descending)**:



| Product | Company Size (Market Cap / Valuation / Revenue) | Focus & Core Features | Supported Platforms & SDKs | Pricing & Starting Tiers | Free Tier & Free Trial Limits |

|:---|:---|:---|:---|:---|:---|

| **[Datadog Automated Error Tracking](https://datadoghq.com)** | **~$40B+ Market Cap** (NASDAQ: DDOG; $2.6B+ annual revenue) | 🐶 Unified error tracking across APM, RUM, and Logs with automated issue grouping, suspect commits, Watchdog AI root-cause detection, and session replay. | JS/TS, Python, Go, Java, .NET, Ruby, PHP, iOS, Android, Flutter, React Native | **Included with APM / RUM / Logs** (APM starts **$31/host/month**; RUM starts **$1.50/1,000 sessions**) | **Permanent Free Tier** (Infrastructure monitoring up to 5 hosts) + **14-day full free trial** |

| **[New Relic Errors Inbox](https://newrelic.com)** | **~$6.5B+ Acquisition** (Acquired by Francisco Partners & TPG for $6.5B) | 🟢 Centralized error tracking workspace unifying APM, browser, mobile, and serverless exceptions with stack-trace grouping, CodeStream IDE links, and Slack/Jira triage. | OpenTelemetry, JS, Python, Node.js, Java, Go, .NET, Ruby, PHP, iOS, Android | **$0/month** (100GB/mo data ingest + 1 Full Platform user free); **$49/month** Core user + **$0.30/GB** | **Permanent Free Tier** (100GB/month free ingest and 1 full platform user forever) |

| **[Sentry](https://sentry.io)** | **$3B+ Valuation** ($217M+ raised, Series E unicorn) | ⚡ The developer-first industry standard for application error monitoring featuring **Seer AI** root-cause debugging, suspect commits, session replay, and release health. | 100+ SDKs (JS/React/Next, Python, Go, Rust, Java, .NET, iOS, Android, Unity, Unreal) | **$0/month** (Developer plan); **$26/month** (Team plan with 50K errors); **$80/month** (Business) | **Permanent Free Tier** (1 user, 5,000 errors/month, 10K performance spans, 50 replays) |

| **[Bugsnag (SmartBear)](https://bugsnag.com)** | **~$2B+ Parent Valuation** (Acquired by SmartBear; Vista Equity backed) | 🐞 Enterprise application stability and mobile/game crash monitoring platform renowned for release stability scores, native NDK/dSYM symbolication, and breadcrumbs. | iOS, Android, React Native, Flutter, Unity, Unreal, JS, Python, Java, Go, Ruby, .NET | **$0/month** (Lite free tier); **$20/month** (Select plan, 15K events); **$59/month** (Preferred, 50K events) | **Permanent Free Tier** (Up to 7,500 error events/month for 1 user) + **14-day free trial** |

| **[Rollbar](https://rollbar.com)** | **~$100M+ Valuation** ($18M+ raised; established continuous code improvement SaaS) | 🔄 Real-time error tracking and continuous code improvement platform featuring ML-based error grouping, automated deploy tracking, and instant rollback/alert workflows. | JS, Python, Ruby, PHP, Node.js, Java, .NET, Go, iOS, Android, Flutter | **$0/month** (Free tier); **$25/month** (Essentials, 100K events); **$99/month** (Advanced, 500K events) | **Permanent Free Tier** (5,000 error events/month, unlimited users, 30-day retention) |

| **[Raygun](https://raygun.com)** | **Bootstrapped / Profitable** (Leading New Zealand APM & crash reporting SaaS) | ⚡ Developer-focused **Crash Reporting**, Real User Monitoring (RUM), and APM suite offering deep stack traces, deployment tracking, and customer-impact filtering. | JS, .NET, Java, Python, Ruby, PHP, Go, Node.js, iOS, Android, Flutter, MAUI | **$40/month** (Crash Reporting starts at 100K events/month; usage-based scaling) | **14-day free trial** with full access to Crash Reporting, RUM, and APM |

| **[Airbrake (LogicMonitor)](https://airbrake.io)** | **Acquired by LogicMonitor** (Vista Equity Partners portfolio) | 🛠️ Lightweight developer error and performance monitoring platform providing instant stack traces, GitHub/Jira issue creation, and severity/environment filtering. | Ruby, JS, Python, PHP, Go, Java, .NET, Node.js, iOS, Android | **$19/month** (Developer plan, 50K events, 3 users); **$49/month** (Startup); **$149/month** (Business) | **30-day free trial** (no credit card required) with full error & performance tracking |

---

## 🛠️ Open-Source GitHub Projects

Open-source **error tracking servers**, **self-hosted Sentry alternatives**, **OpenTelemetry APM suites**, and **native crash/minidump symbolication engines** give engineering teams full data ownership and predictable infrastructure costs.

### Top Open-Source Repositories (Ranked by Stars)

- **[Sentry](https://github.com/getsentry/sentry)** [![GitHub stars](https://img.shields.io/github/stars/getsentry/sentry?style=social&color=white)](https://github.com/getsentry/sentry/stargazers) — Full-featured, self-hosted error tracking and application performance monitoring platform with AI root-cause debugging, suspect commits, and session replay.
- **[SigNoz](https://github.com/SigNoz/signoz)** [![GitHub stars](https://img.shields.io/github/stars/SigNoz/signoz?style=social&color=white)](https://github.com/SigNoz/signoz/stargazers) — Open-source, OpenTelemetry-native observability platform unifying exception tracking, distributed tracing, metrics, and logs on ClickHouse.
- **[Apache SkyWalking](https://github.com/apache/skywalking)** [![GitHub stars](https://img.shields.io/github/stars/apache/skywalking?style=social&color=white)](https://github.com/apache/skywalking/stargazers) — Application performance monitor and exception diagnostics system built for microservices, cloud-native, and container-based architectures.
- **[OpenObserve](https://github.com/openobserve/openobserve)** [![GitHub stars](https://img.shields.io/github/stars/openobserve/openobserve?style=social&color=white)](https://github.com/openobserve/openobserve/stargazers) — Cloud-native observability platform in Rust for logs, metrics, traces, and real-time error/exception analytics with S3-backed storage.
- **[HyperDX](https://github.com/hyperdxio/hyperdx)** [![GitHub stars](https://img.shields.io/github/stars/hyperdxio/hyperdx?style=social&color=white)](https://github.com/hyperdxio/hyperdx/stargazers) — Open-source observability and session-replay platform powered by ClickHouse and OpenTelemetry for correlating frontend errors with backend traces.
- **[Highlight.io](https://github.com/highlight/highlight)** [![GitHub stars](https://img.shields.io/github/stars/highlight/highlight?style=social&color=white)](https://github.com/highlight/highlight/stargazers) — Full-stack open-source monitoring combining error tracking, session replay, logging, and OpenTelemetry tracing.
- **[Uptrace](https://github.com/uptrace/uptrace)** [![GitHub stars](https://img.shields.io/github/stars/uptrace/uptrace?style=social&color=white)](https://github.com/uptrace/uptrace/stargazers) — Open-source OpenTelemetry APM and error tracking tool backed by ClickHouse with exception grouping and alerting.
- **[Errbit](https://github.com/errbit/errbit)** [![GitHub stars](https://img.shields.io/github/stars/errbit/errbit?style=social&color=white)](https://github.com/errbit/errbit/stargazers) — Open-source, self-hosted error catcher that is Airbrake API-compatible for Ruby, Rails, JavaScript, and other runtimes.
- **[Google Breakpad](https://github.com/google/breakpad)** [![GitHub stars](https://img.shields.io/github/stars/google/breakpad?style=social&color=white)](https://github.com/google/breakpad/stargazers) — Cross-platform C/C++ crash reporting and minidump generation/symbolication library for desktop and mobile applications.
- **[Exceptionless](https://github.com/exceptionless/Exceptionless)** [![GitHub stars](https://img.shields.io/github/stars/exceptionless/Exceptionless?style=social&color=white)](https://github.com/exceptionless/Exceptionless/stargazers) — Real-time open-source error, feature, and log reporting platform for .NET, JavaScript, and Node.js applications.
- **[Bugsink](https://github.com/bugsink/bugsink)** [![GitHub stars](https://img.shields.io/github/stars/bugsink/bugsink?style=social&color=white)](https://github.com/bugsink/bugsink/stargazers) — Lightweight, self-hosted, Sentry-SDK-compatible error tracking server designed for simplicity and minimal operational overhead.
- **[Chromium Crashpad](https://github.com/chromium/crashpad)** [![GitHub stars](https://img.shields.io/github/stars/chromium/crashpad?style=social&color=white)](https://github.com/chromium/crashpad/stargazers) — Modern out-of-process crash-reporting client and minidump handler successor to Breakpad for native C++ applications.
- **[GlitchTip](https://github.com/glitchtip/glitchtip)** [![GitHub stars](https://img.shields.io/github/stars/glitchtip/glitchtip?style=social&color=white)](https://github.com/glitchtip/glitchtip/stargazers) — Simple, open-source, Sentry-compatible error tracking, uptime monitoring, and performance tracking platform (GitHub mirror).

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Automated-Error-Tracking&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Automated-Error-Tracking&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Automated Error Tracking**! 🙏 If you found this curated list helpful:

- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** and contribute new tools, benchmarks, or updates
- 📢 **Share** it with your engineering team and community
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)** to support ongoing maintenance and research!
