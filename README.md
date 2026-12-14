# Boltli: a case study

Boltli is a native learning app that turns the real situations in your life into short, game-like lessons. You tell it what you need to do, like ordering orange wine in Mexico City and talking grapes with the sommelier, and it builds a challenge for that moment: a Lesson of quick rounds, then a Roleplay with a character from that scene.

I directed and built Boltli with Claude Code, and Claude also runs inside the app itself. It writes every lesson for the person using it, in real time, and plays the characters they talk to. No two learners get the same course. It went from first commit to a build my testers could open on their phones in three days, and it has shipped to testers week after week since.

<p align="center">
  <img src="media/lesson.webp" width="300" alt="Boltli from the Today tab: a flight through the storm to Challenge 1's Lesson, its card and the challenge page, then the Lesson's rounds (matching words, a picture round, listening, fill the blank, build the sentence, speaking, a longer listening round and the Lightning Round), the celebration, and back to Today, which flies on to the Roleplay">
</p>
<p align="center"><sub>The current app, recorded in a phone simulator on December 14 at real speed. It opens on the Today tab, plays one Lesson with every answer right, and flies on to the Roleplay. <a href="media/lesson.mp4">Watch it as a video</a>.</sub></p>

## At a glance

| | |
| --- | --- |
| **What** | A native learning app, personalized for each learner in real time by Claude. 40 languages, plus a course on using AI in everyday life. |
| **My role** | Product lead and designer. I set the direction, wrote the plans, made every product and design call, and reviewed each build on my phone. Claude Code wrote and tested the code. |
| **Timeline** | First commit on November 4, 2026. A tester build was live on November 6. Accounts and saved progress reached testers on December 6. The first TestFlight build went up on December 9. |
| **Built with** | Expo and React Native, Reanimated, Skia, a small server on EAS Hosting, Supabase for accounts and saved progress, and Claude models for writing lessons and playing Roleplay partners. |
| **Status** | Private beta with invited testers, in Expo Go and TestFlight. The code stays private. This repo is the write-up. |

## Why I built it

Most learning apps weren't made with adults in mind. They lean on cartoon characters and childish graphics, and they teach the textbook version of a subject, in the same order, to everyone. None of it felt relevant to my life.

Apps like Duolingo are great at the basics, but they teach them in textbook order. If I want the Spanish I'll actually use at dinner next week, I have to work through every noun and conjugation first. I wanted learners to skip the fixed path and learn exactly what they need, exactly when they need it.

That's the premise of the whole platform: depth of personalization. Not just picking an avatar, a username, a language or whether to practice speaking, but making every lesson about exactly what the learner is trying to do.

What I set out to build:

1. **Personal all the way down.** Everything from what you learn to how you learn it. Learners set their own goals in their own words, and the AI builds custom lessons around them in real time.
2. **Learning as a game.** A lesson can be one quick round or a longer session. Streaks, XP and small celebrations make people want to come back tomorrow.
3. **An app that feels like yours.** Learners shape the look and feel, from a theme pulled from their own photos to the companion who cheers them on. When an app feels like something you made, you're comfortable in it, and you come back. It's stickier.
4. **Not just languages.** Boltli is powered by AI from the ground up, so it can grow into any subject AI can build a custom lesson and a grading rubric around. Languages came first.
5. **A finish that feels truly native,** because polish is what keeps people coming back.

### Why "AI for Your Real Life" came next

Teaching everyday people to use AI well is a problem no one has really solved. The companies making these tools mostly leave people to figure out how to prompt them on their own. A whole market of courses has popped up, and new plugins, connectors and tools arrive every week, so the gap keeps growing. There still isn't a simple way for a regular person to learn how to use AI, get better at it, and see how it helps in daily life, without it feeling like going back to school or reading documentation.

So the second course teaches exactly that, the same way Boltli teaches a language. It's built around the learner's own tasks, a few minutes at a time, and it's meant to be fun and encouraging.

## What it does

- **Your goals become challenges.** A learner describes the real situations they want to handle. Each one becomes a challenge: a Lesson with key phrases, short notes and about eight rounds, then a Roleplay set in that exact situation.
- **Today is a path you fly through.** The day's steps sit along a path in a 3D storm. You pull the world toward you to fly from one step to the next, and the next step is always the one in front of you.
- **Encore brings words back.** Words from every finished Lesson return on a schedule, so they stick before they fade.
- **No fixed path.** There's no textbook order to work through. Learners jump straight to whatever they need right now, and add new goals whenever life brings one.
- **More than languages.** Boltli teaches the 40 languages Duolingo offers, each in the variety the learner picks (Mexico City or Madrid Spanish, for example). Its first non-language course, "AI for Your Real Life," turns the Roleplay into a challenge: the companion plays your AI assistant, and you uncover the hidden goals by writing better prompts.
- **Five levels in every course,** from Beginner to Boss level.
- **A game first.** Rounds with their own names (Missing Link, Wordsmith, Earshot, Snapshot, Match Point, Lineup, Mic Drop and a timed Lightning Round), plus XP, streaks, streak passes, combos and a weekly streak view.
- **Speaking that hears the right language.** In Boltli's own build, the phone's speech recognition listens in the language you're learning. Every speaking round can be skipped with no penalty.
- **Your progress follows you.** Learners sign in with Apple or an email code, with Google coming in the next build. Progress saves to their account and comes back on any phone. Photos never leave the phone.
- **It looks like you.** Add a few photos and the whole app re-themes from their colors. Pick a companion (a boxer, a red panda or a lemur) who cheers you on through every answer, an animated orb as your own avatar, and a sound pack.

