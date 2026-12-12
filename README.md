<div align="center">
  <h2>
    <a href="https://im-engr474-sep26sys.netlify.app">
      LIVE SITE: Mohammed Uddin's <strong>Personal Website / Portfolio</strong> — iM-Engr
    </a>
  </h2>
</div>

<p align="center">
  <a href="https://oncamp.app">
    <img src="./Check_out_onCamp-platform.png" width="100%">
  </a>
</p>

<hr>

<h1 align="center">onCamp (75+ Registered Users)</h1>

<h3 align="center">Key Technical Contributions for onCamp (Full-Stack Application; 4-Person Team)</h3>

<hr>

> **All backend architecture, pipeline optimizations, and project roadmaps below were authored and shipped by Mohammed Uddin under the collaboration account [@mohammed-builds256](https://github.com/mohammed-builds256).**
> - <sub>[View Mohammed Uddin's **Merged Pull Requests**](https://github.com/Sudiptto/onCamp/pulls?q=is:pr+author:mohammed-builds256)</sub>
> - <sub>[View Mohammed Uddin's **Commits**](https://github.com/Sudiptto/onCamp/commits?author=mohammed-builds256)</sub>
> - <sub>[View Mohammed Uddin's **Merged UI/UX Pull Requests**](https://github.com/Sudiptto/onCamp/pulls?q=is%3Apr+state%3Aclosed+author%3Amohammed-builds256+label%3AUI%2FUX)</sub>
> - <sub>[View Mohammed Uddin's **Product / Growth Strategy**](https://github.com/Sudiptto/onCamp/issues?q=author%3Amohammed-builds256+label%3Astrategy)</sub>

<hr>

**Engineering Contributions & Implementations:**
- **[Commit `46ebf6a`](https://github.com/Sudiptto/onCamp/commit/46ebf6a):** Designed core SQLAlchemy relational models (`College`, `Club`, `ClubActivity`) and engineered an atomic, CLI-driven ETL synchronization script (`backend/sync_clubs.py`) with strict input sanitization and defensive record validation.
- **[PR #3](https://github.com/Sudiptto/onCamp/pull/3) & [PR #5](https://github.com/Sudiptto/onCamp/pull/5):** Normalized database schemas to persist immutable numeric `instagram_user_id` identifiers, eliminated multi-table join overhead via direct foreign-key relationships, and isolated local development database artifacts from Git.
- **[PR #6](https://github.com/Sudiptto/onCamp/pull/6):** Built the automated due-club background scheduler (`run_due_activity_checks.py`), first-time deployment college seeding (`seed_colleges.py`), and a 30-day error backoff system (`sync_club_activity.py`) to prevent API rate-limit throttling.
- **[Issue #7](https://github.com/Sudiptto/onCamp/issues/7):** Proposed DeepSeek club filter reliability and cost optimization.
- **[PR #8](https://github.com/Sudiptto/onCamp/pull/8):** Engineered 22-file backend hardening update including exponential backoff API retries, atomic prompt caching, per-IP rate limiting, and 81 passing unit tests *([Closes #7](https://github.com/Sudiptto/onCamp/issues/7))*.
- **[Issue #9](https://github.com/Sudiptto/onCamp/issues/9):** Formulated project execution, 5-phase timeline, and go-to-market strategy.
- **[Issue #12](https://github.com/Sudiptto/onCamp/issues/12):** Authored 3-phase authentication, email policy, server-side authorization blueprint, and pre-deployment launch promotion & QR referral attribution plan.
- **[PR #14](https://github.com/Sudiptto/onCamp/pull/14):** Implemented full-stack passwordless Google OAuth sign-in (`verify_oauth2_token`), `HttpOnly`/`SameSite` session cookies, constant-time CSRF validation, and server-side access boundaries (`ANON_EVENT_DAYS = 7`) across 24 files.
- **[PR #17](https://github.com/Sudiptto/onCamp/pull/17):** Shipped one-click Google Calendar deep links and RFC 5545-compliant `.ics` file exports (`calendar.js`) with `CRLF` line endings, text escaping, 75-octet line folding, and 8 Node unit tests.
- **[PR #19](https://github.com/Sudiptto/onCamp/pull/19):** Built privacy-preserving `GET /api/stats` endpoint and header stats chips featuring 10-minute in-memory TTL caching, test-account exclusion, 100-user privacy rounding floor, database-outage fallback, and 12 pytest tests.

[View more full-stack application projects →](https://github.com/cryp-moh-graphy/fullstack-product-design)

<hr>

<p align="center">
  <a href="https://im-engr474-sep26sys.netlify.app">
    <img src="./iM-Engr_GraphicDesign_GitHub.jpg" width="100%">
  </a>
</p>

<div align="center">
  <h5>
    <a href="https://im-engr474-sep26sys.netlify.app">
      LIVE SITE: Click this link or the portfolio preview image above to view Mohammed Uddin's Personal Website / Portfolio — iM-Engr
    </a>
  </h5>
</div>

<br>

<h3 align="center">Engineering &amp; Design Portfolio</h3>

A collection of selected work spanning backend systems, distributed architectures, AI and data engineering, full-stack development, product design, and technical writing.

#### Engineering

- **[Full-Stack Development](https://github.com/cryp-moh-graphy/fullstack-product-design)**  
  End-to-end application development, system integration, and product implementation.
  
- **[AI & Data Engineering](https://github.com/cryp-moh-graphy/ai-ds-portfolio)**  
  Artificial intelligence, data processing, and applied machine learning.

- **[Distributed Systems & Backend Engineering](https://github.com/cryp-moh-graphy/software-engineering-portfolio)**  
  Distributed architectures, backend systems, and software engineering.

#### Design

- **[Product & Visual Design](https://github.com/cryp-moh-graphy/ui-ux-product-visual-design)**  
  User experience, interface design, and visual systems.

#### Writing & Research

- **[Technical Writing, Research & Data Storytelling](https://github.com/cryp-moh-graphy/data-ux-storytelling)**  
  Technical documentation, research-driven analysis, and data-informed communication.
