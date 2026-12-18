# Boston log

I'm training for the 2027 Boston Marathon and want to break 3 hours. My last training plan was a day-by-day schedule and I didn't follow it. So I asked Claude to build me something I would actually use: weekly goals instead of daily orders, one place to log, and research on women distance runners that I can act on.

**Live app:** https://blanks-dot.github.io/boston-log/

**How I built it, as a page:** https://blanks-dot.github.io/boston-log/how.html

## What it is

| Tab | What it does |
|---|---|
| **Log** | Log a workout in a few taps: what, how hard, minutes, anything hurt, a note. |
| **Plan** | This week's must-haves and nice-to-haves, progress, swap rules for when life happens, all 18 weeks. |
| **Tips** | Research on women athletes. Each card has two views, a call, one thing to do, and sources. |
| **Race** | Pacing by section, fuel, weather, the final week and race morning. |

## How I built it

1. **One big brief.** I wrote one long prompt with my goal, my life, what failed last time, what to research and what to build. I told it to make its own calls and ask at most 3 questions.
2. **Research first.** Claude searched current studies, cited them, and gave me honest odds on sub-3 before building anything. It also checked my calendar for travel and race dates.
3. **A first version, then reactions.** The first tracker was fine but not something I wanted to open. Every prompt after that was a quick reaction: what I liked, what felt like excess, what was missing.
4. **Three options, pick one.** I asked for 3 designs side by side. Picking a favorite was much faster than describing what I wanted.
5. **Second pass.** I asked it to go through everything again. It tested the app at phone and desktop size and fixed what it found.
6. **A weekly check-in.** A scheduled task reads my log every Sunday, shows planned vs done, and adjusts next week's card.

## What I learned

- Say what failed last time. "No daily prescriptions" shaped the whole thing.
- Ask for 3 options. Reacting is easier than describing.
- Ask "is this needed?" It cut a sleep field I never would have filled in.
- Ask it to push back. I got honest odds instead of a pep talk.
- Ask for sources and two views. Sport science is mostly built on men, so I wanted to see where the evidence is thin.

## The prompts I used

Typos fixed. Health details removed.

### 1. The brief

```text
You are my marathon coach and training-systems designer. Goal: get me under 3:00 at the Boston Marathon on Monday April 19, 2027, without getting injured. That's 6:52/mile (4:16/km) average. Today is mid-December 2026, about 18 weeks out.

Do this in one pass. Make reasonable calls yourself and list your assumptions at the end. Ask me at most 3 questions, and only if the answer would materially change the plan.

== WHO I AM ==
- Former D1 miler at UVA. About 5-6 years since I trained competitively, and I was never my own coach.
- Recent racing: a marathon on July 26, 2026; the Cambridge Half (Nov 2026); El Cruce trail stage race (Dec 2026), where I was 3rd in women under 30, 11th woman overall and first US woman. Cardio felt great. I was weak on technical downhills.
- Health constraints (non-negotiable inputs):
  - [Two health details removed for this public copy: an old injury that flares when hard sessions stack up, and a reason to keep run mileage moderate.]
- Equipment: triathlon bike plus an indoor stationary setup. I love weightlifting and want to keep it. I take Barry's classes. I can swim but would rather not. I like carbon-plated shoes (ASICS/adidas). Hoka gives me blisters.
- Life: Stanford GSB MBA student, living in Palo Alto. It's flat, and trails and hills mean a drive. Sleep is often short, nights out happen, and some weekends I'm traveling. If it's raining I won't run. If I'm behind on work I'll bike while working.
- Also on the calendar: a full Ironman, probably Sacramento in Oct 2027. Boston comes first. Bike work can double-count.
- My husband coaches me informally, on the condition that it stays fun.
- I'm a visual learner. I listen more than I read, often at 3x speed on runs.

== WHAT FAILED LAST TIME ==
For El Cruce I had a day-by-day plan and didn't follow it. My life is too unpredictable. Logistics help worked great, but the training plan didn't. So:
- NO daily prescriptions. Give me weekly goals: must-haves, nice-to-haves and the purpose of the week. I choose the days.
- No live back-and-forth coaching. I tell you what I did, and you adjust next week.

== PULL BEFORE YOU BUILD ==
Use whatever is connected. Skip anything that isn't and tell me what you skipped.
1. My race results: the July 2026 marathon, the Cambridge Half and El Cruce (email confirmations, results sites, texts).
2. A January trail race near Portola Valley/Woodside that my husband and I talked about. It's in my texts. A likely candidate is the Crystal Springs Trail Run, Jan 17, 2027 (Huddart Park). Confirm it and recommend a distance.
3. My Google Calendar for the next 18 weeks: travel weekends, exams, heavy weeks.
4. Strava/Garmin/Apple Health if connected: the last 12 weeks of volume and paces.

== DO THE RESEARCH (current evidence, not 2019 advice) ==
Cite sources. Plain words, and define any jargon in a few words.
- Feasibility check first: based on my recent times, is sub-3 realistic in 18 weeks? Give your honest odds, the fitness markers that would tell us I'm on track (e.g. half marathon equivalent, workout paces) and a fallback goal. Don't sugarcoat.
- Low-to-moderate mileage plans for experienced runners: how much aerobic work cycling can replace, and which runs can't be replaced.
- Female athletes: bone health, low energy availability/RED-S risk, cycle phase (only where the evidence is real; say when it's thin), and strength training that protects bones and joints.
- My old injury: which training loads flare it and how to sequence lifting, bike and long runs around it.
- Sleep and recovery: on short-sleep days, should I train, go easier or skip? Give a simple decision rule.
- Fueling: daily fueling for training and grams of carbs per hour in the race, plus gut training.
- Habit psychology: what makes a busy person actually stick to a flexible plan.

== BUILD THESE ==
1. SEASON PLAN (one page, the source of truth)
   - Phases from now to race day, with week-by-week:
     - focus
     - run mileage range
     - bike/cross-training hours
     - the one key session
     - strength focus
     - must-haves vs nice-to-haves
   - Mark travel weeks, the January trail race, a tune-up race if you recommend one, and the taper.
   - Pace/effort zones in a simple table (easy, steady, marathon pace, threshold, hard).
2. WEEK 1 CARD
   - The format I'll get every Monday: the purpose of the week in one line, must-haves, nice-to-haves and swap rules.
   - Swap rules cover rain, bad sleep, injury flare, travel, and "behind on work": what to swap for what.
3. DAILY LOG PROTOCOL
   - How I text or voice-note what I did in under 30 seconds (a template like: what, how long, effort 1-10, pain 0-10, sleep, notes).
   - You confirm in one line and store it. No coaching replies unless pain is 5+ or something looks risky.
4. SUNDAY REVIEW
   - Read the week's log, show planned vs done, flag patterns (pain, sleep, missed key sessions) and post next week's card.
   - If you can create a scheduled weekly task for this, set it up.
5. THE LOG
   - A running training journal that builds over the season: research → plan → what I did → results.
   - It should be satisfying to look back on, like a finished journal and a case study I can reuse.
   - Propose 3 meaningfully different ways to host the plan and log, and recommend one.
   - My husband's view: one place I already use, fed by texts and voice notes, not another web app. Then build the recommended one.
6. RACE-DAY PLAYBOOK FOR BOSTON
   - Pacing by section: the downhill first half, the Newton hills, Heartbreak and the last 5 miles.
   - Fueling and hydration timing, and the plan for warm or cold weather.
   - The final week, and the race-morning schedule.
7. JANUARY TRAIL RACE
   - The distance and effort you recommend and why, and how to run it without hurting the Boston build.
   - Include basic technical-downhill tips.

== HOW TO WRITE IT ==
- Lead with the answer. Short headers, bullets, tables. No walls of text.
- Plain words. Define jargon in a few everyday words.
- Visual where it helps: a season timeline, a weekly load chart.
- Give me a version I can listen to: a 5-minute spoken-style summary of the plan and the "why."
- Design: neutral palette with one accent color, serif headlines, warm-gray panels, small sans body text. Modern, not document-like.
- Push back honestly. If something I want (keeping heavy lifting, low mileage, sub-3) works against something else, say so with the evidence and give me the trade-off.

== END WITH ==
- Feasibility verdict and fallback goal
- Assumptions you made
- What you couldn't find or access
- Up to 3 questions, only if they change the plan
```

