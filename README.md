# Boltli: a case study

Boltli is a native learning app that turns the real situations in your life into short, game-like lessons. You tell it what you need to do, like ordering orange wine in Mexico City and talking grapes with the sommelier, and it builds a lesson for that moment, ending in a role-play with a character from that scene.

I directed and built Boltli with Claude Code, and Claude also runs inside the app itself. It writes every lesson for the person using it, in real time, and plays the characters they talk to. No two learners get the same course. It went from first commit to a build my testers could open on their phones in three days.

<p align="center">
  <img src="media/lesson.webp" width="300" alt="A full Boltli lesson: matching words, a picture round, listening, fill the blank, build the sentence, a speaking round, a speed round and the celebration">
</p>
<p align="center"><sub>A full lesson, played at 1.4x speed. Recorded from the app on the iPhone simulator. <a href="media/lesson.mp4">Watch it as a video</a>.</sub></p>

## At a glance

| | |
| --- | --- |
| **What** | A native learning app, personalized for each learner in real time by Claude. 40 languages, plus a course on using AI in everyday life. |
| **My role** | Product lead and designer. I set the direction, made every product and design call, and reviewed each build on my phone. Claude Code wrote and tested the code. |
| **Timeline** | First commit on November 4, 2026. A tester build was live on November 6. 38 commits in the first week. |
| **Built with** | Expo and React Native, Reanimated, Skia, a small server on EAS Hosting, and Claude models for writing lessons and playing role-play partners. |
| **Status** | Private beta with invited testers. The code stays private. This repo is the write-up. |

## The problem

Language apps teach everyone the same course. You learn "the cat drinks milk" when what you actually need is to order dinner in Mexico City next month. Generic lessons are easy to drop, because they never pay off in your real life.

I wanted three things in one app:

1. Lessons built from the conversations a learner actually has coming up.
2. The pull of a game, so a lesson feels like a quick win and not homework.
3. A finish that feels truly native on the phone, because polish is what keeps people coming back.

## What it does

- **Your goals become lessons.** A learner describes one to three real situations. Each one becomes a unit with key words and phrases, short notes, a run of exercises, and a role-play "boss level" set in that exact situation.
- **More than languages.** Boltli teaches the 40 languages Duolingo offers, each in the variety the learner picks (Mexico City or Madrid Spanish, for example). It also has a first non-language course, "AI for Your Real Life," where the role-play is practice writing real prompts.
- **A game first.** Matching, listening, fill the blank, build the sentence, picture rounds and a speed round. XP, streaks, streak passes, combos and a celebration at the end of every lesson.
- **A role-play to finish.** The learner chats with a character, like a sommelier at a natural-wine bar, and gets gentle feedback on each reply.
- **It looks like you.** Add a few photos and the whole app re-themes from their colors. Pick a companion (a boxer, a red panda or a lemur) who cheers you on through every answer.

## Screens

| Set up | | | |
| :---: | :---: | :---: | :---: |
| <img src="media/screens/01-welcome.webp" width="190" alt="Welcome screen"> | <img src="media/screens/02-goals.webp" width="190" alt="Describing your goals"> | <img src="media/screens/03-photo-theme.webp" width="190" alt="Theming the app from your photos"> | <img src="media/screens/04-home-photo-theme.webp" width="190" alt="Home in a photo theme"> |
| Welcome | Your goals | Theme from your photos | Home, in your theme |

| Learn | | | |
| :---: | :---: | :---: | :---: |
| <img src="media/screens/05-lesson-plan.webp" width="190" alt="A lesson built from a goal"> | <img src="media/screens/06-right-answer.webp" width="190" alt="A right answer with confetti"> | <img src="media/screens/07-role-play.webp" width="190" alt="Role-play with a sommelier"> | <img src="media/screens/08-celebration.webp" width="190" alt="The celebration after a lesson"> |
| A lesson from your goal | A right answer | The role-play | Lesson finished |

| Beyond languages | | | |
| :---: | :---: | :---: | :---: |
| <img src="media/screens/09-ai-course.webp" width="190" alt="Home with the AI course"> | <img src="media/screens/10-ai-exercise.webp" width="190" alt="An exercise from the AI course"> | <img src="media/screens/11-closet.webp" width="190" alt="The closet, where you pick a companion"> | <img src="media/screens/12-red-panda.webp" width="190" alt="The red panda cheering a right answer"> |
| AI for Your Real Life | Checking an AI answer | Pick your companion | Every companion reacts |

## Key decisions

### 1. The AI writes lesson data, never app code

Every lesson is a structured file that has to match a fixed format. The app has one engine and a fixed set of exercise templates, and it draws whatever the AI sends inside them. A validator repairs small mistakes and drops anything that doesn't fit.

