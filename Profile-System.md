# Profile System
The profile is a JSON file that stores everything the skill needs to know about you. It gets created once and reused for every application.
## What's in the profile
## Personal data
Name, address, email, phone. Optionally date of birth, nationality, and marital status (depends on the target country, the skill knows when to include what). For tech applicants or US/UK applications, LinkedIn, GitHub, and portfolio URLs are also stored.
### Work authorization
If you're applying abroad or hold a visa, the profile tracks your authorization status, whether you need sponsorship, and any details like visa expiry dates. For US applications, this becomes a line in your resume header. For EU applications within the EU, it's usually not needed.
### Education
All your degrees and qualifications. The skill handles everything from a German Hauptschulabschluss to a PhD, including international equivalents like B.Tech or Diplom (FH). Each entry has dates, institution, field, and optionally grades and details.
### School activities
Only relevant if you're a school leaver applying for an apprenticeship. Stores favorite subjects, grade highlights, clubs, school internships, and volunteer work. These fill the CV since you don't have work experience yet.
### Work experience
Your job history. For each position: company, city, industry, role, date range, 3-5 core tasks, and notable achievements. Achievements with numbers ("reduced costs by 15%") work much better than generic descriptions ("responsible for cost management").
### Projects
For graduates and tech applicants. Stores academic projects, personal projects, hackathons, etc. with technologies used and measurable results. These fill the gap when you don't have much work history.
### Skills
Technical skills, languages with proficiency level, and driver's license if relevant.
### Personality
The results of the personality questionnaire. Communication preference (written vs. verbal), work style (solo vs. team), presentation comfort, planning style, focus type, deadline behavior. Plus your self-described strengths, what colleagues would say about you, and what you find challenging. See [Personality Analysis](https://github.com/Johann-github/hire-me/wiki/Personality-Analysis) for how this shapes the output.
### Career context
Why you're looking for a new job, what kind of move this is (advancement, career change, relocation, reentry, first job), and any employment gaps with their reasons. This feeds directly into how the cover letter addresses your situation.
### Application preferences
Target positions, salary expectations (with currency), earliest start date, location preferences, and exclusion lists for industries and companies you don't want to apply to. The skill checks job postings against your exclusions before writing anything.
### Importing from an existing CV
If you already have a resume, you can upload it (.pdf or .docx) and the skill extracts what it can. It shows you the result and asks for confirmation. Fields the CV doesn't cover (personality, preferences, career context) get asked separately afterward.
### Updating the profile
Tell Claude "update my profile" or "I changed jobs" or similar. The skill loads your saved profile, shows a summary, and lets you edit specific sections without redoing everything.
### Privacy
The profile is saved locally as `profile.json`. The `.gitignore` in the repo excludes it from version control, so it won't accidentally end up on GitHub if you're working in the repo directory.