![Anchal Kakadia — Software Engineer. A rising heartbeat moves through shifting waves.](assets/heartbeat.svg)

[LinkedIn](https://www.linkedin.com/in/anchaltk/) · [KitchenIQ](https://github.com/anchal-kakadia/kitchen-iq/tree/release/v0.1.0) · [LeetCode](https://leetcode.com/u/Anchal_kakadia/)

I’m Anchal. I build backend systems at Vitelis and data tools at NC State. The tools I use keep changing, but I keep coming back to one question. **What happens when the system gets it wrong?**

Outside work, I play pickleball, run, sing, dance and cook. Cooking is the hobby that followed me back to my laptop.

## What can I make before the spinach goes bad?

That’s the question behind **[KitchenIQ](https://github.com/anchal-kakadia/kitchen-iq/tree/release/v0.1.0)**, the iOS app I’m building. You take a grocery photo, correct what the app missed and plan meals around what you already have.

One problem I had to solve was what happens if your phone loses signal right after you save two cartons of milk. You tap again. Do you now have four?

[PostgreSQL locks the scan](https://github.com/anchal-kakadia/kitchen-iq/blob/release/v0.1.0/supabase/migrations/20261024010000_grocery_scans.sql) while it saves the batch. A retry returns the original result. You still have two cartons. [See the test](https://github.com/anchal-kakadia/kitchen-iq/blob/release/v0.1.0/supabase/tests/database.mjs#L98).

## Two other questions I work on

**When do two company records refer to the same business?**  
As an Associate Software Engineer at **Vitelis**, I built a matching workflow that compares domains and company names and sends uncertain matches to a person for review. I also work on access controls and audit logging across tenants.

**Can we trace a packing-line scan back to a field?**  
As a Full Stack Developer at **NC State’s EnBiSys Lab**, I built an order-planning tool that mapped 98.9% of 3.2 million items to field groups in a local test using five days of data. I also build Python pipelines and React dashboards for researchers and industry partners.

<details>
<summary>More about my background and team projects</summary>

I earned my MS in Computer Science at NC State. I work mostly with Python, TypeScript, PostgreSQL, FastAPI, Node.js and React.

- [J-TRACKER](https://github.com/anchal-kakadia/J-TRACKER) · An NC State team project for tracking job applications and comparing résumés with job descriptions.
- [MyCookBook](https://github.com/anchal-kakadia/MyCookBook) · A separate team project for scheduling meals, scaling recipes and building shopping lists.

</details>
