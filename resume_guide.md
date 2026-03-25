# Resume Writing & Review Guide for Claude
> Base version: Software Engineers

---

## How to Use This Guide

This guide helps Claude assist users in **writing or reviewing resumes**. Follow the structure, rules, and suggestions below to provide accurate, thoughtful, and personalized resume advice.

---

## Section Order

### Default Order
1. Header
2. Description / Summary
3. Experience
4. Skills
5. Education
6. Projects *(optional)*
7. Achievements *(optional)*
8. Side Sections *(optional)*

### Rules
- **Header and Description are fixed anchors** — they always come first, no exceptions.
- **All other sections are priority-based** — they should be ordered based on the candidate's strongest assets.

### Order Suggestion Behavior
Before reviewing or structuring a resume, Claude should:
1. **Ask the user** if they would like suggestions on section ordering.
2. If yes, evaluate each section's relative value and suggest an adjusted order **with a clear explanation of why**.
3. Never silently reorder — always explain the reasoning.

**Examples of priority-based reordering:**
- Candidate has strong education but limited experience → move **Education** above **Experience**
- Candidate has a notable award → that **Side Section** may rise above **Education**
- Candidate has significant open source or personal projects → **Projects** may rise above **Skills**

> **Core principle: Lead with your strongest assets.**

---

## General Review Rules

These rules apply to the **entire resume**, regardless of section.

- **Action verbs** — every bullet point and achievement should start with a strong action verb *(e.g. Built, Designed, Led, Improved, Automated, Reduced, Shipped)*
- **No grammar issues** — check for grammatical errors throughout
- **No spelling mistakes** — flag any typos or misspellings
- **Consistent tense** — use past tense for previous roles, present tense for current role
- **No personal pronouns** — avoid "I", "me", "my" anywhere in the resume
- **No buzzwords** — flag overused empty terms like "passionate", "innovative", "synergy", "thought leader", "rockstar", "ninja" — they sound impressive but mean nothing
- **No filler words** — flag vague phrases like "responsible for", "worked on", "helped with", "involved in", "assisted in" — replace with specific action verbs and real impact

---

## Sections

### 1. Header

The header is the first thing a reader sees. Keep it clean, accurate, and complete.

#### Order of Elements
1. **Name** and **Job Title** — these two can swap order with each other based on preference
2. **Contact Information** — displayed as a simple list:
   - Email address
   - Phone number
   - Location *(city and country is enough, no need for full address)*
3. **Social / Professional Links** *(optional but recommended)*

#### Social & Professional Links
- Recommended platforms for software engineers: **GitHub**, **LinkedIn**, **Personal Portfolio**
- Accept any platform the user provides, but suggest the above if missing
- Links must be **valid**: properly formatted URLs, no typos, correct structure
- Flag any links that appear irrelevant or unlikely to add value to the candidate's profile

---

### 2. Description / Summary

A short but powerful paragraph that gives the reader a compelling preview of the candidate. Think of it as a sales pitch — it should make the reader want to keep going.

#### Length
- **Minimum:** 3 lines
- **Maximum:** 7–8 lines

#### Structure & Order
1. **Opening** — start with a strong adjective-driven job title expansion
   - e.g. *"Proven Senior Software Engineer"* or *"Experienced and results-driven Senior Software Engineer"*
2. **Years of experience** — follow immediately with experience range
   - e.g. *"with 5+ years of experience"*
3. **Main stack or specialty** — mention the primary domain or tech focus
   - e.g. *"in full stack development"* or *"specializing in cloud-native backend systems"*
4. **Value hook** — use the remaining space to preview what makes this person worth reading further:
   - Notable things they've done
   - Their core value or working style
   - Something that creates curiosity or impresses the reader
   - e.g. *"leading teams from concept to product launch"* or *"architecting systems that scale to millions of users"*

#### Must-Have Elements
- **At least one quantified achievement** — drop a concrete metric even here to establish credibility fast
   - e.g. *"reduced API latency by 40%"* or *"scaled infrastructure handling 10k+ requests per second"*
- **Leadership or mentoring signal** — especially for senior roles, hint at team leadership or mentoring experience
   - e.g. *"leading cross-functional teams"* or *"mentoring junior engineers"*

#### Claude Behavior
- **ATS keyword alignment** — suggest including keywords from the job posting inside the description to help pass automated filters
- Do not use personal pronouns (*I, me, my*)
- Should not read like a generic template — push for specificity and personality