**Why:** every learner gets a different lesson, but the app itself never changes. That keeps it reliable, testable and safe. A bad AI answer can cost one exercise, never the app.

### 2. A second pass checks every lesson, and sends back only fixes

After the first model drafts a lesson, a second pass reviews it, as a native editor for languages or a fact-checker for the AI course. It returns only its corrections, not a rewritten lesson.

**Why:** quality matters most in a teaching app, but output is most of the cost. Asking for fixes only gives a real review at a fraction of the price of a rewrite.

### 3. The right model for each job

Lessons use Claude Sonnet. Role-play turns use Claude Haiku, which costs about a twentieth as much and handles short, quick replies well. I measured real costs in November 2026:

| Activity | Cost |
| --- | --- |
| One lesson in a Latin-alphabet language | 5 to 6¢ |
| One lesson with reading help (Japanese, Hindi, Arabic) | about 9¢ |
| One AI-course lesson | about 6¢ |
| A whole role-play, 5 to 10 turns | well under 1¢ |
| Practice, review and replaying a lesson | free |

### 4. Courses, not Spanish

The first version taught only Mexican Spanish. On day two I asked for any language and any topic. The answer was to turn everything a course needs into data: the varieties, the alphabet, right-to-left text, reading help like romaji or pinyin, polite and casual forms, and a beta label where the AI is less reliable. Adding a language is now one entry in a catalog, not new code.

### 5. Games first, voice optional

Speaking practice is off by default. Every round, including the role-play, can be finished by tapping or typing. When speaking is on, every speaking round has a "Can't talk right now" button that turns it into a tap round, with no penalty.

**Why:** people practice on a bus, at a desk and in bed. A lesson that demands your voice is a lesson you skip.

### 6. The feel is part of the product

Animations and gestures run on the phone's UI thread, so they stay smooth. Every answer and celebration has a haptic. Panels use Apple's Liquid Glass on iOS 26 and later, with a frosted fallback. The main button is a custom glass shader whose liquid glows along its rim and floods when you press it. Everything respects Reduce Motion and Reduce Transparency.

### 7. Guardrails on cost and privacy

The AI key lives only on the server, never in the app. The server only answers the tester build. Testers are invited one at a time. Photo colors are read on the phone, and the server keeps nothing. Any new paid service needs my sign-off first.

## How it works

```mermaid
flowchart TD
  L["Learner: goals, level, interests"] --> A["Boltli app on the phone"]
  A -- "asks for a lesson" --> S["Boltli server"]
  S --> D["Draft: Claude Sonnet writes the lesson as structured data"]
  D --> C["Check: a native editor or fact-checker sends back only fixes"]
  C --> V["Validator repairs or drops anything that doesn't fit"]
  V -- "lesson data" --> A
  A --> T["Fixed exercise templates draw the lesson"]
  A -- "role-play replies" --> S
  S --> H["Claude Haiku plays the character"]
```

- **The app** is one fixed engine, built with Expo and React Native, so one codebase can ship on both iPhone and Android. Everything personal is data: the courses, the lessons, the companion, the theme.
- **The server** is the only part that talks to the AI. It holds the key, runs the two passes, and checks every lesson against the format before the app sees it.
- **Game rounds** like the picture round and the speed round are built by the app from the lesson's words, with no extra AI call.
- **Progress** lives on the phone: lessons, spaced-repetition review, XP, streaks and streak passes.

## How I worked with Claude Code

I'm not an engineer, so I ran Boltli the way I run any product, with Claude Code as my engineering partner.

- **I set direction in plain language.** Goals, constraints and the "why" behind each one. Claude proposed a plan, and I approved or redirected it before any code changed.
- **I reviewed everything on the device.** Every visible change went onto my phone. We also built a tool that captures every screen and state from the simulator into one review page, so I could comment on the whole app at once.
- **I kept a running record of decisions.** Each product and design call went into a rules file that every working session reads, so the same decision never had to be made twice.
- **I owned the tradeoffs.** Which models to use, what each lesson may cost, what stays free, what waits for a later release, and what the app is allowed to say.

## What I'm working on now

- **A tighter design system.** Every card, choice and bubble becomes one glass container with a few clear rules. An outline appears only on a right or wrong answer. One color means "chosen." Corners scale with size so every container looks equally round. I'm building it in Figma next to Apple's iOS 27 kit.
- **More companions,** and later, companions made from the learner's own photos.
- **Release builds** for the App Store and Google Play.

## About me

I'm Kelsey Malmberg, a product lead and designer with 7+ years of product experience.

---

<sub>Screens, video and text © 2026 Kelsey Malmberg. Shared for portfolio review. The Boltli app and its code are private.</sub>
