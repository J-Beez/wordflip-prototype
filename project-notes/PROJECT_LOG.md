# Project log

Keep this up to date as you go — a few lines per work session is enough. It's much harder to reconstruct at the end.

**Team name:** John (solo)
**Startup name:** WordFlip
**Live site link:** https://j-beez.github.io/wordflip-prototype/

---

## Work sessions

I used Claude as my AI assistant instead of Copilot. I mostly talked to it by voice-to-text.

### Session 1 — Nov 26 (about 8:20–9:00 pm) — driver: John

- **Goal for this session:** Build a first version of my first idea: a free travel website that plans a whole trip around your budget.
- **Key prompts we gave the AI:**
  1. "Help me do my term project… My idea is a travel website, free for everyone, for tourists and travelers… It should be as simple as putting in a date with a budget of $800 and able to make a full estimate… flight tickets, hostels, volunteering or work opportunities, food, insurance, vaccines… A feature: no cheap flights from Moncton to Tokyo, so book Moncton to Vancouver, then Vancouver to Tokyo, and save money… travelers can add new spots… separate my services if the customer wants only tickets, only hostels, only volunteering."
  2. Answered its questions about my customer, money, network effects, copying, cloud and risks.
- **What worked:** The trip planner, the "cheaper route" box (example: Moncton → Halifax by bus, then fly), the cheapest days near your date, the "flights only / stays only / volunteering only" buttons, a page where travelers post spots, and a "How it grows" page.
- **What broke, and how we fixed it:** With the default $800 budget, zero trips fit. The fake flight prices were too high. We lowered the sample prices and added Québec City as a close-to-home trip. A spot I posted didn't show up in the Tokyo plan in Tourist mode. That's because tourist plans list the big attractions first. We left it, since spots with more upvotes show up more.
- **Committed?** No. This version stayed as a file. I switched ideas in Session 2.

### Session 2 — Nov 26 (about 9:00–9:30 pm) — driver: John

- **Goal for this session:** Try a second idea that fits my language passion better: flashcards.
- **Key prompts we gave the AI:**
  1. "I want to create flashcards for English and Spanish words. You click it and it switches over to the English version… categories like greetings, swear words, goodbyes, what you'd hear at work… and I could add my own words to the categories."
  2. "This is for every language, I just used Spanish as an example."
- **What worked:** Five languages (Spanish, French, Portuguese, Italian, German), plus a way to add any language. Decks for Greetings, Goodbyes, At work, Travel and Swear words. Tap-to-flip cards, "Got it / Still learning", a "Write it down" box that checks your answer, a "Hear it" button, adding your own cards and decks, a Community page, and a How it grows page.
- **What broke, and how we fixed it:** The AI changed some quote marks in the text and the whole site stopped working (blank page). It switched them to curly quotes and the site came back. We also hid the swear-word deck behind a "Show swear words (18+)" switch, so it's not the first thing people see.
- **Committed?** No. I tested both sites and picked WordFlip on Nov 27.

### Session 3 — Nov 27 (about 3:55–4:25 pm) — driver: John