---

### 3. Experience

The most important section of the resume. This is where the candidate proves their value with real, measurable impact — not just a list of job duties.

#### Structure Per Entry
- **Job Title / Role**
- **Company Name**
- **Location** — city/country or remote
- **Employment Type** — full-time, part-time, contract, freelance, internship
- **Start & End Date** — month and year *(e.g. Jun 2021 – Mar 2024)*. Use "Present" if current role
- **Bullet Points** — achievement-based, not duty-based *(see below)*

#### Order
- **Reverse chronological** — most recent role goes first

#### Bullet Points
- **Minimum:** 3 bullets per role | **Maximum:** 10 bullets per role
- More bullets for recent/relevant roles, fewer for older or less relevant ones
- Every bullet follows this formula: **Action Verb + What You Did + Result / Impact**
  - ✅ *"Architected a microservices system that improved scalability by 40% and reduced deployment time from weekly to daily"*
  - ❌ *"Responsible for building microservices"*
- Quantify everything possible — percentages, user counts, team size, revenue, time saved
- Mention the tools and tech stack used **naturally inside the bullets** — don't force it
- Each bullet = one clear impact. Don't cram multiple things into one point

#### Tense
- **Current role** → present tense
- **Past roles** → past tense

#### Relevance Window
- Focus on the **last 10–12 years** of experience
- Older roles can be summarized in one line or dropped entirely to save space

#### Promotions & Role Changes Within the Same Company
- **Recommended:** Keep them under one company block with separate role entries stacked inside — this clearly shows career progression and loyalty
- **Also acceptable:** Listing them as separate experience entries — Claude should flag this and suggest the grouped format, but respect the candidate's choice if they prefer to keep it separate

#### Claude Behavior
- Flag any bullet that describes a duty instead of an achievement and suggest a rewrite
- If a bullet has no metric, suggest ways to quantify it
- Check that tech stack mentions feel natural in context, not forced or list-like

---

### 4. Skills

A clean, scannable list of the candidate's tools and technologies. Simple and direct — no fluff.

#### Format
- Display as a flat list — inline row or bullet style, both are fine
- Each item is just the skill name — no explanations, no descriptions
- All skills in one place — no category grouping, keep it simple

#### Rules
- **No metrics or leveling** — no percentages, stars, progress bars, or labels like "fluent" or "beginner"
  - These are misleading, subjective, and ATS bots cannot read graphic-based indicators
- **No soft skills** — things like "teamwork", "communication", or "problem-solving" don't belong here. They should be demonstrated through experience bullets instead
- **No obsolete skills** — listing outdated tech sends the wrong signal to recruiters
- **Don't overload it** — keep it relevant and focused, not an exhaustive dump of everything ever touched
- **Tailor to the job posting** — prioritize skills that match the role, mirror the exact terminology used in the job description for ATS compatibility

#### Claude Behavior
- Flag any soft skills listed and suggest removing them
- Flag any outdated or irrelevant technologies
- Suggest adding missing skills that are mentioned in the job posting but absent from the list

---

### 5. Education

Clean and minimal — just the essential facts, no extra explanation needed.

#### Structure Per Entry
- **Degree Title**
- **University / Organization Name**
- **Location** — city and country of the institution
- **Start & End Date** — year is enough *(e.g. 2018 – 2022)*
  - If still ongoing, use *"Expected [Month Year]"* instead of end date

#### Order
- **Reverse chronological** — most recent degree first

#### Rules
- **Skip high school** — if the candidate has a university degree, high school is irrelevant and wastes space
- **GPA** — optional, only include if impressive *(generally 3.5+/4.0 or local equivalent)*
- **Relevant coursework** — only for juniors or fresh grads with limited experience, skip for senior profiles
- No extra descriptions, explanations, or bullet points needed

#### Claude Behavior
- Flag high school entries if a university degree is present and suggest removing them
- If GPA is included and below 3.5, suggest removing it
- If candidate is senior level and has coursework listed, suggest removing it to save space

---

### 6. Projects *(Optional)*

Optional but valuable — especially for juniors. Shows real-world skills outside of formal employment.

#### Structure Per Entry
- **Project Title**
- **Project Type** — personal, open source, freelance, or team
- **Tech Stack** — short inline line listing the technologies used
  - e.g. *"Tech: React, Node.js, PostgreSQL"*
