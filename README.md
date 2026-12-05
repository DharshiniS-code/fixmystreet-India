# FixMyStreet India

An AI-powered civic complaint website for India. A citizen reports a local problem, and the system finds the right government office, writes a formal complaint letter, and helps the citizen send it.

Built for the **Homingo Hackathon (Hack Days)**, domain: **Automation**.

**Live website:** https://dharshinis-code.github.io/fixmystreet-India/

## The problem

In India, many people see potholes, drainage overflow, open drains or garbage left after public events (festivals, conferences, functions). But they do not know which office to contact or how to write a proper complaint. So the problem stays.

## Our solution

The citizen fills one simple form. Everything else is automated:

1. The citizen chooses state, district and problem type, uploads a photo, and adds the location.
2. The website sends the details to an automation flow built in n8n.
3. Olostep searches the web and finds the correct office name, email and phone number for that district.
4. An AI model looks at the photo and writes a formal complaint letter with the office contact inside.
5. The website shows the letter and fills in the office email automatically.
6. The citizen presses one button, and their own email app opens with the letter ready to send. Because the email goes from the citizen's own account, the office replies directly to the citizen.

## Problems covered

- Pothole
- Drainage overflow
- Open drain
- Garbage after a public event (festival, conference, function)
- Other (the citizen types their own problem)

## Tech stack

- **Website:** HTML, CSS and JavaScript (single file, hosted on GitHub Pages)
- **Automation:** n8n Cloud (webhook, Olostep step, AI letter step)
- **Finding the right office:** Olostep (web search and answers API)
- **Letter writing and photo understanding:** AI model inside n8n

## How the flow works

Website form -> n8n webhook -> Olostep finds office contact -> AI reads photo and writes letter -> letter and office contact returned to website -> citizen sends from their own email app

## How to try it

1. Open the live website link above.
2. Choose Tamil Nadu, then Madurai, then a problem such as Drainage overflow.
3. Upload any photo, type a location, and press the button.
4. Wait about a minute. The letter and the office contact appear.
5. For testing, type your own email in the office email box, not the real office.

## Privacy and safety

- No email is sent automatically. The citizen always reviews the letter and sends it from their own email app.
- API keys are stored inside n8n and are not in this repository.

## Future work

- Tracking updates and automatic reminders if the office does not reply
- More states and districts
- Tamil and other Indian language support
- Automatic photo attachment

## Built by

**Dharshini S** - Team Leader
Team Members:
-Vivetha P
-Santhosh Kumar L M
-Vasudharini B K
