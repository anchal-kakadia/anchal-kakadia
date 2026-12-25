![Anchal Kakadia — Software Engineer. A rising heartbeat moves through shifting waves.](assets/heartbeat.svg)

I’m Anchal, a full-stack software engineer focused on **backend systems, data pipelines and applied AI**. I build multi-tenant software at Vitelis and agricultural data tools at NC State’s EnBiSys Lab.

[Connect on LinkedIn](https://www.linkedin.com/in/anchaltk/) · [KitchenIQ](https://github.com/anchal-kakadia/kitchen-iq) · [LeetCode](https://leetcode.com/u/Anchal_kakadia/)

## Selected engineering work

**Vitelis · Associate Software Engineer**

- Built a CRM matching workflow that compares domains and company names, scores potential matches and routes ambiguous records to human review.
- Worked on tenant access controls and audit logging. Implemented page caching and idle prefetching while preserving recent edits when users returned to a cached list.

**NC State, EnBiSys Lab · Full Stack Developer**

- Built a vLLM API and concurrent load-test runner for a collaborative performance study. I traced requests across client and server logs to isolate a database bottleneck.
- Improved text-to-SQL validation by tracking common table expressions within their SQL scopes and restricting PostgreSQL functions to an allowlist.
- Built an order-planning tool that mapped **98.9% of 3.2 million packing-line records** to field groups in a local test using five days of data.

**Tailon Labs · Software Engineering Intern**

- Built a real-time voice agent for loan intake using WebSockets and Web Audio. I stored structured application data on the backend and supplied relevant context during each turn to keep prompts within size limits.

## Featured project · [KitchenIQ](https://github.com/anchal-kakadia/kitchen-iq)

I’m building an iOS app that turns grocery photos into editable pantry records and ranks recipes using household preferences, ingredient quantities and expiry dates.

- **Computer vision and OCR** — My [FastAPI pipeline](https://github.com/anchal-kakadia/kitchen-iq/blob/release/v0.1.0/service/kitchen_iq/vision.py) uses OpenAI vision to identify products and read labels. [Pydantic validation](https://github.com/anchal-kakadia/kitchen-iq/blob/release/v0.1.0/service/kitchen_iq/schemas.py) distinguishes printed dates from estimates and flags uncertain items for review.
- **Database reliability** — A [PostgreSQL transaction](https://github.com/anchal-kakadia/kitchen-iq/blob/release/v0.1.0/supabase/migrations/20261024010000_grocery_scans.sql#L114) locks the scan row before saving the confirmed batch. [Tests](https://github.com/anchal-kakadia/kitchen-iq/blob/release/v0.1.0/supabase/tests/database.mjs#L90) cover retries, rollback and household isolation.

[Explore the source](https://github.com/anchal-kakadia/kitchen-iq/tree/release/v0.1.0) · [Meal ranking](https://github.com/anchal-kakadia/kitchen-iq/blob/release/v0.1.0/service/kitchen_iq/meals.py) · [Vision tests](https://github.com/anchal-kakadia/kitchen-iq/blob/release/v0.1.0/service/tests/test_scans.py)

## Technical skills

| Area | Technologies |
| --- | --- |
| Backend and data | Python, SQL, FastAPI, Node.js, Express, PostgreSQL, Supabase |
| Web and mobile | TypeScript, JavaScript, React, Next.js, React Native, Expo, Java |
| AI and testing | OpenAI vision, vLLM, Pydantic, pytest, Jest, Docker, GitHub Actions |

## Currently exploring

I’m comparing whole-image and cropped-image recognition in KitchenIQ, looking at how much extra latency is worth paying to detect small items. I’m also studying how database contention affects API latency under concurrent load.

## Education

**Master of Computer Science** · NC State University · May 2026  
**Bachelor of Technology in Computational Science** · Navrachana University · 2024

## Beyond engineering

I play pickleball, run, sing, dance and cook. Cooking led me to build KitchenIQ because I wanted to plan meals around the ingredients I already had.
