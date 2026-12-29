[![Anchal Kakadia, full-stack software engineer. A career line drawn like a Git history, ending in two current roles.](assets/career.svg)](https://anchal-kakadia.github.io)

I’m a full-stack software engineer working in two roles: **Full-Stack Developer at NC State’s EnBiSys Lab** and **Associate Software Engineer at Vitelis**. I build the screen, the service behind it and the data underneath, and use AI where it helps.

**[See my portfolio](https://anchal-kakadia.github.io)**, where you can try the demos, search for a skill or interview me.

[Résumé](https://anchal-kakadia.github.io/Anchal_Kakadia_Resume.pdf) | [LinkedIn](https://www.linkedin.com/in/anchaltk/) | [Email](mailto:kakadiaanchal8@gmail.com)

## Experience

### NC State EnBiSys Lab, Full-Stack Developer (Research Assistant)
October 2025 to present

- **Live dashboards:** Built React and Express views of packing-line camera data for 65 researchers and stakeholders. A metric stays hidden until both belts have at least 100 scans.
- **Safety checks for AI-written SQL:** Rebuilt a Python validator that checks each query before it runs. It blocked all 47 restricted test queries and accepted all 35 valid ones.
- **Order planning:** Made one tool work for two farms and matched 98.9% of 3.2 million camera records to field groups in a five-day sample. Tested locally, not rolled out yet.
- **Load testing:** Built a vLLM backend and a ten-user test runner. With a teammate, traced 4,585 requests and found the development database was the bottleneck, not the GPU.

### Vitelis, Associate Software Engineer
June 2026 to present

- **Product features:** Built an interactive board in Next.js and TypeScript with drag-and-drop and inline editing.
- **Speed without old data:** Added caching and prefetching, with a person’s own latest edit always ahead of the cached copy.
- **Safer releases:** Set up a separate Supabase staging environment, and worked on PostgreSQL migrations with rollback scripts.
- **Customer onboarding:** Main contact for a customer, from requirements to a working portal prototype.

### Earlier

- **Tailon Labs, Software Engineering Intern, May to July 2025:** Built a real-time voice agent with WebSockets and Web Audio, and integrated Plaid into a React and Express app with over 500 users.
- **MahiTech, Android Software Engineer Intern, January to May 2024:** Built a Java checkout app that kept taking orders offline with Room, then synced through Firebase.

## My project: [KitchenIQ](https://github.com/anchal-kakadia/kitchen-iq)

I’m building an iOS app that turns grocery photos into editable pantry records and ranks recipes using household preferences, ingredient quantities and expiry dates.

- **Photo recognition:** My [FastAPI pipeline](https://github.com/anchal-kakadia/kitchen-iq/blob/release/v0.1.0/service/kitchen_iq/vision.py) uses OpenAI vision to identify products and read labels. [Pydantic validation](https://github.com/anchal-kakadia/kitchen-iq/blob/release/v0.1.0/service/kitchen_iq/schemas.py) distinguishes printed dates from estimates and flags uncertain items for review.
- **Safe saves:** A [PostgreSQL transaction](https://github.com/anchal-kakadia/kitchen-iq/blob/release/v0.1.0/supabase/migrations/20261024010000_grocery_scans.sql#L114) locks the scan row before saving the confirmed batch. [Tests](https://github.com/anchal-kakadia/kitchen-iq/blob/release/v0.1.0/supabase/tests/database.mjs#L90) cover retries, rollback and household isolation.
- **Tests:** 184 automated checks cover the app, the service and the database, with about 82% line coverage in the app and the service.

[Explore the source](https://github.com/anchal-kakadia/kitchen-iq/tree/release/v0.1.0) | [Meal ranking](https://github.com/anchal-kakadia/kitchen-iq/blob/release/v0.1.0/service/kitchen_iq/meals.py) | [Vision tests](https://github.com/anchal-kakadia/kitchen-iq/blob/release/v0.1.0/service/tests/test_scans.py)

## Technical skills

| Area | Technologies |
| --- | --- |
| Backend and data | Python, SQL, FastAPI, Node.js, Express, PostgreSQL, Supabase, Azure |
| Web and mobile | TypeScript, JavaScript, React, Next.js, React Native, Expo, Java |
| AI and testing | OpenAI vision, vLLM, Pydantic, pytest, Jest, Docker, GitHub Actions |

## Education

- **Master of Computer Science**, NC State University, May 2026, GPA 3.7
- **Bachelor of Technology in Computational Science**, Navrachana University, May 2024
