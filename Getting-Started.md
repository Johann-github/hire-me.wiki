# Getting Started
## Installation
Download the `hire-me.skill` file from the [latest release](https://github.com/Johann-github/hire-me/releases) and upload it in Claude under Settings > Skills.
Alternatively, copy the `hire-me/` folder from the repo into your Claude skills directory.
## Your First Application
Once the skill is installed, open a new chat and say something like:
"I want to apply for this job: [paste URL]"
"Help me write a cover letter"
"I need to apply for a position at [company]"
The skill will walk you through three phases:
## Phase 1: Profile Setup
On first use, the skill asks how you want to provide your data:
Import from an existing resume - Upload a .pdf or .docx and the skill extracts your info automatically. You confirm what it found and fill in the gaps.
Enter manually - The skill asks structured questions. Most are multiple choice, so you click rather than type. Things like name and address are free text.
Load saved profile - If you've used the skill before, it picks up where you left off.
You'll also be asked whether you want Word files or Canva output, and whether to include a photo in your resume.
After your basic data, the skill runs a short personality questionnaire (6 multiple-choice questions + 3 open ones). This determines how your cover letter sounds. Introverts get different phrasing than extroverts, planners sound different from improvisation types. Nothing is faked, the wording just matches how you actually work.
Your profile gets saved as a JSON file. Next time you apply somewhere, all your data is already there.
## Phase 2: Job Analysis
Paste the job posting URL. The skill reads the page, pulls out the requirements, and shows you a matching breakdown:
Direct matches - Where your profile fits exactly
Transfer matches - Where your experience applies even though it's from a different context
Gaps - What's missing, and how to deal with it honestly
You review this before any writing happens. If something looks off, you can correct it.
## Phase 3: Document Generation
The skill generates four outputs:
Cover letter (.docx) - Formatted for the target country, one page, tailored to the posting
Resume / CV (.docx) - Adapted layout and content based on country and your archetype
Application email - Short and professional, shown via the message compose tool
Portal short message - For "message to hiring team" fields in online applications
All Word files are fully editable. The skill runs quality checks before handing them to you, including page count verification, cliché detection, and consistency across documents.
## Tips
The more detail in your profile, the better the output. Vague tasks like "project coordination" produce vague cover letters. Specific results like "delivered a $500K upgrade 2 weeks early" produce good ones.
You can update your profile anytime. Just say "update my profile" and change what you need.
The skill remembers your personality analysis. You don't have to redo it for every application.