## Screens

| Set up | | | |
| :---: | :---: | :---: | :---: |
| <img src="media/screens/01-welcome.webp" width="190" alt="Welcome screen with the companion and the Boltli logo"> | <img src="media/screens/02-goals.webp" width="190" alt="Describing your goals in your own words"> | <img src="media/screens/03-photo-theme.webp" width="190" alt="Choosing a theme made from your photos"> | <img src="media/screens/04-save-progress.webp" width="190" alt="Creating an account at the end of onboarding"> |
| Welcome | Your goals | Theme from your photos | Save your progress |

| Learn | | | |
| :---: | :---: | :---: | :---: |
| <img src="media/screens/05-today.webp" width="190" alt="Today: a Lesson done, its Roleplay next on the path"> | <img src="media/screens/06-challenge.webp" width="190" alt="A challenge built from a goal, with its Roleplay goals and key phrases"> | <img src="media/screens/07-right-answer.webp" width="190" alt="A right answer, with the companion on the answer panel"> | <img src="media/screens/08-roleplay.webp" width="190" alt="Roleplay with a sommelier"> |
| Today, a path you fly through | A challenge from your goal | A right answer | The Roleplay |

| Keep going | | | |
| :---: | :---: | :---: | :---: |
| <img src="media/screens/09-celebration.webp" width="190" alt="The celebration after a lesson"> | <img src="media/screens/10-dashboard.webp" width="190" alt="Dashboard with stats and the streak week"> | <img src="media/screens/11-ai-roleplay.webp" width="190" alt="The AI course Roleplay, where the companion is your AI assistant"> | <img src="media/screens/12-photo-theme-app.webp" width="190" alt="The Challenges tab in a theme made from photos"> |
| Lesson finished | Dashboard | AI for Your Real Life | The whole app in your theme |

## How I worked with Claude Code

I'm not an engineer, so I ran Boltli the way I run any product, with Claude Code as my engineering partner.

- **I start from a half-formed idea and prototype it on my phone.** I describe what I want in plain language, often a feeling more than a spec, and look at a working version the same day. Today began as one line: the idea of Duolingo's path, never its look. The first version was flat. My reaction to it ("it feels like you're in the world... and you zoom from one activity to the next") turned it into a 3D path you fly through. The flat path reached testers on November 25, and the 3D one the next day.
- **I write the plan before any code changes.** Bigger work starts as a written plan: the context, my decisions and why, what learners will see, how it works, what only I can do, the order of work and how we'll check it. Accounts went from one sentence ("each lesson build is an API call we pay for") to a plan, then to a series of small batches, each one reviewed before the next.
- **Every piece of work is a ticket, and every release is documented.** Work is tracked on a Jira board, from Backlog to In QA to In Preview. Each change records what changed, what a learner will notice, why, and how it was checked. Each release gets a line in a release log, so anyone, person or agent, can pick up the work cold.
- **I review everything on the device.** Every visible change goes onto my phone. We also built a tool that captures every screen and state from the simulator into one review page, so I can comment on the whole app at once.
- **One source of truth for design.** A living design system page lists every text style, gap, corner, color, symbol and shared component by its code name. When I change a value there, the app follows.
- **I keep a running record of decisions.** Each product and design call goes into a rules file that every working session reads, so the same decision never has to be made twice.
- **I own the tradeoffs.** Which models to use, what each lesson may cost, what stays free, what waits for a later release, and what the app is allowed to say.

## Research and testing that changed the product

- **"I don't know what to do next."** A tester said this about Home. Now one card is always the next task, with the main button's glowing edge, and the rest sit under Next Up and Completed. Learners can still go in any order.
- **Spanish that came out as English.** A tester's spoken Spanish was typed as English, because keyboard dictation listens in the keyboard's language. That's why Boltli got its own build, with speech recognition that listens in the course's language.
- **Lessons that were too easy.** I'm not an engineer, and I got all but one right at the AI course's top level. A lesson that easy teaches nothing. That started the work on harder lessons below.
- **Where onboarding loses people.** Industry research shows most people who leave onboarding leave on the first screens, and that moving sign-up later helps. So Boltli asks for an account only at the end, once the learner has set goals, picked a look and met their companion.
- **Streaks that don't scare beginners off.** Duolingo found that a streak tied only to a daily goal kept new learners from starting one. In Boltli, a day counts once you finish anything, or once you reach the daily XP goal, whichever comes first.