### 2. One place to log

> Where do I send Claude a message? I want to make it really easy to just add in, or have a tracker, not random messages around. Pain could be any injury, not just one. Do slow, medium, fast with pace-ish or time. I have nowhere to log at the moment. I want the log more aesthetic, where I can look at it and feel satisfied. Also traveling and away from home till Jan 1, so it's going to have to be pretty flexible.

### 3. Boston colors and women's sport research

> Would be fun if it was in Boston Marathon colors. Ensure research is done on women's sport that feeds into that, and cite those sources. I have a Peloton plus a tri bike (once back in SF in Jan), and Solidcore is another option. Don't like "walk, swim, other" being one, I don't walk. Maybe add core / anti-injury exercises, e.g. clams. Then have research / insights with coaching tips based on deep research on women's sport and health. I want actionable insights and different POVs (heavy lifting vs less back to back with other things, fueling, something else).

### 4. Three designs and a voice option

> Show me 3 different designs, I want better, then I can decide on my favorite. How it felt should probably be easy, medium, hard? I also want a voice option if I want to log the session verbally or just brain dump instead of clicking. Finalize this, probably best as an artifact and not a journal so everything is organized visually?

### 5. Cut the excess

> Not obsessed with any of them. Should be really intuitive and aesthetic and not excess (e.g., why sleep?), or is that needed?

### 6. Pick a direction

> Like A the best, and likely don't need rest, assume rest if not logged. Sub header of the week should be a TLDR on the focus for the week, e.g., recover from El Cruce + stay active on vacation, with xyz sessions.

### 7. Tabs, then a second pass

> Finalize it all in the design of A. Could be different tabs? Log a workout, workout plan + progress, research insights & tips, something else? Finalize, then go through again to ensure best possible tool.

### 8. Small nits and newer research

> Small nit: I don't like these pill styles. LOVE the tips. Ensure you're including all the most recent learnings on how to train as female distance athletes.

### 9. Share it

> Then post on GitHub + ensure it views well on mobile and desktop, and include a description of how I built it, including the prompts I used.

## Notes

- This public copy saves your entries on your own device. My real log stays private.
- I took my health details out of the prompts before sharing.
- This is my plan, built around my life. It is not medical or coaching advice for anyone else.
- Built with Claude, December 2026.

## Files

- `index.html` is the whole app in one file
- `how.html` is this write-up as a page