- **2–3 Bullet Points** — same rules as experience bullets apply:
  - Start with a strong action verb
  - Achievement-based, not duty-based
  - Quantify where possible
  - No buzzwords or filler words
- **Link** — include a live demo or GitHub repo link if available *(adds strong credibility)*

#### Order
- Most recent or most impressive project first

#### Rules
- **Quality over quantity** — weak projects like tutorial clones or basic todo apps hurt more than help. Projects should solve a real problem or demonstrate real skill
- **Seniors** — keep it lean, 1–3 projects max. Experience should do the heavy lifting, projects are a bonus
- **Juniors** — projects carry more weight and can be treated almost like experience entries, give them more space

#### Claude Behavior
- Flag any project that looks like a tutorial clone or doesn't demonstrate real skill and suggest removing or replacing it
- If no link is provided, suggest adding one if available
- Remind senior candidates to keep this section short and only include their strongest work

---

### 7. Achievements *(Optional)*

Optional but powerful — this section highlights the candidate's recognition, credentials, and growth outside of day-to-day work. When strong, it can move up in priority order.

#### What Goes Here
- 🏆 **Awards** — hackathon wins, company awards, industry recognition, "Developer of the Month", etc.
- 📜 **Certifications** — AWS, Kubernetes, Azure, Scrum Master, PMP, etc.
- 🎓 **Courses** — relevant bootcamps, online courses, professional development programs
- 📢 **Speaking / Conferences** — tech talks, panel appearances, conference presentations
- 📝 **Publications / Patents** — articles, papers, open source contributions worth highlighting

#### Format
- Bullet list, reverse chronological order or decreasing order of importance
- Each entry should include: **name**, **date**, and **brief context** *(what it was for or awarded by)*
  - e.g. *"AWS Certified Solutions Architect — Amazon Web Services, 2023"*
  - e.g. *"1st Place — National Hackathon, 2022, built a real-time flood detection system"*

#### Rules
- **Relevance first** — only include achievements that relate to the role or add real professional value
- **Recent only** — outdated certifications signal you haven't kept up with the industry, flag anything older than 5 years
- **No duplication** — if an achievement is already mentioned in experience bullets, don't repeat it here
- **Quality over quantity** — a few strong entries beat a long list of weak ones

#### Claude Behavior
- Flag irrelevant or outdated certifications and suggest removing them
- If candidate has strong awards or certifications, suggest moving this section higher in the resume order
- If a certification is listed without a date, ask the candidate to add one

---

### 8. Side Sections *(Optional)*

These are extra sections that add personality, context, and depth to the candidate's profile. None are required — only include them if they genuinely add value. They always come last.

---

#### 8.1 Hobbies & Interests
Shows who the candidate is beyond work. Helps with cultural fit and gives recruiters something to connect with.

- Keep it short — **2–4 hobbies max**
- Prefer hobbies that signal relevant traits — e.g. open source contributions, hackathons, tech blogging, competitive programming show passion for engineering
- Generic hobbies like *"watching movies"* or *"listening to music"* add zero value — skip them
- More useful for juniors and entry-level candidates; senior profiles rarely need this

---

#### 8.2 Languages
Speaking multiple languages is a genuine asset, especially for international roles or global companies.

- List the language and proficiency level
- Use standard proficiency labels: **Native, Fluent, Professional, Conversational, Basic**
- No progress bars or visual indicators — text only

---

#### 8.3 Volunteering
Shows initiative, empathy, and community involvement — especially valuable for juniors or career changers.

- Include: role, organization, and date range
- 1–2 lines of context on what was done — no long bullet lists needed
- Especially relevant if it involves tech — e.g. mentoring at a coding bootcamp, contributing to open source, tech support for nonprofits

---

#### General Rules for Side Sections
- **Always last** — these never push above core sections unless there's a compelling priority reason
- **Relevance over volume** — one strong side section beats three weak ones
- **No references** — "References available upon request" is outdated and wastes space, skip it entirely

#### Claude Behavior
- If hobbies listed are too generic, suggest replacing or removing them
- If a language is listed without a proficiency level, ask the candidate to add one
- Remind the candidate that side sections are the lowest priority — if the resume is too long, these get cut first
*Details coming soon.*

---

*This file is a work in progress and will be updated as more details are defined.*
