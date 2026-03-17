# FAQ
## Can I use this for applications in any country?
The skill has built-in support for Germany, Austria, Switzerland, USA, Canada, UK, Ireland, France, Spain, Italy, Netherlands, Scandinavia, Japan, Australia, New Zealand, and the Middle East. For other countries, it researches the local standards online before writing. So yes, any country should work, though the built-in ones produce the most reliable results.
## Does the skill store my personal data anywhere?
Your profile is saved as a local JSON file (`profile.json`). It stays on whatever system is running the Claude session. It's not uploaded anywhere, not shared with anyone, and the repo's `.gitignore` explicitly excludes it from version control.
## I already have a resume. Do I have to re-enter everything?
No. Upload your existing resume (PDF or Word) at the start and the skill extracts your data automatically. You confirm what it found and only fill in whatever was missing.
## Can I apply for multiple jobs without redoing my profile?
That's the whole point of the profile system. Set it up once, then just paste a new job URL each time. The skill tailors the cover letter, resume, and email to each specific posting using your existing profile.
## What if I'm changing careers?
The skill has a dedicated archetype for career changers. It'll address the switch openly, find the transferable skills in your background, and spend the majority of the cover letter explaining what you bring from your old field to the new one. It won't try to hide the career change.
## What about employment gaps?
The profile has a career_context section where you can note gaps and their reasons. The skill frames them factually and without apology. A job loss becomes "the position was restructured after the acquisition." Parental leave is stated as-is. The rule is always: one sentence on what happened, then move on to what you bring.
## The cover letter sounds too formal / too casual. Can I adjust?
The tone is driven by your personality analysis and the target country's conventions. If it still doesn't feel right, tell Claude what you'd like changed. The skill generates Word files specifically so you can adjust things yourself.
## Can I use this without the humanizer skill?
Yes. The humanizer makes texts sound more natural by catching AI writing patterns, but the skill works without it. The output will just be less polished in terms of language naturalness.
## Does it work with Claude Code?
Yes. The skill follows the standard SKILL.md format and works in both Claude.ai and Claude Code.
## Can I contribute?
Pull requests are welcome on GitHub. The most useful contributions are new country formats, improved transfer match examples, or new archetype strategies. Bug reports and suggestions go to the Issues tab.
## Is this free?
Free for personal use. The license is CC BY-NC-SA 4.0, which means you can use, share, and modify it for non-commercial purposes as long as you give credit and keep the same license. Selling it or building a paid product around it is not allowed.