## Experiments: harder lessons, measured

The goal was harder lessons in the right way. A round should be hard because its wrong options are mistakes a real learner makes, never because its words are obscure, and the right answer should never stand out as the longest or most careful option. Each level has its own target for how often learners get a round right on the first try.

- **A cheating check.** A small model reads only a question's options, without the lesson. If it can still pick the answer, the round gives itself away.
- **An accuracy check.** Another small model reads each round with its answer key and flags a wrong key, a second right answer, or a wrong option that's actually correct.
- **Before and after.** To test a change to how lessons are written, we generate lessons for each course and level, run both checks, and compare the results with the change and without it.
- **Every answer is logged to the learner's account,** right or wrong, first try or retry, and how long it took. That's how lessons will keep getting better for each person.

## Key decisions

### 1. The AI writes lesson data, never app code

Every lesson is a structured file that has to match a fixed format. The app has one engine and a fixed set of exercise templates, and it draws whatever the AI sends inside them. A validator repairs small mistakes and drops anything that doesn't fit.

**Why:** every learner gets a different lesson, but the app itself never changes. That keeps it reliable, testable and safe. A bad AI answer can cost one exercise, never the app.

### 2. A second pass checks every lesson, and sends back only fixes

After the first model drafts a lesson, a second pass reviews it, as a native editor for languages or a fact-checker for the AI course. It returns only its corrections, not a rewritten lesson.

**Why:** quality matters most in a teaching app, but output is most of the cost. Asking for fixes only gives a real review at a fraction of the price of a rewrite.

### 3. The right model for each job

Lessons use Claude Sonnet, where quality matters most. Roleplay turns use Claude Haiku, which is much lighter and handles short, quick replies well. The cheating and accuracy checks use Haiku too.

### 4. Courses, not Spanish

The first version taught only Mexican Spanish. On day two I asked for any language and any topic. The answer was to describe every course as data, so adding a language is one entry in a catalog, not new code.

### 5. Games first, voice optional

Every round, including the Roleplay, can be finished by tapping or typing. Speaking is a preference, and every speaking round has a Skip that moves on with no penalty.

**Why:** people practice on a bus, at a desk and in bed. A lesson that demands your voice is a lesson you skip.

### 6. The feel is part of the product

Animations and gestures run on the phone's UI thread, so they stay smooth. Every answer and celebration has a haptic. Panels use Apple's Liquid Glass where the phone supports it, and frosted glass everywhere else. The main button is a custom glass shader whose liquid glows along its rim. The rule for motion: the more often something happens, the quieter it is. So there's no confetti, and a right answer gets a thin line of light instead. Everything respects Reduce Motion and Reduce Transparency.

### 7. An account before any AI call

Every lesson build is an API call we pay for, so learners create an account before the first one, at the end of onboarding. Their progress saves to that account, and the phone keeps its own copy, so lessons, Encore and stats still work offline.

### 8. Guardrails on cost and privacy

The AI key lives only on the server, never in the app. Testers are invited one at a time. Photo colors are read on the phone, and photos never leave it. Development runs on its own database, so testing never touches testers' accounts. Any new paid service needs my sign-off first.

## How it works

```mermaid
flowchart TD
  L["Learner sets goals in their own words"] --> A["Boltli app"]
  A -- "asks for a lesson" --> S["Boltli server"]
  S -- "writes and checks it for this learner" --> AI["Claude"]
  AI --> S
  S -- "a personalized lesson" --> A
  A -- "saves progress" --> D["Learner's account"]
```

- **The app** is one engine, built with Expo and React Native, so one codebase can ship on both iPhone and Android. Everything personal is data: the courses, the lessons, the companion, the theme.
- **The server** is the only part that talks to the AI, and it holds the key. Every lesson is written and checked for one learner before the app sees it.
- **The account** keeps a copy of the learner's progress, without photos, so it comes back on any phone.

## What I'm working on now

- **Richer rounds,** so each challenge teaches more in the same few minutes.
- **Leagues,** with the rules still being decided.
- **More companions,** and later, companions made from the learner's own photos.
- **The App Store and Google Play.**

## About me

I'm Kelsey Malmberg, a product lead and designer with 7+ years of product experience.

---

<sub>Screens, video and text © 2026 Kelsey Malmberg. Shared for portfolio review. The Boltli app and its code are private.</sub>
