![Anchal Kakadia — Software Engineer. A rising heartbeat moves through shifting waves.](assets/heartbeat.svg)

[LinkedIn](https://www.linkedin.com/in/anchaltk/) · [KitchenIQ](https://github.com/anchal-kakadia/kitchen-iq/tree/release/v0.1.0) · [LeetCode](https://leetcode.com/u/Anchal_kakadia/)

I’m Anchal, a full-stack software engineer focused on **backend systems, data pipelines and applied AI**. I build multi-tenant software at Vitelis and agricultural data tools at NC State’s EnBiSys Lab.

**Primary stack** · Python, TypeScript, PostgreSQL, FastAPI, Node.js and React

**Outside work** · I play pickleball, go running, sing, dance and cook. My interest in cooking led me to build KitchenIQ.

## KitchenIQ · AI-powered pantry and meal planning

I’m building an iOS app with **React Native, Expo and TypeScript** that turns grocery photos into inventory records and recommends meals based on available ingredients, expiry dates and dietary restrictions.

- **Computer vision and OCR** — I built a [Python and FastAPI pipeline](https://github.com/anchal-kakadia/kitchen-iq/blob/release/v0.1.0/service/kitchen_iq/vision.py) that preprocesses photos with Pillow and uses OpenAI vision to identify groceries, read package text and extract quantities and printed expiry dates.
- **AI output validation** — I use [Pydantic schemas and confidence thresholds](https://github.com/anchal-kakadia/kitchen-iq/blob/release/v0.1.0/service/kitchen_iq/schemas.py) to flag uncertain items for review, distinguish printed dates from estimates and recommend a retake when image quality is poor.
- **Database consistency** — I wrote a [PostgreSQL transaction](https://github.com/anchal-kakadia/kitchen-iq/blob/release/v0.1.0/supabase/migrations/20261024010000_grocery_scans.sql) that locks the scan row and saves the user-approved batch atomically. [Database tests](https://github.com/anchal-kakadia/kitchen-iq/blob/release/v0.1.0/supabase/tests/database.mjs#L90) cover rollback, household isolation and retries without duplicate entries.

## Professional experience

### Vitelis · Associate Software Engineer

- Built a CRM matching workflow that compares company domains and names, then routes uncertain matches to a person for review.
- Work on tenant access controls and audit logging across the platform.

### NC State · Full Stack Developer, EnBiSys Lab

- Build Python data pipelines and React dashboards for researchers and industry partners.
- Built an order-planning tool that grouped packing-line scans by field. In a local test on five days of data, it mapped **98.9% of 3.2 million items** to a field group.

<details>
<summary>More about my background and team projects</summary>

I earned my MS in Computer Science at NC State.

- [J-TRACKER](https://github.com/anchal-kakadia/J-TRACKER) · An NC State team project for tracking job applications and comparing résumés with job descriptions.
- [MyCookBook](https://github.com/anchal-kakadia/MyCookBook) · A separate team project for scheduling meals, scaling recipes and building shopping lists.

</details>