- **Goal for this session:** Put WordFlip online with GitHub Pages.
- **Key prompts we gave the AI:**
  1. "I have GitHub now, can you take over my computer and do #1 for me" (upload the site and turn on Pages).
  2. "My teacher gave me a template on Moodle, look at it" (it's dmattie/ai-to-startup-template).
- **What worked:** Made my repo from the class template, replaced the template's index.html with WordFlip, kept the template's student-prototype footer sentence, turned on GitHub Pages and checked the live link at phone size.
- **What broke, and how we fixed it:** My GitHub account was brand new, so it had no class repo. Before we found the template, the AI made an extra repo called "wordflip" that I don't use. The AI also couldn't save the file onto my computer to upload it. So it pasted the code straight into GitHub's editor, checked that it matched the original exactly, and deleted a leftover line from the template.
- **Committed?** Yes. Commit message: "Replace template with WordFlip flashcard site"

### Session 4 — Nov 27 (about 4:30 pm–) — driver: John

- **Goal for this session:** Write the business case.
- **Key prompts we gave the AI:**
  1. Answered its 7 questions by voice (customer, money, what IT changes, network effects, copying, cloud, risks).
  2. "Make a Word document out of this… just leave number 2 and 5 with a question mark, I'll do it myself."
- **What worked:** It pointed out my weak spots (my copying answer was too weak, and Quizlet and Anki already let people share decks). It put my answers into a Word doc in my own words.
- **What broke, and how we fixed it:** I first said there was "no risk" because we don't collect information. That's not true for a real version with accounts and people posting cards, so I added real risks.
- **Committed?** Yes. Commit message: "Add WordFlip business case"

### Session 5 — Nov 27 (about 8:00–8:20 pm) — driver: John

- **Goal for this session:** Get the business case closer to 1,500 words and finish everything before submitting.
- **Key prompts we gave the AI:**
  1. Answered by voice: the problem my students have, my VRIN test, renting a database and hosting, and all 5 parts of the value chain.
  2. Answered by voice: how my advantage grows over time, and what I'd do about leaked emails and wrong translations.
- **What worked:** The business case went from about 700 words to about 1,280.
- **What broke, and how we fixed it:** I didn't know what a "value chain activity" was. The AI explained the 5 parts with a pizza shop example, and then I answered each one for WordFlip.
- **Committed?** Yes. Commit messages: "Add problem, VRIN test and cloud details to business case", "Add value chain to business case", "Add copying and risk answers to business case"

---

## Things that broke (running list)

| Date | What went wrong | What we tried | What finally fixed it |
|---|---|---|---|
| Nov 26 | Travel site: $800 budget showed zero trips | Looked at the cost breakdown: flights alone were about $700 | Lowered the sample prices and added Québec City |
| Nov 26 | My posted spot didn't show up in a Tourist plan | Tested Traveler mode, where it did show up | Kept it: spots with more upvotes show up more |
| Nov 26 | WordFlip went blank after the AI edited some text | Ran the site again to find the error | Straight quote marks were breaking the code, so it used curly quotes |
| Nov 27 | No class repo on my new GitHub account | Made a plain repo first (extra "wordflip" repo) | Found my teacher's template and used "Use this template" |
| Nov 27 | Couldn't upload the file from the AI to my computer | Tried saving it to my Downloads folder | Pasted the code into GitHub's editor and checked it matched exactly |
| Nov 27 | Language buttons show "ES / FR" instead of flags on my laptop | Checked it on a phone-size screen | Not a bug: Windows doesn't show flag emojis, phones do |

## What a real version would need

Everything we wanted but faked or left out — real logins, a real database, payments, security, moderation, an app, staff, etc. For each one, say **why** it's needed and roughly **how hard or expensive** you think it would be.

| Feature we faked or skipped | Why a real company would need it | How hard / expensive? |
|---|---|---|
| Real accounts and logins | Right now your cards only save in one browser. Clear it or switch phones and they're gone | Medium. A login service can be rented, but then we hold people's emails and have to protect them |
| A shared database | Community cards and upvotes are fake. Other people can't actually see what you post | Medium. A cloud database costs a little per month at first, more as users grow |
| Moderation of posted cards | Anyone could post hateful, fake or off-topic cards | Hard. Needs rules, a report button, and people (or me) to check posts |
| Native speakers checking translations | A wrong or rude translation could embarrass someone at work | Hard. Needs volunteers or paid checkers for every language |
| A real age check for the swear deck | A checkbox doesn't stop kids | Medium to hard. Real age checks are tricky and can collect personal info |
| Tutor tools (decks just for my students) | My main customers are tutors and their students | Medium. Needs accounts, groups and sharing |
| A phone app | Most people study flashcards on their phone | Hard and expensive. Separate apps for iPhone and Android |
| Ads | The only way it makes money later | Easy to add, but ads can track users and make the site worse |

## Reflection (fill in at the end)

1. What surprised you most about building software with AI?
   One thing that actually surprised me was how easy this all was, and it took almost no time at all. The speed surprised me. I built two completely different websites in under a night. I started with a travel website that makes a complete budget for travelers and tourists. Then I moved to a language learning app, because I'm already teaching students and I have more experience in that than in travel. Travel is something I really want to do, but I know languages better. Choosing between the two was pretty cool.
2. Which parts were easy, and which were hard? Why do you think that is?
   Building the two websites was the easy part, and it was cool. A hard part was when the AI broke the site with quote marks, and the whole page went blank until it was fixed.
3. If a competitor had the same AI tool, how long would it take them to copy your site?
   A big company could copy me as fast as they want. But WordFlip is really a website for my community. I'm a tutor, so it's really for my students, and other people can join if they want. A big company could copy the website, but they can't copy the relationship I have with my students.
