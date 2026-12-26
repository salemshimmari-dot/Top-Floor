# Top Floor

**A billion people want the penthouse office. Only one gets it.**

Top Floor is a trivia climbing game you play in the browser. You start in the lobby as one applicant in a billion. Each right answer promotes you one floor up a skyscraper, from Intern to CEO and Chairman of the board, until you reach the penthouse as a **Billionaire**.

It's one HTML file with no build step, no server and no tracking.

## How to play

1. Click **Take the elevator**.
2. On each floor, pick one of two topics, or choose the **Mystery box** for 1.5× pay.
3. Answer before the clock runs out. A right answer earns salary and a promotion.
4. A wrong answer or running out of time is a strike. Three strikes and you're fired.

You can click an answer or press the **A, B, C** or **D** keys. For word scrambles, type the word and press Enter.

## Features

- **17 topics.** Science, Nature, Space, History, Arts and books, Screen and music, Sport, Food and drink, Human body, World, Inventions, True or false, Capitals, Elements, Quick maths, Word scramble and Timeline.
- **Fresh questions every run.** Capitals, Elements, Quick maths, Word scramble and Timeline questions are generated on the fly. The rest come from about 175 hand-written questions. The game remembers which ones you've seen and holds them back until you've been through the others.
- **Harder as you climb.** Floors 1–5 are easy, 6–10 medium and 11–15 hard.
- **Salary and streaks.** Fast answers and answer streaks pay more.
- **Express elevator.** Every fourth right answer in a row skips you up an extra floor.
- **Boss rounds** on floors 5, 10 and 15. Each one is three quick questions, and you need two right to pass.
- **Break room shop.** After each boss, spend your salary on:
  - Hire a lawyer: win back a strike.
  - Cut two: remove two wrong answers.
  - Delegate: swap the question for a new one.
  - Flexible deadlines: more time on every question.
  - Golden parachute: your next mistake costs no strike.
- **Office events.** Random surprises between floors, such as bonuses, audits, a broken coffee machine, a reorg, office bets and team-building quizzes.
- **Your best runs.** The end screen shows your stats and your top runs on that device.

## Run it locally

Download or clone this repository and open `index.html` in any modern browser. It works offline, but without internet it uses a fallback font.

## Put it online for free

**GitHub Pages:** go to this repository's **Settings → Pages**, set the source to **Deploy from a branch**, pick `main` and `/ (root)`, and save. The game will be live at `https://<username>.github.io/Top-Floor/` within a minute or two.

You can also drag the folder into [Netlify Drop](https://app.netlify.com/drop) or Cloudflare Pages.

## Privacy

Top Floor collects nothing. There are no accounts, forms, analytics or cookies. Best runs and seen questions are kept only in the player's own browser (`localStorage`) and never leave it. The only outside request is for the fonts, which load from Google Fonts.

## Built with

Plain HTML, CSS and JavaScript, with fonts from [Google Fonts](https://fonts.google.com/): Big Shoulders Display and Inter.
