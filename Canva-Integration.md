# Canva Integration
The skill can generate your application documents through Canva instead of Word. This is optional and asked at the very start of the workflow.
## When to use Canva
Canva makes sense if you're applying in a creative field where document design matters: graphic design, marketing, startups, agencies. A well-designed Canva resume stands out in those contexts.
For everything else, Word (.docx) is the better choice. Here's why:
DIN 5008 compliance (Germany) requires specific margins, font sizes, and sender line formatting. Canva's web-first documents don't guarantee pixel-perfect compliance.
ATS systems (common in the US) parse Word files more reliably than Canva exports.
You can edit Word files locally without a Canva account.
Page count control is more precise in Word.
The skill recommends the right tool based on your situation. If you pick Canva for a German DIN 5008 application, it'll tell you that Word would be safer for format compliance.
## How it works
At the start of the workflow, you pick "Yes, use Canva" when asked about document creation.
The skill checks whether the Canva MCP server is connected to your Claude session.
If connected, it generates documents using Canva's design tools:
Cover letters use the "doc" design type
Resumes use the "resume" design type
Canva returns several design candidates. You pick the one you like.
The selected design gets saved to your Canva account for further editing.
## If Canva isn't connected
The skill will let you know and offer to connect it. If you don't want to set up the connection, it falls back to Word documents.
## Limitations
Canva designs may not match strict format requirements (DIN 5008, exact margin specifications)
Photo placement in Canva resumes may vary from the standard positioning
Canva requires an internet connection and a Canva account
The skill has less control over exact page breaks and spacing in Canva than in Word