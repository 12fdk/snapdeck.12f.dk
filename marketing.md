# SnapDeck AI — Marketing Plan (living doc)

Owner: Robert · Maintained by: Hermes (social pipeline agent) · Last updated: 2027-01-01 (jan4-5 typography proof reel built -> Postiz cmyd3kulw0000uw85gr4ej5pf, scheduled 17:00Z; what-works block rewritten)

## 1. What this is & how it's updated

- Hermes owns this file and runs every step in it. Robert reviews it and owns
  the decisions marked *Robert* in §9.
- Pipeline (Appwrite db `marketing`, app slug `snapdeck`, on app.12f.dk):
  - Nightly job (`snapdeck-social-content`, shared `social-post` template,
    channel platform, spark#140): builds the next due §6 row — media rendered on
    the spark (`comfy-gen`, `motion-render`), created with `marketing-post` as
    `status=ready` at the time it picks (Hermes owns the schedule, marketing#97);
    `publish-social` publishes it then.
  - Before it picks a row, the job removes §6 plan rows whose post is published
    (`plan_prune.py`, spark#138). History lives in §8 and in Appwrite, not in §6.
  - Function `publish-social` (every 15 min) publishes to IG and FB; enforces a
    20h minimum gap between feed posts of the app.
  - Function `collect-metrics` (every 2h) writes IG/FB engagement into the post docs.
  - Function `optimize-guidelines` (monthly) — **dormant**.
- The nightly job also runs the §7 review and appends rows to §8.
- This file is separate from `prompt.md` (the weekly blog brief). The blog and
  the social posts share the product facts; nothing else.
- Editing rules for this file:
  - Append-only to §8: never delete or rewrite past log rows.
  - Plan changes go in §6, plus a §8 row that says why.
  - §3 and §4 change only on Robert's say-so.
  - Update the `Last updated` line on every edit.
  - Never put secrets, API keys or tokens in this file.

## 2. Product & funnel

- Product (LIVE iPhone app; on the App Store since 2026-02-27, current version
  1.2.2 from 2026-09-30, free — App Store lookup 2026-10-15): turns a photo of
  study material into question-and-answer flashcards with on-device AI. Input:
  photos of textbook pages, lecture notes, handouts, whiteboards and projector
  slides; PDF import; typed or pasted text. Study mode: flip cards, mark "Know
  it" or "Review", cards you miss come back, percent mastered per deck and per
  week, one deck per subject, dark mode. Edit any generated card. All AI runs
  on the iPhone with Apple Intelligence: works offline (airplane mode), no
  account, nothing uploaded. App in 39 languages. Free: 3 new decks every
  month; Premium is a one-time purchase (no subscription) for unlimited decks,
  document length and cards per deck. Sources: homepage, `llms.txt`,
  `llms-full.txt` (live = repo, read 2026-10-15). Feature wording for posts:
  the §5 claim sheet.
- Requirements (site wording): "iPhone 15 Pro or later, running iOS 26" with
  Apple Intelligence enabled. It rules some readers out, so captions say it
  (§3). The App Store lists a lower minimum iOS — see §9.
- App Store id6759596002:
  `https://apps.apple.com/us/app/snapdeck-ai/id6759596002`. 0 ratings
  (2026-10-15), so posts never mention ratings or reviews.
- Instagram: `@snapdeckai_app` (app record).
- Funnel today: profile bio → (link not confirmed, §9) → landing page
  `https://snapdeck.12f.dk/` → App Store tap (Umami event `appstore-click`,
  property `placement` = `nav` / `cta` / `footer`) → App Store.
- There is **no `/go/?src=` hop** on this site yet, so social traffic shows only
  as referrers (instagram.com, l.instagram.com, facebook.com, m.facebook.com,
  lm.facebook.com) in Umami site `c00b28ce-d663-4166-8b80-6260f0f30d6f`.
  Funnel report: `python3 /opt/data/scripts/social_funnel_report.py --app snapdeck`.
- Downloads are counted in App Store Connect, not Umami. Numbers come from the
  `app-store` skill (Appwrite `analytics`), never from a new ASC pull.

## 3. Content rules

- Text-slide colours: background #3730a3 · text #ffffff · accent #fbbf24
  (carousel text slides; `marketing-post --colors-from` reads this line, so
  keep its format and keep it the only line of its kind in this file. The
  site's own tokens: `--indigo-dark`, white, `--gold` — the gold of the
  highlighter marker on the homepage. Contrast: text 9.9:1, accent 6.0:1 on
  the background. Set 2026-10-15, spark#140.)
- **The SnapDeck look — "desk level, one gold mark".** Every post must look
  like SnapDeck and like no other 12F app:
  - The study material is the hero: pages, card stacks, whiteboards, folders,
    notebooks. Camera at desk height or straight overhead, 35–50 mm feel,
    shallow depth of field.
  - **One gold-yellow element in every photo**: a highlighter, sticky notes, a
    pencil, a lamp glow, a mug, a safety line. It echoes the gold marker on
    the site and ties the feed together.
  - **Indigo in the shadows**: a blue-hour window, a violet dusk, a cool
    fluorescent fill against the warm gold. Do not default to the app
    record's cream-and-amber flat-lay; it is one option, not the house look.
  - Real student places, rotated: dorm desks and floors, library carrels and
    basements, lecture halls after class, seminar rooms, campus cafés, night
    buses, trains, planes, labs, break rooms, a parent's kitchen table.
  - Light follows the academic year: golden autumn (Oct), early dark and blue
    hour (Nov), 1 a.m. lamp pools and first snow (finals, Dec), crisp white
    winter mornings (new semester, Jan), grey-lilac (Feb).
- Real-looking photography and footage only (never illustration), shot fresh
  for every post: new stills/clips generated for that post (`comfy-gen`, LTX),
  never reused from an earlier post (Robert, spark#133).
- **No legible words in any generated image.** Pages, slides, whiteboards,
  menus and book spines are out of focus, at an angle or smudged — generated
  text is gibberish, and the job forbids text in images.
- Never AI-generated faces. No people in focus: at most a hand at the frame
  edge or a figure from behind.
- No phone screens, and never app UI in generated images; phones face-down,
  in a pocket or out of frame.
- **Real app footage:** none is in `12fdk/motion` today (checked 2026-10-15).
  The real App Preview walkthrough exists only in the app repo (§9). If
  `/workspace/motion/assets/snapdeck/footage-walkthrough.mp4` exists, a reel
  may use a moment of it (a different moment from recent reels, cut around new
  b-roll); it is the only place app UI may appear. Until then, reels show no
  UI at all.
- Every post looks new: a different setting, light, colour mood and composition
  from the app's recent posts (`marketing-post looks --app snapdeck`); for a
  reel also the other reel look and the next music variant. §6's Look column
  gives each row its own scene as a starting point.
- One product message per post; one clear takeaway (brand tone).
- The hook names **a concrete piece of study material or a concrete exam AND a
  concrete problem** ("Midterm Friday. An 80-page PDF just landed."). Never a
  generic exam-season pep talk (§5 baseline). No emoji in the hook; at most one
  emoji in a caption.
- Voice (app record): "your study buddy who figured out a shortcut" — a fellow
  student, casual, contractions, empathetic about finals panic and
  procrastination, never shaming. Dry humour is welcome (20% of posts).
- **No gamification language**: never "streak", "XP", "level up" or "don't
  break the chain" (app record rule; see §9 for the conflict with the site).
- Science angle (app record's top-post formula): name a finding qualitatively
  — the testing effect / retrieval practice (Roediger & Karpicke, 2006), the
  spacing effect (Cepeda et al., 2006), Ebbinghaus's forgetting curve,
  interleaving, desirable difficulties (Bjork), the generation effect. No
  percentages, sample sizes or other studies — the same rule as `prompt.md` §3.
- Never name a competitor (Anki, Quizlet, Brainscape, …) in a post.
- CTA (the app is live), verbatim from the app record's ctaOptions:
  - Default on every post: "Download free on the App Store".
  - Allowed in its place on reels: "Try SnapDeck AI free" or "Turn your notes
    into flashcards".
  - Carousels may add "Save this for exam season".
  - Finals rows (Nov 23 – Dec 14) may add "Tag a friend who needs this for
    finals"; group-study rows may add "Share to your study group".
  - Not used until the bio link is set (§9): "Link in bio". Not used:
    "Start studying smarter today" (generic).
- Requirement line: every caption ends, before the hashtags, with one short
  line from the site: "Needs an iPhone 15 Pro or later with Apple
  Intelligence." Never on a slide or in a reel frame.
- At most 5 hashtags per post, always including `#SnapDeckAI`. The rest come
  from the brand list (`#AIFlashcards`, `#Flashcards`, `#StudentLife`,
  `#ExamPrep`, `#StudyTips`, `#StudyGram`, `#StudyMotivation`, `#StudyNotes`,
  `#StudySmarter`) plus at most one tag for the §6 calendar moment (e.g.
  `#FinalsWeek`, `#Midterms`, `#NewSemester`).
- One video per episode.
- **Reel looks** — two SnapDeck skins on motion's reel looks, alternating reel by
  reel (never `editorial`, which is Event Stories' skin):
  - **Highlighter** = `look: "bold"`, `accent: "#FBBF24"`, `ink: "#16151F"`,
    `bg: "#16151F"`: Anton caps in gold highlight bars. For hooks, countdowns,
    ranked lists.
  - **Lamp** = `look: "clean"`, `accent: "#FBBF24"`, `ink: "#FFFFFF"`,
    `bg: "#3730A3"`: Bricolage over a dark scrim. For calm, late-night and
    privacy reels.
  - No `font` override: the site uses the system font, so the look's own face
    stays.
  - End card: the CTA, sub "Free on the App Store", and the real app icon
    (`images/app-icon.png` from this repo, copied to
    `/workspace/motion/assets/snapdeck/app-icon.png`). Never an AI-made icon.
- **Music**: `audio: {"bed": "music", "variant": n, "clips": true}` — a music
  bed with the clips' own room sound under it (page turns, rain, a train). Keep
  any clip sound low with the scene `volume`. Rotate the 6 variants in the
  SnapDeck order **v3 e-min → v4 d-major → v1 a-major → v5 c-min → v0 c-major →
  v2 g-min**, so no variant repeats within 6 consecutive reels. §6's Music
  column carries the order.
- Use copy verbatim from the live site where possible, e.g. "Point your camera
  at your textbook, lecture slides or messy handwriting — SnapDeck AI turns them
  into flashcards in seconds." The §5 claim sheet lists what each feature may say.
- A post that breaks any rule is not published: set it back from `ready` and
  log why in §8.

## 4. Cadence

- **Feed posts per week: 5** — Robert, 2026-12-09: the steady rate from the week of
  Dec 14, 3 reels + 2 carousels. The ramp below sets lower weeks, never higher.
- **Why 5** (research 2026-12-09, spark#255): Buffer's study of 2.1M Instagram feed
  posts from 102K accounts, each account compared with itself: 3–5 posts/week is the
  sweet spot — reach per post +12% and follower growth 2.2x against 1–2/week. 6–9/week
  adds less per step (+18% reach) and asks for a new look every night, which §3/§5 make
  the costly part. Facebook's "1–2 a day" advice is not measured; Socialinsider's FB data
  has Reels leading engagement and link posts near zero. Every post goes to both IG and
  FB, so 5 is the top of the measured sweet spot on IG and enough on FB.
- **How it is enforced:** `marketing-post` refuses a 6th feed post in any 7 days
  (rolling, not a calendar week), and the nightly job only takes a row whose week has
  started. Every planned week holds that many rows (§6); the plan was filled to
  it on 2026-12-09.

- Set 2026-10-15 for the academic year (spark#140); a student audience peaks
  around exams, so the cadence follows the exam calendar instead of a flat
  ramp.

  | Week of | Posts | Why |
  |---|---|---|
  | Oct 19 | 2 | restart after six weeks without posts |
  | Oct 26 – Nov 23 | 3–4 | midterms tail, reading week, Thanksgiving |
  | Nov 30 – Dec 7 | 5 | finals peak |
  | Dec 14 | 5 | last finals |
  | Dec 21 – Dec 28 | 3 | winter break (floor) |
  | Jan 4 | 5 | UK January exams |
  | Jan 11 – Jan 18 | 5 | new semester, new decks |
  | From Jan 25 | 5 | steady (3 reels + 2 carousels) |

- Floor: never below 3/week. Consistency beats bursts: if a week can't be
  filled, spread posts out instead of batching.
- Mix: about half reels (reach) and half carousels (saves).
- Slots: evening for both the UK and the US East Coast, 17:00–20:00 UTC.
  Prefer Thursday and Sunday when a week has a free slot. (The app record's
  `[Auto-observed 2026-08]` data shows Thu/Sun and 17:00 UTC as active; it is
  a hint, not a rule.)
- The 20h gap allows ~8 posts/week, so 5 fits. Avoid FB link posts.

## 5. Format playbook

| Format | Job | Evidence | Rules |
|---|---|---|---|
| Reel (15–30 s) | Reach to non-followers | App record: "Reels 15-30s (highest reach)"; SnapDeck has never posted one | 4–6 shots of 2–4 s; hook on screen at 0 s; ≤ 5 LTX clips; Highlighter/Lamp skin (§3); next music variant; end card with the real icon |
| Carousel (5–8 slides) | Saves | App record: "Carousels 5-8 slides (highest saves)" | Slide 1 = the hook (material/exam + problem); photo slides at 2 and in the middle; one idea per slide; last slide = CTA |
| Stories | Polls, quizzes, exam countdowns | App record wants them daily; 57 were posted Apr–Sep 2026, 7 expired unpublished | Pipeline is feed-only today — decision in §9 |
| Single image | Announcements only | All 57 measured posts were single images (baseline below) | Not in the steady mix |

Series (each §6 row names one; rotate so no series runs twice in a row):

| Series | Format | What it is |
|---|---|---|
| **Snap it** | Reel | one real piece of material (PDF, slides, whiteboard, handout, vocab page) + its deadline → a deck |
| **Countdown** | Reel / carousel | a concrete exam N days out + what to do each day |
| **Ranked** | Carousel | study methods ranked worst → best, with the reason |
| **By hand vs SnapDeck** | Carousel | one row of the site's comparison table, made concrete |
| **No signal** | Reel | a real place with no connection (basement, tunnel, plane) + an exam |
| **Science, no numbers** | Carousel | one named finding (§3), explained plainly, ends on an A/B question |
| **One deck per subject** | Carousel / reel | one course with a volume problem (pharmacology, contract law, vocab) |
| **1 a.m.** | Reel | relatable student humour, dark mode, last-minute |
| **Yours only** | Reel / carousel | privacy: no account, no upload (5% of posts) |

App-record pillar split: study productivity tips 35%, app features in action
25%, relatable student humour 20%, exam season 15%, privacy/tech 5%.
Audience: students 16–28 (US and UK college/university first; STEM, pre-med,
law, language learners; then AP/IB, A-level and board-exam students), iPhone
users, privacy-conscious.

Baseline (platform posts 2026-04-06 – 2026-09-03: 101 feed posts published,
57 with metrics, all single images; the 32 carousels have no metrics, see §9;
median reach 0, best reach 3; zero saves and shares; read 2026-10-15):

- **Best** — reach 2–3: "That 80-page PDF your professor 'just emailed
  over'?" (reach 3), "Study habits, ranked worst to best:", "The 25/5 study
  hack that actually sticks:", "The science is brutal:".
- **Worst** — reach 0: generic exam-season openers ("Spring midterms hit
  different.", "2 weeks until exams. You've got this 💪", "Finals week is
  closer than you think 📚") and feature-first lines ("Stop retyping your
  notes into flashcards.").
- **Read:** a specific piece of material with a specific size or deadline
  wins; ranked lists and science come next. Banned opener: an exam season or
  a pep talk with no concrete material and no concrete problem, or the app
  name first.
- Weak signal (reach 0–3), but it is the only data. The first reels ever and
  the new look are the test.

### Claim sheet — what each §6 feature may say (added 2026-10-15)

Verbatim from the live site (homepage, `llms.txt`, `llms-full.txt`, read
2026-10-15). Use these lines, not paraphrased numbers or promises. If a line
here and the site disagree, the site wins.

| §6 feature | Verbatim line(s) |
|---|---|
| Photo → deck | "Point your camera at your textbook, lecture slides or messy handwriting — SnapDeck AI turns them into flashcards in seconds." · "Take a photo of your textbook, lecture notes, or handout. SnapDeck AI reads the content and generates a complete flashcard deck in seconds." · "A textbook page, a lecture slide, your own scribbles. Take the photo and you have a deck before you've found a pen." |
| Photos of slides / whiteboards | "Photos & slides — pages, whiteboards, projector shots" |
| PDF import | "PDF import — drop in a handout or reading list" · "PDFs and lecture handouts" → "Import it straight in" |
| Typed text | "Type it yourself — when you already have the text" |
| Edit any card | "Not quite right? Edit any card in a tap." |
| Handwriting (honest) | "Usually. Clear handwriting in decent light works well; a rushed page photographed in a dark room is harder." Never promise it reads any handwriting. |
| Study mode | "Flip, answer, mark it Know it or Review. SnapDeck keeps score so you stop re-reading the stuff you already know." · "Cards you miss come back." · "Due cards surface first." |
| Progress | "Percent mastered per deck and per week — not \"time spent studying\"." · "Progress stats — see what's mastered, honestly" |
| A deck per subject | "A deck per subject — Biology, Spanish, whatever Thursday's exam is." |
| Volume problem | "Med, bio, law — hundreds of terms per module and no realistic way to hand-write cards for all of them." |
| Vocab / languages | "A page of new words, a menu, a slide from class. Snap it and you have a vocab deck for the bus ride home — no signal needed" · "it builds decks from material in the language you're studying" · "39 languages — study in the one you think in" |
| Works offline | "Airplane mode — the AI doesn't need a connection" · "making decks and studying both work in a basement seminar room, on a train, or in airplane mode." |
| Privacy | "No sign-up, no email, no upload. Your notes stay yours — which also means nobody can lose them for you." · "No account, ever" · "Your study materials never leave your device." |
| Dark mode | "Dark mode — built for the 1 a.m. session" |
| By hand vs SnapDeck (site table) | "Building a deck from one chapter: 20–40 minutes of copying" vs "Seconds" · "Getting text off a photo: You retype all of it" vs "Read for you" · "Studying with no signal: Fine — if you brought the cards" vs "Everything runs offline" · "Knowing what you've mastered: Two piles and a feeling" vs "Tracked card by card" · "Losing them the week before finals: Genuinely possible" vs "They're on your phone" · "What it costs: Index cards, pens, your evening" vs "Free to start" |
| Finals rescue | "It's Tuesday, the exam is Thursday, and the notes are a mess. Turn what you have into questions tonight and spend Wednesday finding out what you don't know yet." |
| Price | "Free to start" · "3 new decks every month" · Premium "One-time. Buy it once, keep it. No subscription." Never quote a price (the storefront sets it). |
| Requirements | "iPhone 15 Pro or later, running iOS 26" · "Requires iOS 26 and Apple Intelligence" |

Never claim: an Android, iPad, Mac or web version; cloud sync or backup;
sharing decks with classmates; a spaced-repetition algorithm or scheduling
(say "cards you miss come back", nothing more); image occlusion; Anki or
Quizlet import/export; a perfect or percentage accuracy; better grades or any
score improvement; any user count, rating, review or testimonial (0 ratings,
and the homepage personas are not testimonials); streaks or XP as a selling
point (§3); that the app has no streaks (it has them — §9).

## 6. Content plan (week of Oct 19, 2026 – week of Feb 15, 2027)

### Calendar hooks — the academic year this plan rides (added 2026-10-15)

A study app wins in the weeks BEFORE an exam, when the notes pile up — not on
exam day. Post 1–3 weeks before the exam crunch, and let the hook name the
material or exam AND a concrete problem ("Finals are coming!" alone is the
banned generic opener, §5). The moment also gives the post its look (season,
light, place), which keeps every post new. Most academic moments are patterns
that vary by school: never state a date or a statistic for them.

| Moment | Date | Post by | Angle | §6 rows |
|---|---|---|---|---|
| **Fall midterms** (US) | pattern: mid-Oct – early Nov | now | the PDF / slides that landed before the midterm; ranked methods | Oct 19 #1–#2, Oct 26 #1, Nov 2 #1–#2, #4, Nov 9 #1 |
| **Clocks go back** | Sun Oct 25, 2026 (UK/EU); Sun Nov 1, 2026 (US) | Oct 26 | dark by 5 pm, the 1 a.m. session, dark mode | Oct 26 #1 |
| **Halloween** | Sat Oct 31, 2026 | Oct 29 | humour: the scariest thing is the whiteboard about to be wiped | Oct 26 #3 |
| **UK reading week** | pattern: early Nov, varies by university | Nov 2 | catch up on five modules of notes | Nov 2 #3 |
| **US Thanksgiving break** | Thu Nov 26, 2026; travel the days before | Nov 23 | the flight home in airplane mode; finals the week after | Nov 23 #1–#3 |
| **Fall finals** (US) | pattern: early – mid Dec, varies by school | Nov 16 (3-week countdown) | countdowns, due cards first, the Tuesday-before-Thursday rescue, tag a friend | Nov 16 #1–#2, Nov 23 #2, #4, Nov 30 #1–#5, Dec 7 #2–#5, Dec 14 #1, #3 |
| **End of term, winter break** | pattern: mid-Dec – early Jan | Dec 7 | the train home, keeping it fresh over break | Dec 7 #1, Dec 14 #3, Dec 21 #1–#3, Dec 28 #1 |
| **UK January exams and mocks** (uni exams, A-level/GCSE mocks) | pattern: January, varies by school | Dec 21 | exam in 3 weeks and it's Christmas; notes from September | Dec 21 #1, #3, Dec 28 #1, Jan 4 #1, #4 |
| **New year, new semester** | Jan 1, 2027; US spring semester starts mid-Jan (pattern) | Dec 28 | one deck per subject from day one; syllabus week; resolutions without gamification | Dec 28 #2–#3, Jan 4 #3, Jan 11 #1–#2, #4, Jan 18 #2–#3, #5 |
| **Board-exam prep** (MCAT, LSAT, GRE, bar) | year-round; test dates per exam (not verified) | Jan 11 | one deck per subject for the long haul | Jan 11 #5 |
| **First quizzes of the semester** | pattern: late Jan – early Feb | Jan 25 | a 7-day plan, the whiteboard before it's wiped | Jan 25 #1–#4 |
| **Valentine's Day** | Sun Feb 14, 2027 | Feb 8 | humour: you, a coffee and 120 anatomy terms | Feb 8 #1 |
| **Spring midterms** | pattern: late Feb – March | Feb 1 | space it out now; 2-week and 5-day countdowns | Feb 1 #4, Feb 8 #2, Feb 15 #1, #3–#4 |
| **Spring finals, AP/IB exams** | pattern: May | next plan (from Apr) | — | — |

Dates checked 2026-10-15: Halloween, Valentine's Day and New Year are fixed;
clock changes are computed from the rules (last Sunday of October in the
UK/EU, first Sunday of November in the US); Thanksgiving = 4th Thursday of
November. Everything else is a pattern, not a date: hooks say "finals in 3
weeks", never "finals on Dec 7".

### The plan

| Week of | # | Format | Series | Feature / message | Hook (first 1–2 s) | Reel look · music | Look / scene (start point; must differ from recent looks) | Status |
|---|---|---|---|---|---|---|---|---|
| Nov 16 | 3 | Carousel | By hand vs SnapDeck | PDF import | "Law reading list: 6 PDFs, 1 week. Print and copy — or import?" | — | law library long tables, green-shaded lamps, stacked casebooks, deep wood | built 2026-11-10 6af328a22584cc1de91f |
| Jan 4 | 5 | Reel | 1 a.m. | Dark mode | "Back to uni tomorrow, stats exam on Tuesday, and the whole house is asleep." | Lamp · v2 g-min | parents' kitchen table at night, cooker-hood light as the only gold, indigo garden window, a tinsel scrap far out of focus | built 2027-01-01 postiz:cmyd3kulw0000uw85gr4ej5pf |
| Jan 11 | 1 | Reel | Snap it | Lecture slides | "Syllabus week, and the slides are already 60 pages." | Highlighter · v3 e-min | lecture-hall seat view, closed laptop, slide glow, January blue | queued |
| Jan 11 | 2 | Carousel | Ranked | Short daily study | "Spring semester habits, ranked: from 'next week' to 10 minutes a day." | — | sunny dorm desk, a plant, gold lamp, morning | queued |
| Jan 11 | 3 | Reel | Yours only | Nothing leaves your phone | "Exam notes full of your own mistakes. Nobody else's business." | Lamp · v4 d-major | notebook in a coat pocket on a snowy bench | queued |
| Jan 11 | 4 | Carousel | Science, no numbers | Desirable difficulties | "Anatomy cards feel harder than re-reading the chapter? That's the point." | — | close-up of a card stack with a gold clip, grey morning | queued |
| Jan 11 | 5 | Carousel | One deck per subject | A deck per subject (boards) | "MCAT prep starting this month: one deck per subject." | — | medical library, review books with blurred spines, cool light | queued |
| Jan 18 | 1 | Reel | No signal | Works offline | "40 minutes underground, zero signal, quiz on Friday." | Highlighter · v1 a-major | empty subway platform, tiles, train blur, yellow safety line | queued |
| Jan 18 | 2 | Carousel | One deck per subject | Decks in the language you study | "Learning Japanese? Turn this week's textbook page into a deck." | — | cup of green tea, blurred textbook page, washi-paper texture, morning | queued |
| Jan 18 | 3 | Reel | Snap it | Handout → deck | "Lab handout: 6 pages of terms before Thursday's practical." | Lamp · v5 c-min | empty lab bench, safety goggles, glassware, cool white with a gold lamp | queued |
| Jan 18 | 4 | Carousel | By hand vs SnapDeck | Works offline | "Index cards or your phone in a library basement with no wifi?" | — | basement book stacks, low ceiling, single warm bulb | queued |
| Jan 18 | 5 | Reel | 1 a.m. | Photo → deck | "Week 2, and four chapters to catch up on already." | Highlighter · v0 c-major | beanbag in a dorm, laundry pile, loose notes, late-night lamp | queued |
| Jan 25 | 1 | Carousel | Science, no numbers | Testing effect (A/B) | "Two ways to study the same chapter. Only one shows up in the exam." | — | two coffee cups side by side in split warm/cool light | queued |
| Jan 25 | 2 | Reel | Snap it | Photos of whiteboards | "Study group filled the whiteboard. Someone's about to wipe it." | Lamp · v2 g-min | glass-walled group study room, gold marker on the ledge, smudged board | queued |
| Jan 25 | 3 | Carousel | Countdown | Study mode | "First quiz in a week: a 7-day plan from the slides you have." | — | weekday desk at sunrise, pale gold | queued |
| Jan 25 | 4 | Reel | One deck per subject | Volume problem (nursing) | "Nursing: 120 terms before the first anatomy quiz." | Highlighter · v3 e-min | skills-lab bed with a folded blanket, stethoscope, cool blue | queued |
| Jan 25 | 5 | Reel | 1 a.m. | PDF import | "First quiz tomorrow. You just found out there was a reading list." | Lamp · v4 d-major | dorm laundry room at night, folded hoodie on the bench, round dryer window glowing gold, indigo window | queued |
| Feb 1 | 1 | Reel | Yours only | No sign-up, no upload | "Quiz in an hour, and the app wants an account first? Not this one." | Highlighter · v1 a-major | café window seat in the rain, gold lamp | queued |
| Feb 1 | 2 | Carousel | Ranked | Photo → deck | "Ways to make flashcards, ranked by time: by hand to one photo." | — | overhead stationery spread: scissors, card, pens, on indigo paper | queued |
| Feb 1 | 3 | Reel | No signal | Works offline | "Library wifi down again, quiz at 2. The deck still works." | Lamp · v5 c-min | library atrium in winter sun, gold banister, long shadows | queued |
| Feb 1 | 4 | Carousel | Science, no numbers | Spacing effect | "Midterms in 3 weeks, four chapters each: space it out now." | — | February park bench with thin snow, notebook, grey-lilac | queued |
| Feb 1 | 5 | Reel | Snap it | Photo → deck | "Seminar on Thursday, and the reading is a photocopy of a photocopy." | Highlighter · v0 c-major | seminar room after hours, oval table, chairs pushed in, a gold binder clip on a stack of photocopies, blue-hour window | queued |
| Feb 8 | 1 | Reel | 1 a.m. | A deck per subject | "Valentine's plans: you, a coffee, and 120 anatomy terms." | Lamp · v2 g-min | café table, pink-and-gold light, latte, closed notebook | queued |
| Feb 8 | 2 | Carousel | Countdown | Study mode | "Spring midterms in 2 weeks: what to do each day." | — | early-spring window, snowdrops in a jar, notebook | queued |
| Feb 8 | 3 | Reel | Snap it | Edit any card | "Bio deck from Tuesday's lecture, one card came out wrong? Fix it in a tap." | Highlighter · v3 e-min | pencil eraser shavings macro, gold pencil, grey morning | queued |
| Feb 8 | 4 | Carousel | One deck per subject | A deck per subject | "Psych 101: 50 key terms, one photo per page." | — | lecture-hall stairs with a backpack, late-afternoon light | queued |
| Feb 8 | 5 | Reel | No signal | Works offline | "Placement week in a hospital basement: no signal, pharm midterm in 2 weeks." | Lamp · v4 d-major | empty basement canteen table, plastic tray, a gold-wrapped snack bar, cool fluorescent indigo | queued |
| Feb 15 | 1 | Reel | Countdown | Cards you miss come back | "Midterm in 5 days. Start with the cards you missed." | Highlighter · v1 a-major | dusk campus, lilac sky, lit library windows | queued |
| Feb 15 | 2 | Carousel | By hand vs SnapDeck | Price (free to start) | "What it costs: index cards, pens, your evening — or free to start." | — | stationery-shop shelf far out of focus, a tin of gold paper clips, warm | queued |
| Feb 15 | 3 | Reel | No signal | Works offline | "Field-trip coach, two hours, no signal, test on Monday." | Lamp · v5 c-min | coach window, early-spring countryside, notebook | queued |
| Feb 15 | 4 | Carousel | Science, no numbers | Generation effect | "Today's lecture notes: turn them into questions tonight." | — | gold sticky notes on a window grid, evening city | queued |
| Feb 15 | 5 | Reel | One deck per subject | Decks in the language you study | "Spanish midterm in 10 days: six chapters of vocab lists." | Highlighter · v0 c-major | kitchen window ledge, a bowl of oranges catching late-February sun, grey-lilac sky | queued |

Plan totals (by week-of month): 71 posts — Oct 5, Nov 21, Dec 15, Jan 18,
Feb 12. Reels 35, carousels 36. All `queued`.

- Reel look · music: the reel looks alternate Highlighter / Lamp, and the music
  runs in the SnapDeck order v3, v4, v1, v5, v0, v2 (§3). If a row is swapped
  or skipped, keep both sequences going from the last reel actually built, and
  check the last 6 reels in `marketing-post looks`.
- Every post ends with "Download free on the App Store" (or a §3 alternative);
  carousels may add "Save this for exam season".
- The Look column is a starting point, not a script: the nightly job still
  checks `marketing-post looks` and changes anything that repeats a recent
  post. Every scene keeps the §3 house look (one gold element, indigo in the
  shadows, no legible words). Hooks may be tightened; the material/exam +
  problem must stay.
- Hooks name dates only when the date is fixed in the calendar hooks table.
  Numbers in hooks (80 pages, 200 drug names, 4 exams in 5 days) are the
  scenario, not a statistic; never present them as facts about users.
- Science rows name one finding from §3, qualitatively, and end on an A/B or
  open question (the app record's top-post formula).
- The nightly job may swap a row only per a §7 verdict, and must log the swap
  in §8.
- **Status** (spark#136): `queued` → `built <date> <postId>` (created,
  scheduled) → `posted <date> <postId>`. The nightly job builds the first
  `queued` row whose week has started (Week of <= today), one row per night,
  within §4's Feed posts per week over any 7 days (spark#255), and writes
  its status here. Rows leave this table once their post is published
  (spark#138).
- Extend the plan by ~4 weeks when fewer than 4 weeks of `queued` rows remain
  (next: late Feb – March 2027 — spring midterms, spring break, then spring
  finals and AP/IB exams in May), using the calendar hooks table; log it in §8.
- Every planned week holds §4's posts for that week (the §4 table), in §4's
  format mix (from Dec 14: 3 reels + 2 carousels); extend with that many rows
  per week.

## 7. 7-day review procedure

1. Every Monday, select posts with `status=published` published 7–13 days ago
   that do not yet have a §8 learnings-log row (Appwrite db `marketing`, posts
   collection, appId `snapdeck`). The 1-day grace covers posts published on
   other weekdays.
2. For each post, read the metrics `collect-metrics` wrote into the post doc:
   reach, likes, comments, saves, shares (IG and FB). Note the doc's
   `metricsUpdatedAt`.
3. Read Umami (site `c00b28ce-d663-4166-8b80-6260f0f30d6f`) for the 7 days
   after publish: referrers from instagram.com / facebook.com (and their `l.`,
   `lm.`, `m.` hosts) and `appstore-click` by `placement`. There is no `/go`
   hop (§2), so this is funnel context only — not tied to a single post.
   Weekly context: `python3 /opt/data/scripts/social_funnel_report.py --app snapdeck`.
4. Compute **reach = IG reach + FB reach** and
   **eng = likes + comments + saves + shares** (summed across both platforms).
5. Verdict:
   - **PASS**: reach ≥ 5, or saves ≥ 1, or shares ≥ 1.
   - **FAIL**: reach ≤ 1 and eng = 0.
   - **HOLD**: anything else.
   - **NO-DATA**: metrics missing, or `metricsUpdatedAt` > 24h old. Rerun next
     week; do not judge the post.
6. Actions:
   - PASS: keep the series + format; add one more post of the same series (new
     subject or material) to §6 within 2 weeks.
   - HOLD: no change.
   - FAIL: rewrite the next planned §6 row with the same failure pattern
     (e.g. generic exam-season opener) to name concrete material and a
     concrete problem.
   - Rotate out: a series+format combo that FAILs 2 reviews in a row is
     replaced in next week's plan by the best PASS combo.
   - Reels vs carousels: after 4 reviewed posts of each, note in §8 which
     format leads on reach and which on saves; propose a §4 mix change in §9.
   - The §4 cadence floor always holds.
7. Re-baseline: when the median reach of the last 8 reviewed posts is ≥ 20,
   propose new thresholds in §9 for Robert. Do not change them without his
   approval.
8. Append one row per post to §8, using this template:

   ```
   | YYYY-MM-DD | <post id> "<hook>" (<format>, <series>) | IG r/l/c/s/sh · FB r/l/c/s/sh · Umami 7d IG/FB referrer visits, appstore-click | PASS/HOLD/FAIL/NO-DATA | <change made, or "none"> |
   ```

## 8. Learnings log

<!-- what-works: 2027-01-01 -->
- **Basis:** 9 posts have 7-day results (reach = IG reach + FB plays/views): 102, 10, 4, 1, 1, 0, 0, 0, 0; median 1, so the 3x bar is 3. Saves 0, shares 0 and eng 0 on all 9 — the only claim that holds over 8+ posts: nobody saves or shares our posts yet. Everything else is early sign (n<8).
- **Where posts stop:** 8 of 9 are NOT TESTED (median reach 0.5, n=8) — strangers hardly saw them, so the ideas are unjudged, not bad. The one that was shown (dorm-floor reel, reach 102) is WATCHED, NOT KEPT. The next posts change format, look or frame 0 to get shown at all; a post that gets shown needs one line a student would send a friend.
- **Breakouts (≥3):** dorm-floor reel "Last exam done. The 300 index cards on your floor: also done." reach 102, early sign (n=1) — it went out ~5 days early at 23h Copenhagen, so look, hook and slot are confounded. Flat-vector illustrated reel (dec28-1) reach 10. Night-market lantern reel (dec21-2) reach 4. The illustrated look's one allowed variation is spent on the built carousel jan4-2 (no result yet). Vary the dorm-floor relief hook once, with a new scene.
- **Reels vs carousels (§7):** video early sign (n=4): 102/10/4/1, median 7. Carousels early sign (n=5): 1/0/0/0/0, median 0. Reels lead on reach; no carousel has a save, so saves cannot be weighed yet.
- **Tried:** ranked-cottage carousel 0 · lantern reel 4 · flat-vector reel 10 · cut-paper carousel 1 · film-grain sunrise carousel 0 · countdown carousel 0 · frosty privacy carousel 0. Built, unread: deadpan micro-reel (jan4-1), neon-ramen reel (jan4-3), flat-vector carousel (jan4-2), monochrome law reel (jan4-4).
- **Funnel:** 0 profile taps, 0 landings from social, 1 App Store tap this week (not attributable, no /go hop); pageviews 73 vs 46 prev 7d, not traceable to a post. No post has moved the funnel. The `mechanic` field is "not recorded" on all 9 — tag every new post `save`, `stance`, `proof` or `other`.
- **Unchanged:** §7 thresholds and §4 cadence. Hour is confounded: 8 of 9 went out at 18h Copenhagen; the only 23h post is the breakout (n=1). Log each post's actual publish time.
- **Next week, try:** (1) a carousel of 3–4 sample Q&A flashcards from one real topic, as a `save` idea with the product only in the CTA; (2) a `stance` reel: a one-line opinion on a habit (e.g. re-reading), attacking the habit and never a person, on typographic frames; (3) a `proof` reel: one real sentence from a textbook turned on screen into a question and its answer, with no app UI.
<!-- /what-works -->

Append-only. Newest at bottom. Never edit or delete rows.

| Date | Post | Numbers | Verdict | Change |
|---|---|---|---|---|
| 2026-10-26 | 6ad0f5e90cad8c24dd40 "Midterm Friday. An 80-page PDF just landed." (reel, Snap it) | IG r/l/c/s/sh n/a · FB r/l/c/s/sh n/a (collect-metrics wrote nothing; metricsUpdatedAt null, issue #27) · Umami 7d (10-15→10-22): IG/FB referrer visits 0, appstore-click 0 | NO-DATA | none — re-judge once collect-metrics fills metrics |
| 2026-10-26 | 6ad2255a1c51d71b6804 "Midterm chapter re-read twice and still blank on the practice questions?" (carousel, Ranked) | IG r/l/c/s/sh n/a · FB r/l/c/s/sh n/a (collect-metrics wrote nothing; metricsUpdatedAt null, issue #27) · Umami 7d (10-19→10-26): IG/FB referrer visits 0, appstore-click 0 | NO-DATA | none — re-judge once collect-metrics fills metrics; also the §9 first-new-carousel check (still no metrics, #27) |
| 2026-10-26 | 6ad627f9c0baa0c35667 "Clocks went back. Dark by 5. Three bio chapters left before Thursday." (reel, 1 a.m.) | IG r/l/c/s/sh n/a · FB r/l/c/s/sh n/a (collect-metrics wrote nothing; metricsUpdatedAt null, issue #27) · Umami 7d (10-19→10-26): IG/FB referrer visits 0, appstore-click 0 | NO-DATA | none — re-judge once collect-metrics fills metrics; doc still carries errorMessage "Failed on: instagram" despite status published |
| 2026-11-02 | 6ad8c4ef09aef52c3f91 "Scariest thing this Halloween: the whiteboard your TA is about to wipe." (reel, Snap it) | IG r/l/c/s/sh n/a · FB r/l/c/s/sh n/a (collect-metrics wrote nothing; metricsUpdatedAt null, issue #27) · Umami 7d (report window 10-26→11-02): 1 pageview, 1 visit, 0 appstore taps — not attributable (no /go hop) | NO-DATA | none — re-judge once collect-metrics fills metrics; doc still carries errorMessage "Failed on: instagram" despite status published |
| 2026-11-02 | 6ad779edecf862f50594 "One chapter of anatomy notes. 20–40 minutes of copying — or seconds?" (carousel, By hand vs SnapDeck) | IG r/l/c/s/sh n/a · FB r/l/c/s/sh n/a (collect-metrics wrote nothing; metricsUpdatedAt null, issue #27) · Umami 7d (report window 10-26→11-02): 1 pageview, 1 visit, 0 appstore taps — not attributable (no /go hop) | NO-DATA | none — re-judge once collect-metrics fills metrics |
| 2026-11-02 | built `snapdeck-nov9-1` (post 6ae8a3b7be83963a086e), §6 Nov 9 #1 “Spanish quiz Monday. One page of new vocab and a bus ride home.” (reel, Snap it) | IG/FB captions verbatim-checked (claim sheet: “vocab deck for the bus ride home — no signal needed”, “it builds decks from material in the language you’re studying”, “39 languages”, “Flip, answer, mark it Know it or Review”, “Cards you miss come back”); product-focused per the flat funnel (0 profile taps, 0 landings, 0 App Store taps 7d) | — (built, not yet published) | CTA “Download free on the App Store” (end card + sub “Free on the App Store” + real icon, hash-verified 2026-11-02); scheduled 2026-11-12T17:00:00Z (Thu) — inside the row’s week (Nov 9–15), 17:00–20:00Z window, 20 h gap checked (latest published 2026-10-29T15:01Z; only the stuck 2026-05-30 `publishing` post, §9 owner Robert). Lamp skin (alternating the 10-29 Highlighter reel); music v2 g-min (next after v3, v4, v1, v5, v0 in the SnapDeck order). Fresh shoot (prefix sd-social-20261109*): 5 stills + 3 LTX clips (c2 bus sway, c4 hand raises the phone seen from behind — back to camera, c5 lift along the pole); the S3 prompt changed the design’s gold pencil to a black graphite pencil so the grab pole stays the only gold. All stills and first/mid/last clip frames vision-QA’d, first takes passed (bus interior, one gold object, no legible text, no faces, no screens, indigo/violet shadows). Render: all machine checks PASS (19.0 s, hook at 0 s, −14 LUFS, −1.2 dBTP). Look: night city bus at knee level under sodium/neon bokeh, notebook on a knee, one yellow grab pole as the only gold — first transport scene; distinct from all nine recent looks (no desk, floor, carrel, kitchen, window seat, corridor, seminar room or lecture hall; the gold is a grab pole, not a highlighter, pencil, sticky, mug, rail, marker, pumpkin or binder). Gate 1 PASS; Claude design 20261102-1510, review round 1 FAIL (repo-side edits pending, spec `post` placeholder, look-line wording) → fixed, round 2 after creation. Motion repo commit (docs/snapdeck-nov9-1.md, reels/snapdeck-nov9-1.json, assets/snapdeck-nov9-1/); NAS /nas/spark/videos/snapdeck-nov9-1/. Watch: the platform published the earlier posts before their recorded slots (§8 2026-10-22); record this post’s actual publish path when it goes out. |
| 2026-11-03 | built `snapdeck-nov9-2` (post 6ae9edd1c2be776aa5c9), §6 Nov 9 #2 “Highlighting vs re-writing notes vs flashcards: ranked for exam day.” (carousel, Ranked) | IG/FB not yet published (scheduled 2026-11-12T17:00Z) · funnel 7d (10-27→11-03): profile taps 0, site landings 0, App Store taps 0 — product-focused | — (built, not yet published) | 8-slide carousel T P T T P T T T: ranking #3 highlighting → #2 re-writing → #1 flashcards, reasons rewritten for the exam-day angle (per the 2026-10-16 note to reword the Oct 19 #2 methods — no “re-read twice / still blank / practice questions” copy). Study-mode claims verbatim-checked (claim sheet: “Flip, answer, mark it Know it or Review”, “Cards you miss come back”, “Due cards surface first”, “keeps score so you stop re-reading the stuff you already know”, “20–40 minutes of copying”, “Free to start”, “3 new decks every month”); testing effect named qualitatively, no numbers. CTA “Download free on the App Store” + “Save this for exam season”; IG 786 chars, 0 emoji, 1 question, 5 hashtags (#SnapDeckAI #ExamPrep #Flashcards #StudyTips #Midterms); FB rewritten story-driven, 1135 chars, share ask, inline App Store link, 4 hashtags; requirement line before the hashtags on both. Look: straight-overhead white desk at hard noon, bright high-key white with crisp indigo-violet shadows, one gold highlighter (photo A) and one gold rubber band round a card deck (photo B) — bright noon white vs all nine recent dark/amber looks (no carrel, kitchen, floor, window seat, pre-dawn, overcast, bus, hall or corridor). Fresh shoot (prefix sd-social-20261109): photo A first take passed; photo B re-shot twice (b/b2 high-angle, b3 flat-lay) — finals vision-QA’d (no legible words, one gold object each, no faces, no screens). Dry-run previews vision-checked (text complete, no overflow). Gate 1 PASS; Claude design 20261103-1506, review round 1 PASS with 2 minor (slot collision re-checked live before create: 6ae8a3b7be83963a086e confirmed published 2026-11-02T15:00Z so the Thu slot was free; slide 3/6 headlines are 4–5 words — the design’s own strings, accepted). Scheduled 2026-11-12T17:00:00Z (Thu, §4 preferred day, 17:00–20:00Z window, inside the row’s week, ≥20 h from latest published 2026-11-02T15:00Z; only the stuck 2026-05-30 `publishing` post in the schedule, §9 owner Robert). |
| 2026-11-04 | built `snapdeck-nov9-3` (post 6aeb4a15add33f38ef5b), §6 Nov 9 #3 "Photographing your lecture notes shouldn't mean uploading them." (reel, Yours only) | IG/FB published 2026-11-04T15:15:51Z (early — see Change) · funnel 7d (10-28→11-04): profile taps 0, site landings 0, App Store taps 0 (3 site visits, 4 pageviews total) — product/privacy-focused | — (published) | Privacy reel, first café scene. Frame-0 headline trimmed to "Photo your notes. Upload nothing." (5 words); the full row hook opens the IG caption. Overlays are verbatim claim-sheet lines: "No sign-up, no email, no upload." / "Your study materials never leave your device." / "Airplane mode — the AI doesn't need a connection" / "No account, ever" (round-1 review: the trailing period dropped, re-rendered). CTA "Download free on the App Store" (end card + sub "Free on the App Store" + real icon, hash-verified 2026-11-04). IG 562 chars, 0 emoji, 5 hashtags (#SnapDeckAI #AIFlashcards #StudyNotes #StudentLife #StudyTips); FB 696 chars rewritten story-driven with the inline App Store link, a plain-language share ask ("send them this one" — not the group-study CTA, which stays reserved) and 3 hashtags; requirement line before the hashtags on both. Highlighter skin (alternating the 11-02 Lamp reel); music v3 e-min (next in the SnapDeck order; last used 10-15, six reels back). Fresh shoot (prefix sd-social-20261104): 5 stills (A–E) + 3 LTX clips (c1 push-in from A, c3 rain on the glass from C, c5 lateral drift from E); still D re-shot twice (t1 legible book text + silver phone frame, t2 legible text again) → t3 matte-black face-down phone, blurred pages. All stills and first/mid/last clip frames vision-QA'd (no legible text, no screens, no faces, exactly one gold element — the brass lamp glow, indigo-violet shadows). The design's navy elastic band keeps the 11-03 gold rubber band out of this post. Render: all machine checks PASS (21.0 s, hook at 0 s, −14 LUFS); the render's true peak +0.6 dBTP (the end-card hit, same as 10-19/10-29) → two-pass loudnorm (−14.05/0.60/0.40/−24.86 → −14 LUFS/−1 dBTP) plus a targeted −6.6 dB dip on 17.3–18.5 s of the delivered MP4 (video untouched, AAC 192k) → −14.1 LUFS / −1.2 dBTP (evidence: out/snapdeck-nov9-3/delivered-ebur128-check.txt). Scheduled 2026-11-15T17:00:00Z (Sun, §4 preferred day, inside the row's week Nov 9–15, 17:00–20:00Z window; ≥20 h from the live schedule — re-checked just before create: only the stuck 2026-05-30 `publishing` post, §9 owner Robert; latest published 2026-11-03T14:31Z; the 11-12T17:00Z slot of the pruned Nov 9 #2 row 6ae9edd1c2be776aa5c9 was taken, so Sunday is 72 h clear). plan_prune.py removed the Nov 9 #2 row as published 2026-11-03T14:31:15Z (early against its recorded 11-12T17:00Z slot — the platform has published before recorded slots since 10-22; 20 h gap re-checked against the actual publish time). Gate 1 PASS; Claude design 20261104-1507, review round 1 FAIL (bookkeeping + post create pending — expected) → round 2 after creation and the §6/§8 edits. Motion repo commits 4f11609 + 70bf032 (the latter re-renders the spec after the round-1 minor); NAS /nas/spark/videos/snapdeck-nov9-3/. Actual publish path (recorded per the 10-22 watch note): the platform published it early at 2026-11-04T15:15:51Z — publish-social posts a `ready` post in the first 15-min cycle once the 20 h gap from the last publish (2026-11-03T14:31:15Z) is met, and `scheduledAt` only orders, it does not hold; the 20 h gap was already clear when the post was created, so it went out immediately rather than at the recorded 2026-11-15T17:00Z slot. Same early-publish behaviour as the seven earlier posts (§8 10-22). No `errorMessage` on the doc. |
| 2026-11-05 | built `snapdeck-nov9-4` (post 6aec905740c330d1cc2a), §6 Nov 9 #4 "Pharmacology block exam: 200 drug names and no evenings left." (carousel, One deck per subject) | IG/FB not yet published (scheduled 2026-11-12T17:00Z; per the 2026-10-22 note, record the actual publish path when it goes out) · funnel 7d (10-29→11-05): profile taps 0, site landings 0, App Store taps 0, 3 site visits — product-focused per the flat funnel | — (built, not yet published) | 7-slide carousel T P T T T P T (slides serialized 1276 chars, under the 2048 budget); the row hook opens the IG caption and slide 1 carries the trimmed headline "200 drug names. No evenings left." (6 words). Volume problem (med/nursing): claim-sheet lines verbatim-checked ("Med, bio, law — hundreds of terms per module and no realistic way to hand-write cards for all of them.", "Take a photo of your textbook, lecture notes, or handout. SnapDeck AI reads the content and generates a complete flashcard deck in seconds.", "A deck per subject — Biology, Spanish, whatever Thursday's exam is.", "Cards you miss come back.", "Flip, answer, mark it Know it or Review.", "Free to start", "3 new decks every month"). Honest framing: "a deck for the drug names" / "a deck per subject" — never "unlimited decks". CTA "Download free on the App Store" + allowed carousel addition "Save this for exam season"; IG 745 chars, 0 emoji, 1 question, 5 hashtags (#SnapDeckAI #AIFlashcards #ExamPrep #StudentLife #StudyNotes); FB 886 chars rewritten story-driven, inline App Store link, plain share ask ("Send them this one" — not the reserved group-study/tag lines), 3 hashtags; requirement line before the hashtags on both. Look: desk-level hospital break-room table under cool teal-white fluorescent with indigo-teal shadows — folded navy scrubs + blurred clipboard, photo A one gold-yellow blank tea tin (plain wall and window behind), photo B one gold lanyard over a chair back with a vending-machine glow far out of focus; first clinical-interior scene, distinct from all 12 recent looks (no desk, floor, carrel, corridor, kitchen, window seat, café, bus, hall or dorm; the gold is a tea tin and a lanyard, not a highlighter, pencil, mug, rail, marker, grab pole or pumpkin). Fresh shoot (prefixes sd-social-20261109d/20261109e): photo A first take had blurred monitors in the background (no-screens rule) → re-shot (plain wall + window, vision-QA clean); photo B first take clean (vending machine blurred, no legible text, no faces, no digital screens). All 7 dry-run previews vision-checked (text complete, no overflow, colours from the §3 line via --colors-from). Scheduled 2026-11-12T17:00:00Z (Thu) — inside the row's week (Nov 9–15), §4 preferred day, 17:00–20:00Z window, 20 h gap re-checked live before create (latest published 2026-11-04T15:15:51Z; only the stuck 2026-05-30 `publishing` post, §9 owner Robert). Gate 1 PASS (photo A first take dropped on the screens rule, re-shoot passed; claims, arithmetic (none), hook, CTA, hashtags and freshness re-checked). Claude design 20261105-1508, review round 1 PASS with 1 minor (slide-1 headline is the trimmed hook — noted here, no JSON change). |

| 2026-11-08 | built `snapdeck-nov16-1` (post 6af08a91ac7df2a57e6b), §6 Nov 16 #1 "Finals in 3 weeks. Which chapters do you actually know?" (reel, Countdown, Know it / Review + progress) | IG/FB not yet published (scheduled 2026-11-19T17:00Z) · funnel 7d (11-01→11-08): profile taps 0, site landings 0, App Store taps 0 — product-focused per the flat funnel | — (built, not yet published) | 4-shot reel (12.5 s + 3 s end card): still A desk-level stack (3.0 s, hook "Finals in 3 weeks." at 0 s), LTX c1 slow push-in (3.5 s, "Know it. Or Review.", volume 0.15), macro still B on the gold tab (3.0 s, "Percent mastered, per deck, per week."), wide still C with the window at right (3.0 s, "Cards you miss come back."). All study-mode/progress copy verbatim-checked against the claim sheet ("Flip, answer, mark it Know it or Review. SnapDeck keeps score so you stop re-reading the stuff you already know.", "Cards you miss come back.", "Percent mastered per deck and per week — not \"time spent studying\"", "Free to start", "3 new decks every month"); no percentages or other claims. CTA "Download free on the App Store" (default; the "Tag a friend" finals CTA stays reserved for Nov 23–Dec 14 rows; end card + sub "Free on the App Store" + real icon, hash-verified 2026-11-04). IG 658 chars, 0 emoji, 1 question, 5 hashtags (#SnapDeckAI #ExamPrep #Flashcards #StudyTips #Finals); FB 1420 chars rewritten story-driven with the inline App Store link, a plain share ask ("send them this one"), 4 hashtags; requirement line before the hashtags on both. Lamp skin (alternating the 11-04 Highlighter reel); music v4 d-major (next in the SnapDeck order v3, v4, v1, v5, v0, v2 after v3 on 11-04 — the §6 row assigns v4). Fresh shoot (prefix sd-social-20261109): 3 stills (A t2, B t2, C t1) + 1 LTX clip (c1, first/mid/last frames vision-QA'd: no legible text, no screens, no faces, gold = page tabs only, indigo shadows, window intact, no drift). Look: blue-hour evening desk, three stacked textbooks with gold page tabs the only gold, deep indigo shadows — distinct from all twelve recent looks (not the window seat, break room, café, white desk, bus, lecture hall, floor, roof-window, corridor, seminar room, kitchen or carrel; the gold is page tabs, never used before). Scheduled 2026-11-19T17:00Z (Thu) — inside the row's week (Nov 16–22), §4 preferred day, 17:00–20:00Z window, 20 h gap checked (latest published 2026-11-05T14:31Z; no other upcoming ready posts; only the stuck 2026-05-30 `publishing` post, §9 owner Robert). Render: machine checks PASS (15.50 s, hook at 0 s, −14 LUFS); true peak −0.1 dBTP at the 12.5 s end-card hit (limit −1) → targeted 4 dB dip 12.30–12.90 s of the delivered MP4 (video untouched, AAC 192k) plus a 3.5 dB dip on the 2.90–3.10 s cut hit (the render limiter missed both) → delivered MP4 −14.6 LUFS / −1.1 dBTP (evidence: out/snapdeck-nov16-1/ ebur128 check 2026-11-08). Gate 1 PASS (claims verbatim, no numbers beyond the free-tier "3 decks", hook = material + problem, CTA/hashtags/requirement line per §3, reel frames vision-checked: text legible and in the safe zone, no gibberish, no people/UI). Not reviewed by Claude: claude-consult exited 2 (OAuth session expired, both the design and the review attempts 2026-11-08) — no design task id exists, so the review step ran with Gate 1 alone; flag for the operator to restore the Claude OAuth token. Motion repo commit 2f66dab; NAS /nas/spark/videos/snapdeck-nov16-1/ (delivered MP4 + silent + contact/phone/poster + post text). Watch: the platform published the earlier posts before their recorded slots (§8 2026-10-22); record this post's actual publish path when it goes out. |
| 2026-11-09 | 6ae0b2e04070d4eed057 "Read your notes three times and still blanked? That's the testing effect." (carousel, Science, no numbers) | IG r/l/c/s/sh n/a · FB r/l/c/s/sh n/a (collect-metrics wrote nothing; metricsUpdatedAt null, issue #27) · Umami 7d after publish (10-27→11-03; full review window 10-20→11-09): IG/FB referrer visits 0, appstore-click 0 | NO-DATA | none — re-judge once collect-metrics fills metrics; §9 first-new-carousel check still open (#27) |
| 2026-11-09 | 6ae204c5a80dd396a885 "Reading week: five modules, five piles of notes. Start here." (carousel, One deck per subject) | IG r/l/c/s/sh n/a · FB r/l/c/s/sh n/a (collect-metrics wrote nothing; metricsUpdatedAt null, issue #27) · Umami 7d after publish (10-28→11-04; full window 10-20→11-09): IG/FB referrer visits 0, appstore-click 0 | NO-DATA | none — re-judge once collect-metrics fills metrics; §9 carousel-metrics check still open (#27) |
| 2026-11-09 | 6ae35c26b2627843b215 "Lecturer flew through 40 slides in 50 minutes. You got photos of 12." (reel, Snap it) | IG r/l/c/s/sh n/a · FB r/l/c/s/sh n/a (collect-metrics wrote nothing; metricsUpdatedAt null, issue #27) · Umami 7d after publish (10-29→11-05; full window 10-20→11-09): IG/FB referrer visits 0, appstore-click 0 | NO-DATA | none — re-judge once collect-metrics fills metrics |
| 2026-11-09 | 6ae8a3b7be83963a086e "Spanish quiz Monday. One page of new vocab and a bus ride home." (reel, Snap it) | IG r/l/c/s/sh n/a · FB r/l/c/s/sh n/a (collect-metrics wrote nothing; metricsUpdatedAt null, issue #27) · Umami 7d after publish (11-02→11-09): IG/FB referrer visits 0, appstore-click 0 | NO-DATA | none — re-judge once collect-metrics fills metrics |
| 2026-11-16 | 6af1da92ee5fb7d15f9b "Quiz Monday. 300 questions. You've got three weeks." (carousel, Science, no numbers) | IG r/l/c/s/sh n/a · FB r/l/c/s/sh n/a (collect-metrics wrote nothing; metricsUpdatedAt null, issue #27) · Umami 7d after publish (11-09→11-16): no /go hop, not attributable; weekly funnel 0 IG/FB referrer visits, 0 appstore taps | NO-DATA | none — re-judge once collect-metrics fills metrics |
| 2026-11-16 | 6af08a91ac7df2a57e6b "Finals in 3 weeks. Which chapters do you actually know?" (reel, Countdown) | IG r/l/c/s/sh n/a · FB r/l/c/s/sh n/a (collect-metrics wrote nothing; metricsUpdatedAt null, issue #27) · Umami 7d after publish (11-08→11-15): no /go hop, not attributable; weekly funnel 0 IG/FB referrer visits, 0 appstore taps | NO-DATA | none — re-judge once collect-metrics fills metrics |
| 2026-11-16 | 6aec905740c330d1cc2a "Pharmacology block exam: 200 drug names and no evenings left." (carousel, One deck per subject) | IG r/l/c/s/sh n/a · FB r/l/c/s/sh n/a (collect-metrics wrote nothing; metricsUpdatedAt null, issue #27) · Umami 7d after publish (11-05→11-12): no /go hop, not attributable; weekly funnel 0 IG/FB referrer visits, 0 appstore taps | NO-DATA | none — re-judge once collect-metrics fills metrics |
| 2026-11-16 | 6aeb4a15add33f38ef5b "Photographing your lecture notes shouldn't mean uploading them." (reel, Yours only) | IG r/l/c/s/sh n/a · FB r/l/c/s/sh n/a (collect-metrics wrote nothing; metricsUpdatedAt null, issue #27) · Umami 7d after publish (11-04→11-11): no /go hop, not attributable; weekly funnel 0 IG/FB referrer visits, 0 appstore taps | NO-DATA | none — re-judge once collect-metrics fills metrics |
| 2026-11-16 | 6ae9edd1c2be776aa5c9 "Highlighting vs re-writing notes vs flashcards: ranked for exam day." (carousel, Ranked) | IG r/l/c/s/sh n/a · FB r/l/c/s/sh n/a (collect-metrics wrote nothing; metricsUpdatedAt null, issue #27) · Umami 7d after publish (11-03→11-10): no /go hop, not attributable; weekly funnel 0 IG/FB referrer visits, 0 appstore taps | NO-DATA | none — re-judge once collect-metrics fills metrics |
| 2026-11-16 | built `snapdeck-nov23-1` (post 6afb1908354238e7f109), §6 Nov 23 #1 "Flying home for Thanksgiving, finals the week after. Airplane mode, still studying." (reel, No signal) | IG/FB not yet published (scheduled 2026-11-22T17:00Z) · funnel 7d (11-09→11-16): profile taps 0, site landings 0, App Store taps 0 (1 pageview, 1 visit) — product-focused per the flat funnel | — (built, not yet published) | 5-shot reel (16.0 s body + 3 s end card = 19.0 s): still A wide tray table + closed notebook + black pencil + face-down phone, oval window + wing at sunset (hook "Airplane mode. Still studying." at 0 s, 3.0 s); LTX c2 slow lateral drift on a smudged notebook page (3.5 s, trim 0.5, "The AI doesn't need a connection.", volume 0.15); still C blank index-card stack beside the face-down phone (3.0 s, "Flip. Answer. Mark it Know it or Review."); LTX c4 light shift across the tray (3.5 s, trim 0.5, "Cards you miss come back.", volume 0.15); still E window view, wing + horizon at dusk (3.0 s, "Free to start."). Airplane-mode/offline claims verbatim-checked against the §5 claim sheet ("Airplane mode — the AI doesn't need a connection", "making decks and studying both work in a basement seminar room, on a train, or in airplane mode.", "Point your camera at your textbook, lecture slides or messy handwriting — SnapDeck AI turns them into flashcards in seconds.", "Flip, answer, mark it Know it or Review", "Cards you miss come back.", "Free to start", "3 new decks every month", "No sign-up, no email, no upload. Your notes stay yours"); overlays 2/3/4 are deliberate trims of claim-sheet lines that appear in full in the IG caption. CTA "Download free on the App Store" (default; end card + sub "Free on the App Store" + real icon, hash-verified 2026-11-16) + the finals-row addition "Tag a friend who needs this for finals" in both captions (row is a Nov 23–Dec 14 finals row; post goes out Nov 22, one day before the window opens). IG 720 chars, 0 emoji, 1 question, 5 hashtags (#SnapDeckAI #AIFlashcards #StudyTips #ExamPrep #Thanksgiving — #Thanksgiving the one calendar tag); FB 1110 chars rewritten story-driven, inline App Store link, share ask, 4 hashtags; requirement line before the hashtags on both. Look: airplane window seat at sunset blue hour, tray table at desk height, notebook + black graphite pencil, face-down phone, wing at the oval window, sunset rim light the only gold, deep indigo-violet cabin shadows — first airplane scene, distinct from all 12 recent looks (no desk lamp pool, no carrel, no floor, no corridor, no bus, no lecture hall, no café; the gold is a sunset rim light, not a highlighter, pencil, mug, cup lid, tab, rail, grab pole, marker, banker's lamp or projector beam). Lamp skin (alternating the 11-11 Highlighter reel); music v5 c-min (per §6; next in the SnapDeck order v3, v4, v1, v5, v0, v2 after v4 on 11-08). Fresh shoot (prefix sd-social-20261116): 5 stills (A, B, C, D, E) + 2 LTX clips (c2 from B, c4 from D); all first takes passed vision QA — every still and first/mid/last clip frame checked: no legible words, no faces/hands, no screens or UI (phone face-down, plain back), sunset the only gold, no drift or warping. Render: all machine checks PASS (19.0 s, hook at 0 s, −13.9 LUFS, −1.4 dBTP — no targeted dip needed; evidence out/snapdeck-nov23-1/checks.json). scheduledAt 2026-11-22T17:00:00Z (Sun) — inside/around the row's week ("post by Nov 23" per the calendar hooks), 17:00–20:00Z window, 72 h after the Nov 16 #3 slot at 2026-11-19T17:00Z; §4 prefers Thu/Sun and Thu 11-19 is taken. Watch: the platform has published ready posts early once the 20 h gap is met (§8 2026-10-22); record the actual publish path when it goes out. Motion repo commit + NAS /nas/spark/videos/snapdeck-nov23-1/. Gate 1 PASS; Claude design 20261116-1522, review round 1 FAIL (only bookkeeping pending + 2 minor) → round 2 after creation and the §6/§8 edits. |
| 2026-11-09 | built `snapdeck-nov16-2` (post 6af1da92ee5fb7d15f9b), §6 Nov 16 #2 "Cram the night before, or 15 minutes a day for 3 weeks?" (carousel, Science, no numbers) | IG/FB not yet published (scheduled 2026-11-19T17:00Z) · funnel 7d (11-02→11-09): profile taps 0, site landings 0, App Store taps 0 — product-focused per the flat funnel | — (built, not yet published) | 7-slide carousel T P T T P T T (spaced T/T pairs: 1 hook, 2 photo, 3 spacing effect, 4 15-min-day, 5 photo, 6 due-cards, 7 CTA). Science row: the spacing effect named qualitatively with the single allowed citation (Cepeda et al., 2006) in the IG caption, no percentages or other studies; ends on the A/B question (cram vs 15 minutes a day). Product claims verbatim-checked against the §5 claim sheet ("Point your camera at your textbook, lecture slides or messy handwriting — SnapDeck AI turns them into flashcards in seconds.", "Flip, answer, mark it Know it or Review. SnapDeck keeps score so you stop re-reading the stuff you already know.", "Cards you miss come back.", "Free to start", "3 new decks every month"); hook numbers (300 questions, 3 weeks) are scenario, not a statistic. CTA "Download free on the App Store" + allowed carousel addition "Save this for exam season"; IG 839 chars, 0 emoji, 1 question, 5 hashtags (#SnapDeckAI #AIFlashcards #ExamPrep #StudyTips #FinalsWeek); FB 1165 chars rewritten story-driven, inline App Store link, share ask ("Which one are you going to do…"), 5 hashtags; requirement line before the hashtags on both. Look: frosty campus quad at first-light sunrise — first outdoors scene; low pale gold sun breaking into blue-violet dawn, rime frost on the bench, one takeaway cup with a gold lid as the only gold; distinct from all 12 recent looks (no desk, floor, carrel, kitchen, window seat, bus, lecture hall, corridor, break room, café or projector beam; the gold is a cup lid, not a highlighter, pencil, sticky, mug, rail, marker, pumpkin, binder or tab). Fresh shoot (prefixes sd-social-20261109, sd-social-20261109a): photo A bench/quad (t1 failed vision QA — legible "KOPPI" text on the cup → t2 plain white cup, passed), photo B bench book+cup (first take passed); both finals vision-QA'd (no legible text, no screens, no faces, exactly one gold object, indigo-blue dawn shadows). Dry-run previews: all 7 slide JPEGs vision-checked (text complete, no overflow). Gate 1 PASS. Claude design unavailable (OAuth session expired, 2 attempts) and the post was not reviewed by Claude — built directly from §3/§5. Scheduled 2026-11-19T17:00Z (Thu) — inside the row's week (Nov 16–22), 17:00–20:00Z window, ≥20 h from the latest published (2026-11-08T14:46Z) and no other upcoming posts; the stuck 2026-05-30 publishing post (6a0ab5e70017d53c950c) remains in the schedule, §9 owner Robert.

| 2026-11-10 | built `snapdeck-nov16-3` (post 6af328a22584cc1de91f), §6 Nov 16 #3 "Law reading list: 6 PDFs, 1 week. Print and copy — or import?" (carousel, By hand vs SnapDeck) | IG/FB not yet published (scheduled 2026-11-19T17:00Z) · funnel 7d (11-03→11-10): profile taps 0, site landings 0, App Store taps 0 — product-focused per the flat funnel | — (built, not yet published) | 7-slide carousel T P T T P T T (slides serialized 640 chars, under the 2048 budget); slide 1 hook from the row ("Law reading list: 6 PDFs, 1 week" + "Print and copy every case — or import straight in?"). PDF-import claims verbatim-checked against the §5 claim sheet ("PDF import — drop in a handout or reading list", "PDFs and lecture handouts" → "Import it straight in", "Building a deck from one chapter: 20–40 minutes of copying" vs "Seconds", "Not quite right? Edit any card in a tap.", "Flip, answer, mark it Know it or Review", "Cards you miss come back", "Free to start", "3 new decks every month"); the 20–40 minutes is the site's own comparison-table line, not an invented number. CTA "Download free on the App Store" + allowed carousel addition "Save this for exam season"; IG 551 chars, 0 emoji, 1 question (slide 1 + line 2), 5 hashtags (#SnapDeckAI #AIFlashcards #ExamPrep #StudyTips #StudentLife); FB 942 chars rewritten story-driven with the inline App Store link, plain share ask ("send them this one"), 4 hashtags; requirement line before the hashtags on both. Look: law library long table at dusk — first law-library scene; green-shaded banker's lamp in a warm gold pool over dark leather casebooks with deep indigo-blue light from an arched window, photo B low angle on the casebook stack with one gold page marker and a plain face-down phone; distinct from all 12 recent looks (no desk lamp pool, no kitchen, no carrel, no bus, no lecture hall, no café, no floor, no quad; the gold is a green-shaded lamp and a page marker in deep wood, not a highlighter, pencil, mug, cup lid, tab, rail, grab pole, marker-on-lectern or sticky pad). Fresh shoot (prefixes sd-social-20261110-a/-b), both photos first takes passed vision QA (no legible words, no faces, no screens/UI, exactly one dominant gold element each, indigo shadows, photoreal). Dry-run previews vision-checked (slides 1/3/7: text complete, no overflow, colours from §3). Scheduled 2026-11-19T17:00:00Z (Thu) — inside the row's week (Nov 16–22), 17:00–20:00Z window, 20h gap checked (last published 2026-11-09T14:49Z; only the stuck 2026-05-30 `publishing` post, §9 owner Robert). Gate 1 PASS. Not reviewed by Claude: claude-consult OAuth session expired (exit 2, retried twice); post built from the §6 row, §3 house look and §5 claim sheet alone. || 2026-11-11 | built `snapdeck-nov16-4` (post 6af47dcb88d54607ad57), §6 Nov 16 #4 "Notes in handwriting only you can read?" (reel, Snap it) | IG/FB not yet published (scheduled 2026-11-22T17:00Z) · funnel 7d (11-04→11-11): profile taps 0, site landings 0, App Store taps 0, pageviews 0 (prev 4) — product-focused per the flat funnel | — (built, not yet published) | 4-shot reel (15.5 s + 3 s end card): still A hook (2.5 s, "Only you can read this." at 0 s), LTX c1 slow push-in on the scrawl (3.5 s, "Point your camera at it."), still B blank-card fan with the gold clip (3.0 s, "You get a deck in seconds."), LTX c3 near-still on the cleared desk (3.5 s, "One card off? Fix it in a tap."); clip sound kept low (volume 0.15). All copy verbatim-checked against the §5 claim sheet ("Point your camera at your textbook, lecture slides or messy handwriting — SnapDeck AI turns them into flashcards in seconds.", "Usually. Clear handwriting in decent light works well; a rushed page photographed in a dark room is harder.", "Not quite right? Edit any card in a tap.", "Flip, answer, mark it Know it or Review. SnapDeck keeps score so you stop re-reading the stuff you already know.", "Cards you miss come back.", "Free to start", "3 new decks every month"); no numbers beyond the free-tier claim. CTA "Download free on the App Store" (end card + sub "Free on the App Store" + real icon, assets/snapdeck/app-icon.png); the "Tag a friend" finals CTA stays reserved for Nov 23–Dec 14 rows. IG 725 chars, 0 emoji, 1 question, 5 hashtags (#SnapDeckAI #Flashcards #StudyNotes #StudyTips #ExamPrep); FB 1061 chars rewritten story-driven, inline App Store link, plain share ask, 4 hashtags; requirement line before the hashtags on both. Highlighter skin (alternating the 11-08 Lamp reel); music v1 a-major (per the §6 assignment; last used 10-21, seven reels back). Fresh shoot (prefix sd-social-20261111*): 3 stills + 2 LTX clips; still C re-shot once (t1 rendered three gold objects — lamp + gold mug + pencil → t2 black pencil, white mug, lamp only); all stills and first/mid/last clip frames vision-QA'd (no legible text, no screens, no faces, exactly one gold element — brass lamp or gold card clip — indigo shadows, no drift). Render: machine checks PASS (15.5 s, hook at 0 s, −13.9 LUFS); the end-card hit true peak −0.7 dBTP (the template limiter misses it, as on the 10-19/10-21/10-29 reels) → targeted 9 dB dip on 12.0–14.5 s of the delivered MP4 (video untouched, AAC 192k) → −1.4 dBTP, −14.2 LUFS (evidence: out/snapdeck-nov16-4/snapdeck-nov16-4-delivered.mp4). Look: macro desk scene at night, brass lamp warm gold pool over an unreadable handwriting page and blank flashcards on dark wood, deep indigo shadows, cold blue window light far back — first macro-lamp scene; distinct from all 12 recent looks (not the 11-08 blue-hour desk with stacked textbooks + gold tabs, not the 10-27 sloping-window desk with a gold pencil, no law library, quad, break room, café, white desk, bus, lecture hall, floor, corridor or seminar room; the gold is a brass lamp + gold card clip, not a highlighter, mug, cup lid, marker, rail, grab pole, pumpkin, binder or tab). Gate 1 PASS. Not reviewed by Claude: claude-consult OAuth session expired and could not be refreshed (exit 2, both design and review calls). Motion repo commit: docs/snapdeck-nov16-4.md, reels/snapdeck-nov16-4.json, assets/snapdeck-nov16-4/; NAS /nas/spark/videos/snapdeck-nov16-4/. 
- 2026-11-12 — no row due tonight: the first `queued` §6 row is Nov 23 #1 and its
  week starts Mon Nov 23 (11 days out; first due night is Nov 16). §7 review not
  due (not Monday — the §7 procedure runs Mondays). `plan_prune` removed the
  published Nov 16 #4 row (6af47dcb88d54607ad57, published 2026-11-11T14:46Z —
  1 day before its recorded slot, consistent with the platform publishing
  ready posts in the first 15-min cycle once the 20 h gap is met, §8
  2026-10-22). Funnel 7d (11-05→11-12): profile taps 0, site landings 0,
  App Store taps 0 (3 pageviews, 2 visits prev 7d) — still no attributed
  social traffic. Schedule checked: no `failed` posts to reschedule; only the
  stuck 2026-05-30 `publishing` post (6a0ab5e70017d53c950c, §9 owner Robert)
  and the ready Nov 16 #3 post at 2026-11-19T17:00Z. Next build: Nov 23 #1
  (reel, No signal, Lamp · v5 c-min), due from the night of Nov 16.

- 2026-10-15 — file created (spark#140): the SnapDeck nightly social job reads
  this file. Own look set in §3: indigo/white/gold text slides from the site
  tokens, the "desk level, one gold mark" photo style, Highlighter/Lamp reel
  skins and the SnapDeck music order. Baseline in §5 (101 feed posts Apr–Sep
  2026, median reach 0). §6: 71 rows, week of Oct 19, 2026 – week of Feb 15,
  2027, all `queued`.
- 2026-10-15 — built `snapdeck-oct19-1` (post 6ad0f5e90cad8c24dd40), §6 Oct 19 #1
  “Midterm Friday. An 80-page PDF just landed.” (reel, Snap it). First reel
  ever; Highlighter skin, music v3 e-min, PDF import; scheduled 2026-10-22T18:00Z.
  Audio: the v3 bed + frame-0 hit rendered to +0.7 dBTP (sibling reels -0.1 to
  -1.8); delivered MP4 limited with a two-pass loudnorm to -13.9 LUFS / -1.3 dBTP.
  Production note: Flux ignores negative prompts, so several stills had injected
  laptops/phones/half-legible letters and were re-shot; compositions were anchored
  to plain-wall / no-electronics scenes to keep §3 clean.

- 2026-10-16 — built `snapdeck-oct19-2` (post 6ad2255a1c51d71b6804), §6 Oct 19 #2
  "Midterm chapter re-read twice, still blank?" (carousel, Ranked). Study mode
  (Know it / Review); 8 slides, 2 fresh photos (library carrel desk-level with
  brass lamp, straight-overhead cards + yellow pencil), rust-and-gold autumn sun
  with indigo shadows; scheduled 2026-10-22T18:00Z. Product-focused, per the
  funnel (0 social-attributed visits, 0 App Store taps). Ranking runs 4 → 1,
  re-reading worst; the Nov 9 #2 and Nov 30 #2 rows reuse these methods —
  reword them when their turn comes.

- 2026-10-19 — built `snapdeck-oct26-1` (post 6ad627f9c0baa0c35667), §6 Oct 26 #1
  "Clocks went back. Dark by 5. Three bio chapters left before Thursday." (reel,
  1 a.m.). Dark mode + study mode support copy (Know it / Review, cards you miss
  come back, keeps score); Lamp skin (clean — alternating the 10-15 reel's
  Highlighter), music v4 d-major (next after v3 in the SnapDeck order); CTA
  "Try SnapDeck AI free"; scheduled 2026-11-01T18:00Z (Sun) — the Thursday slot
  is kept for the Halloween row (Oct 26 #3, "post by Oct 29"); the clock-change
  hook is fresh for the US (Nov 1) and already true for the UK/EU (Oct 25).
  Fresh window-seat shoot (prefix sd-social-20261019): blue hour, white-enamel
  lamp pool, gold mug as the single gold, indigo shadows; still retakes s2 t2,
  s3 t2, s5 t3 (first takes rendered brass/banker's lamps), each still
  vision-checked (no legible text, no electronics, no faces, one gold object).
  LTX: only 1 of the designed 3 clips survived — c3 (first + last frame
  checked clean); the c1/c5 window-seat clips drifted on both takes (melting
  lamp, vanishing book/mug, hard camera zoom) and failed frame QA twice each,
  so shots 1 and 5 run as stills with the template's slow push-in. Render WARN:
  the 15.5 s end-card hit was hard-clipped at full scale (template true-peak
  limiter missed it; render check 0.2 dBTP / 4.0 dB). Delivered MP4 (video
  untouched, audio AAC 192k) applies a targeted 4 dB dip on 15.40–15.95 s →
  −1.2 dBTP, ≈ −14 LUFS (evidence: out/snapdeck-oct26-1/delivered-ebur128-check.txt).
  Motion repo commit db0c0bd; NAS /nas/spark/videos/snapdeck-oct26-1/.

- 2026-10-20 — built `snapdeck-oct26-2` (post 6ad779edecf862f50594), §6 Oct 26 #2
  "One chapter of anatomy notes. 20–40 minutes of copying. Or seconds?" (carousel,
  By hand vs SnapDeck). Makes the site comparison row "building a deck from one
  chapter: 20–40 minutes of copying" vs "Seconds" concrete with one anatomy chapter.
  8 slides, photo-led (4 fresh photos + 4 short text slides), order T P T P T P P T;
  kitchen table in flat grey overcast daylight, cool blue-grey light with deep indigo
  shadows, one pad of yellow sticky notes as the only gold (index cards in a rubber
  band, an overhead card fan, a face-down phone over the page, a cleared table).
  Product-focused per the flat funnel (0 attributed visits, 0 App Store taps). CTA
  "Download free on the App Store" + "Save this for exam season"; 5 hashtags
  (#SnapDeckAI #AIFlashcards #Flashcards #StudyNotes #StudyTips); scheduled
  2026-10-28T18:00:00Z (Wed) — Thursday kept for the Halloween row (Oct 26 #3).
  Fresh shoot (prefix sd-social-20261020); all 4 photos vision-QA'd and re-shot:
  s2 hero fixed to index cards in a rubber band + indigo; s4 injected laptop removed
  + indigo; s6 (3rd take) two mid-frame hands and a COBRA logo/text on the phone back
  removed (plain featureless back, screen hidden); s7 fixed to exactly one gold
  (yellow pad) with a clear rubber band + indigo. Slide 1 hook restructured to a
  3-line material headline (number moved to the body) after the 5-line wrap split
  "20–40 / minutes". Claude review: items 1–12 PASS; slide 1 wrap fixed, P4
  top-left confirmed zero-legibility (blurred diagram), P6 anatomy labels accepted as
  unreadable.

- 2026-10-21 — built `snapdeck-oct26-3` (post 6ad8c4ef09aef52c3f91), §6 Oct 26 #3
  "Scariest thing this Halloween: the whiteboard your TA is about to wipe." (reel,
  Snap it). Photos of whiteboards: whiteboard → deck, Halloween humour frame;
  product-focused per the flat funnel (0 attributed visits, 0 App Store taps).
  Highlighter skin (alternating the 10-19 reel's Lamp), music v1 a-major (next
  after v3, v4 in the SnapDeck order); CTA "Download free on the App Store" (end
  card + sub "Free on the App Store" + real icon, hash-verified 2026-10-21);
  scheduled 2026-10-29T17:00:00Z (Thu) — Thursday per §4 and the Halloween row's
  "post by Oct 29"; 20 h gap checked against the schedule (no upcoming posts;
  latest published 2026-10-20T14:31Z). Fresh shoot (prefix sd-social-20261021):
  5 stills + 2 LTX clips. Retakes: s2 t1 (Flux injected a piece of black chalk,
  no gold object → t2 yellow marker in the tray); c1 t1 and c4 t1 (push-in too
  deep — window/pumpkin and marker out of the last frame, c4 grew a scratch →
  t2 with a "stay fully in frame" anchor; the thin line on c4 is the source
  still's faint smudge, consistent across the clip — not drift). All stills and
  both clips' first/last frames vision-QA'd (no legible text, no electronics,
  no faces, exactly one gold object — pumpkin s1/s5, yellow marker s2/s4,
  highlighter s3 — indigo shadows, white whiteboard). Render: all checks PASS;
  true peak +0.1 dBTP at the end-card hit (same as 10-19) → targeted 4 dB dip on
  15.35–16.35 s of the delivered MP4 (video untouched, AAC 192k) → −1.4 dBTP,
  −14.1 LUFS (evidence: out/snapdeck-oct26-3/delivered-ebur128-check.txt).
  Claude review: round 1 FAIL (FB emoji on the hook line — moved to the
  body; repo edits pending) → round 2 PASS after the §8/§6 updates; the
  reviewer withdrew the round-1 complaint about the pruned Oct 26 #2 row. Motion repo commit
  d1de557; NAS /nas/spark/videos/snapdeck-oct26-3/.

- 2026-10-22 — no row due tonight: the first `queued` §6 row is Nov 2 #1 and its
  week starts Nov 2 (11 days out); §7 review not due (not Monday; the oldest
  published post, 6ad0f5e90cad8c24dd40, went out 2026-10-15T19:31Z — outside the
  7–13 day window). Pruned the §6 Oct 26 #3 row (6ad8c4ef09aef52c3f91, published
  2026-10-21T14:30Z). Observations from the platform read: (a) all five built
  posts (Oct 19 #1–#2, Oct 26 #1–#3) published earlier than the slots the §8
  build rows record (e.g. Oct 26 #1: published 2026-10-19T17:00Z against the
  recorded 2026-11-01T18:00Z slot); in four docs `publishedAt` is days before
  `scheduledAt` and the `scheduledAt` is still future, and two carry
  `errorMessage: Failed on: instagram` despite `status: published` — whatever the
  publish path was, it did not follow the recorded slots; next builds should
  record the actual publish path, not only the intended slot. (b) All five have
  every metrics field and `metricsUpdatedAt` null 3–7 days after publish —
  collect-metrics (every 2 h) has written nothing; the §9 check (first new
  carousel 6ad2255a1c51d71b6804, 3 days old) fails; opened
  12fdk/snapdeck.12f.dk#27. The stuck `publishing` post 6a0ab5e70017d53c950c
  (since 2026-05-30) still sits in the schedule (§9, owner Robert).

- 2026-10-26 — built `snapdeck-nov2-1` (post 6adf67ec442d20ba79bc), §6 Nov 2 #1
  "Basement seminar room, zero bars, quiz in 20 minutes." (reel, No signal).
  Works offline; product-focused per the flat funnel (0 social-attributed
  visits, 0 App Store taps 7d). Lamp skin (alternating the 10-21 reel's
  Highlighter), music v5 c-min (next after v3, v4, v1 in the SnapDeck order);
  CTA "Download free on the App Store" (end card + sub "Free on the App Store"
  + real icon, hash-verified 2026-10-26); scheduled 2026-11-05T17:00:00Z (Thu)
  — inside the row's week (Nov 2–8), 20 h gap checked (latest published
  2026-10-21T14:30Z; only the stuck 2026-05-30 `publishing` post in the
  schedule, §9 owner Robert). Fresh shoot (prefix sd-social-20261026): 5 stills
  + 2 LTX clips (c1 slow dolly down the corridor, c4 near-static gold rail);
  all first takes passed vision QA (every still + first/last/mid clip frame:
  no legible text, no screens, no faces, one gold element); no retakes.
  Render: all machine checks PASS (19.0 s, hook at 0 s, −13.9 LUFS,
  −1.4 dBTP — no targeted dip needed). Frame-0 headline uses the design's
  trimmed "Zero bars. Quiz in 20 minutes." (≤ 6 words); the full row hook
  opens the IG caption. Watch: the platform published the five earlier posts
  before their recorded slots (§8 2026-10-22); record this post's actual
  publish path when it goes out. Motion repo commit 9dcd224; NAS
  /nas/spark/videos/snapdeck-nov2-1/.

- 2026-10-28 — built `snapdeck-nov2-3` (post 6ae204c5a80dd396a885), §6 Nov 2 #3
  "Reading week: five modules, five piles of notes. Start here." (carousel, One deck
  per subject). A deck per subject + photo → deck + study mode (Know it / Review,
  cards you miss come back); product-focused per the flat funnel (0 profile taps,
  0 site landings, 1 site visit, 0 App Store taps 7d). 7 slides T P T P T T T:
  slide 1 the hook, 2 fresh photos, 5 text, 7 the CTA. CTA "Download free on the
  App Store" + allowed carousel addition "Save this for exam season"; 5 hashtags
  (#SnapDeckAI #AIFlashcards #StudyNotes #StudyTips #ReadingWeek); requirement
  line before the hashtags; FB caption rewritten story-driven with the inline App
  Store link and 3 hashtags. Honest framing: the hook says "five modules" but the
  free tier is "3 new decks every month" — captions and slides say "a deck per
  pile" / "a deck per subject", never "five decks". Scheduled
  2026-11-05T17:00:00Z (Thu) — inside the row's week (Nov 2–8), §4 preferred day,
  20 h gap checked (latest published 2026-10-27T14:31Z; the next scheduled post
  sits at 2026-11-08T17:00Z, 72 h away; only the stuck 2026-05-30 `publishing`
  post in the schedule, §9 owner Robert). Watch: the platform published the
  earlier posts before their recorded slots (§8 2026-10-22); record this post's
  actual publish path when it goes out. Fresh shoot (prefix
  sd-social-20261028 / sd-social-20261028b): photo A five muted hardcover
  binders (teal, grey, cream, plum) with one gold-yellow stacked loose on oak
  floorboards, floor-level 35 mm, low late-afternoon amber autumn sun, long deep
  indigo shadows (t4 after t1/t2 rendered books and t3 notebook pads — vision-QA
  retakes); photo B close floor-level 50 mm, the gold binder's corner in sharp
  focus with muted indigo/slate binders blurred behind, amber sun streak, deep
  indigo shadows (t2 after t1 rendered legible cursive names). Both finals
  vision-QA'd: no legible text, no screens, no faces, exactly one gold object,
  indigo shadows, real floorboards. Look: student-flat floor at floor level,
  muted binder stack with one gold-yellow under low amber autumn sun, deep indigo
  shadows — distinct from all recent looks (not the 10-27 pre-dawn grey desk,
  not the 10-20 overcast kitchen, no carrel, no window seat, no corridor, no
  seminar room). Claude review: round 1 FAIL (expected — post not yet created and
  marketing.md not yet edited) → round 2 after creation and the §6/§8 edits.

- 2026-10-27 — built `snapdeck-nov2-2` (post 6ae0b2e04070d4eed057), §6 Nov 2 #2
  "Read your notes three times and still blanked? That's the testing effect."
  (carousel, Science, no numbers). Testing effect named qualitatively
  (Roediger & Karpicke, 2006 — the only citation, no numbers, no other
  studies); product-focused per the flat funnel (0 attributed social visits,
  0 App Store taps 7d): photo → deck → study mode (Know it / Review, cards you
  miss come back). 7 slides T P T P T T T: slide 1 the hook, 2 fresh photos,
  5 text, 7 the CTA. CTA "Download free on the App Store" + allowed carousel
  addition "Save this for exam season"; 5 hashtags (#SnapDeckAI #AIFlashcards
  #ExamPrep #StudyTips #Midterms); requirement line before the hashtags; both
  captions end on the A/B question (re-reading vs quizzing first); FB caption
  rewritten story-driven with the inline App Store link and 3 hashtags.
  Scheduled 2026-11-08T17:00:00Z (Sun) — inside the row's week (Nov 2–8), 20 h
  gap checked (latest published 2026-10-26T15:01Z; only the stuck 2026-05-30
  `publishing` post in the schedule, §9 owner Robert). Watch: the platform
  published the earlier posts before their recorded slots (§8 2026-10-22);
  record the actual publish path when this one goes out (deployed
  publish-social posts in the first 15-min cycle once the 20 h gap is met,
  ≈ 2026-10-28T11:00Z). Fresh shoot (prefix sd-social-20261027): 2 stills,
  desk-level side-on under a sloping roof window (closed face-down booklet,
  gold pencil, white tea mug, steam) and a tight macro (pencil tip at the
  paper edge, smudged marks); both first takes passed vision QA (no legible
  text, no screens, no faces, exactly one gold object, indigo shadows); no
  retakes. Look: top-floor student room desk under a sloping roof window,
  pre-dawn steel-blue grey with first pale light and deep indigo shadows, one
  gold pencil on a closed face-down exam booklet, tea steam backlit by the
  window — distinct from all six recent looks (not the 10-20 overcast
  kitchen: no sticky pad, no index cards, no overhead fan). Claude review:
  round 1 FAIL (expected — post not yet created and marketing.md not yet
  edited) → round 2 after creation and the §6/§8 edits above.

- 2026-10-29 — built `snapdeck-nov2-4` (post 6ae35c26b2627843b215), §6 Nov 2 #4 "Lecturer flew
  through 40 slides in 50 minutes. You got photos of 12." (reel, Snap it). Projector slides →
  deck → study mode; product-focused per the flat funnel (0 profile taps, 0 landings, 1 site
  visit, 0 App Store taps 22→29 Oct). Look: empty tiered lecture hall from the back row, lit only
  by a cold blue-violet projector beam with drifting dust and a soft blank-screen glow, deep
  indigo shadows between the seat rows, one yellow whiteboard marker on the lectern ledge as the
  only gold — new vs all recent looks (no sun/amber; no desk/floor/carrel/kitchen/window-
  seat/corridor/seminar room; the gold is a whiteboard marker, not a highlighter, pencil, sticky,
  mug, rail or pumpkin). Highlighter skin (alternating the 10-26 Lamp reel); music v0 c-major
  (next after v3, v4, v1, v5 in the SnapDeck order). CTA "Download free on the App Store" (end
  card + sub "Free on the App Store" + real icon, hash-verified 2026-10-29). Scheduled
  2026-11-03T17:00:00Z (Tue) — inside the row's week (Nov 2–8), 17:00–20:00Z window; the
  preferred Thu Nov 5 and Sun Nov 8 17:00Z slots were recorded for nov2-1/nov2-3/nov2-2 but those
  posts already published early (latest published 2026-10-28T14:31:47Z), so the live schedule had
  no taken slot inside the week (checked 2026-10-29; only the stuck 2026-05-30 `publishing` post,
  §9 owner Robert). Fresh shoot (prefix sd-social-20261029): 5 stills + 3 LTX clips (c1 push
  toward the screen, c3 hand raises the phone seen from behind, c5 lift down the aisle; stills B
  dust-in-beam, D back-row desk); retakes s1 t1 (a figure on stage + a second gold object), s3 t1
  (multiple attendees in the midground), s4 t1 (blurred background silhouettes) → finals s1 t2 /
  s3 t2 / s4 t2; every still and first/middle/last clip frame vision-QA'd (no legible text, no
  screens, no faces, exactly one gold element, indigo shadows). Render: all machine checks PASS
  (19.0 s, hook at 0 s, −13.9 LUFS, −1.4 dBTP — no dip needed). Frame-0 headline trimmed to "40
  slides. 12 photos." (4 words); the full hook opens the IG caption. Gate 1: dropped the design's
  FB "The other 28 are gone" scenario sentence (the design's own risk note); the FB "Tuesday's
  bio slides / Friday's law reading" line is scenario framing, not a claim. Claude design
  20261029-1507 → review round 1 PASS with 2 minor fixes (IG claim line now verbatim "Photos &
  slides — pages, whiteboards, projector shots."; the spec's post field re-rendered to match).
  Motion repo commit (docs/snapdeck-nov2-4.md, reels/snapdeck-nov2-4.json, assets/snapdeck-
  nov2-4/); NAS /nas/spark/videos/snapdeck-nov2-4/. Watch: the platform published the earlier
  posts before their recorded slots (§8 2026-10-22); record this post's actual publish path when
  it goes out.

- 2026-11-07 — no row due tonight: the first `queued` §6 row is Nov 16 #1 and its
  week starts Mon Nov 16 (9 days out; first due night is Nov 9); §7 review not
  due (not Monday — the §7 procedure runs Mondays). `plan_prune` removed nothing
  (no `posted`/published `built` rows). Funnel 7d (10-31→11-07): profile taps 0,
  site landings 0, App Store taps 0 (3 pageviews, 2 visits, 2 visitors) — still
  no attributed social traffic. Schedule checked: no `failed` posts to
  reschedule; only the stuck 2026-05-30 `publishing` post (6a0ab5e70017d53c950c,
  §9 owner Robert). Next build: Nov 16 #1 (reel, Countdown, Lamp · v4 d-major),
  due from the night of Nov 9.

- 2026-11-06 — no row due tonight: the first `queued` §6 row is Nov 16 #1 and its
  week starts Mon Nov 16 (10 days out; first due night is Nov 9); §7 review not
  due (not Monday — the §7 procedure runs Mondays). Pruned the published §6
  Nov 9 #4 row (6aec905740c330d1cc2a, published 2026-11-05T14:31:11Z — 7 days
  before its recorded 2026-11-12T17:00Z slot, consistent with the platform
  publishing ready posts in the first 15-min cycle once the 20 h gap is met,
  §8 2026-10-22; next builds record the actual publish path when it goes out).
  Funnel 7d (10-30→11-06): profile taps 0, site landings 0, App Store taps 0
  (3 pageviews, 2 visits) — still no attributed social traffic. Schedule checked:
  no `failed` posts to reschedule; only the stuck 2026-05-30 `publishing` post
  (6a0ab5e70017d53c950c, §9 owner Robert). Next build: Nov 16 #1 (reel,
  Countdown, Lamp · v4 d-major, due from the night of Nov 9).

- 2026-11-13 — no row due tonight: the first `queued` §6 row is Nov 23 #1 and its
  week starts Mon Nov 23 (10 days out; first due night is Nov 16). §7 review not
  due (not Monday — the §7 procedure runs Mondays). `plan_prune` removed nothing
  (no `posted`/published `built` rows — Nov 16 #1, #2, #4 published Nov 8–11 and
  pruned; Nov 16 #3 still `built`/publishing at 2026-11-19T17:00Z). Funnel 7d
  (11-06→11-13): profile taps 0, site landings 0, App Store taps 0 (pageviews 0
  / prev 3, visitors 0 / prev 2) — still no attributed social traffic. Schedule
  checked: no `failed` posts to reschedule; only the stuck 2026-05-30
  `publishing` post (6a0ab5e70017d53c950c, §9 owner Robert) and the ready Nov 16
  #3 post at 2026-11-19T17:00Z. Next build: Nov 23 #1 (reel, No signal, Airplane
  mode, Lamp · v5 c-min), due from the night of Nov 16.

- 2026-11-14 — no row due tonight: the first `queued` §6 row is Nov 23 #1 and its
  week starts Mon Nov 23 (9 days out; first due night is Nov 16). §7 review not
  due (Saturday — the §7 procedure runs Mondays). `plan_prune` removed nothing
  (no `posted`/published `built` rows — Nov 16 #3 still
  `built`/publishing at 2026-11-19T17:00Z). Funnel 7d (11-07→11-14): profile
  taps 0, site landings 0, App Store taps 0 (pageviews 0 / prev 3, visitors 0 /
  prev 2) — still no attributed social traffic. Schedule checked: no `failed`
  posts to reschedule; only the stuck 2026-05-30 `publishing` post
  (6a0ab5e70017d53c950c, §9 owner Robert) and the Nov 16 #3 post at
  2026-11-19T17:00Z. Next build: Nov 23 #1 (reel, No signal, Airplane mode,
  Lamp · v5 c-min), due from the night of Nov 16.
- 2026-11-15 — no row due tonight: the first `queued` §6 row is Nov 23 #1 and its
  week starts Mon Nov 23 (8 days out; its first due night is tomorrow, Nov 16).
  §7 review not due (Sunday — the §7 procedure runs Mondays). `plan_prune`
  removed nothing (no `posted`/published `built` rows — Nov 16 #3 still
  `built`/publishing at 2026-11-19T17:00Z). Funnel 7d (11-08→11-15): profile
  taps 0, site landings 0, App Store taps 0 (pageviews 1 / prev 3, visitors 1 /
  prev 2) — still no attributed social traffic. Schedule checked: no `failed`
  posts to reschedule; only the stuck 2026-05-30 `publishing` post
  (6a0ab5e70017d53c950c, §9 owner Robert) and the Nov 16 #3 post at
  2026-11-19T17:00Z. Next build: tomorrow, Nov 23 #1 (reel, No signal,
  Airplane mode, Lamp · v5 c-min) — first due row; fresh shoot required, scene
  per the row (tray table at a window seat, wing at sunset, notebook and
  pencil, phone face-down).



- 2026-11-17 — built `snapdeck-nov23-2` (post 6afc62df80d6e2d1d91d), §6 Nov 23 #2 "Back from Thanksgiving break, finals in 10 days: the plan." (carousel, Countdown) | IG/FB not yet published (scheduled 2026-11-29T17:00Z) · funnel 7d (11-10→11-17): profile taps 0, site landings 0, App Store taps 0 (3 pageviews, 3 visits, only referrer robert-jensen.dk=1) — product-focused per the flat funnel | — (built, not yet published) | 7-slide carousel T P T T P T T (slides serialized 1591 chars, under the 2048 budget); slide 1 hook from the row (headline "Back from break. Finals in 10 days." + "The notebooks are a mess. Here's the plan."). Photo → deck + study-mode claims verbatim-checked against the §5 claim sheet ("Point your camera at your textbook, lecture slides or messy handwriting — SnapDeck AI turns them into flashcards in seconds.", "Flip, answer, mark it Know it or Review. SnapDeck keeps score so you stop re-reading the stuff you already know.", "Cards you miss come back.", "Due cards surface first.", "Percent mastered per deck and per week", "Free to start", "3 new decks every month"); "finals in 10 days" is the row's scenario number, not a statistic. CTA "Download free on the App Store" + allowed carousel addition "Save this for exam season" (the "Tag a friend" finals CTA stays with the Nov 23 #1 reel, which already used it). IG 722 chars, 0 emoji, 1 question, 5 hashtags (#SnapDeckAI #AIFlashcards #ExamPrep #StudyTips #FinalsWeek); FB 821 chars rewritten story-driven, inline App Store link, plain share ask ("send them this one"), 4 hashtags; requirement line before the hashtags on both. Look: family kitchen table at dusk — first family-kitchen scene; worn walnut, spiral notebooks with unreadable scrawl and loose handouts, a mustard-yellow enamel pie dish with the last of a dark pecan pie as the only gold (a new gold object — not a lamp, highlighter, pencil, mug, lid, tab, marker, pole, binder or sunset), warm tungsten wash with the bulb out of frame, deep indigo-blue dusk window and indigo shadows under the table; photo B close from the table end on blank index cards + notebook with the dish as distant bokeh. Fresh shoot (prefix sd-social-20261117a/a2, sd-social-20261117b): photo A t1 failed vision QA (phone face-up, screen visible; golden pie crust) → t2 re-shot with no device in frame and dark-brown pie filling, passed; photo B first take passed. All 7 dry-run previews vision-checked (text complete, no overflow); layout bar. scheduledAt 2026-11-29T17:00Z (Sun) — inside the row's week (Nov 23–29), §4 preferred day, 17:00–20:00Z window; Thu Nov 26 is Thanksgiving itself, which would contradict the "back from break" framing; ≥20 h from the publishing Nov 16 #3 post at 2026-11-19T17:00Z and the published Nov 23 #1 reel at 2026-11-16T15:01Z. Gate 1 PASS; Claude design 20261117-1506, review round 1 PASS with 1 minor (the §6/§8 bookkeeping this row records). Watch: the platform has published ready posts early in prior weeks (§8 2026-10-22) — record the actual publish path when it goes out.

| 2026-11-18 | built `snapdeck-nov23-3` (post 6afdb7de085b1efefdea), §6 Nov 23 #3 "Sunday night after break: six lectures to catch up on." (reel, 1 a.m.) | IG/FB not yet published (scheduled 2026-11-26T17:00Z) · funnel 7d (11-11→11-18): profile taps 0, site landings 0, App Store taps 0 (3 pageviews, 2 visitors, only referrer robert-jensen.dk=1) — product-focused per the flat funnel | — (built, not yet published) | 5-shot reel (16.0 s body + 3 s end card = 19.0 s): still A overhead open suitcase (3.0 s, hook "Six lectures. One Sunday night." at 0 s), LTX c2 floor-level drift from B2 (3.5 s, trim 0.5, "Point your camera at it.", volume 0.15), still C overhead macro blank cards + face-down phone (3.0 s, "A deck before you\u2019ve found a pen."), LTX c4 near-static shimmer from D (3.5 s, trim 0.5, "Cards you miss come back.", volume 0.15), still E blue-hour window + suitcase corner (3.0 s, "Free to start."). Photo→deck/study-mode claims verbatim-checked against the §5 claim sheet ("Point your camera at your textbook, lecture slides or messy handwriting — SnapDeck AI turns them into flashcards in seconds.", "A textbook page, a lecture slide, your own scribbles. Take the photo and you have a deck before you\u2019ve found a pen.", "Flip, answer, mark it Know it or Review. SnapDeck keeps score so you stop re-reading the stuff you already know.", "Cards you miss come back.", "Free to start", "3 new decks every month"); "six lectures" is the row\u2019s scenario number, not a statistic. CTA "Download free on the App Store" (default; the "Tag a friend who needs this for finals" CTA stays with Nov 23 #1 per the 2026-11-17 row; end card + sub "Free on the App Store" + real icon, hash-verified 2026-11-18). IG 665 chars, 0 emoji, 1 question, 5 hashtags (#SnapDeckAI #AIFlashcards #StudentLife #StudyTips #ExamPrep); FB 1029 chars rewritten story-driven with the inline App Store link, plain share ask ("send them this one"), 4 hashtags; requirement line before the hashtags on both. Highlighter skin (alternating the 11-16 Lamp reel); music v0 c-major (next in the SnapDeck order v3, v4, v1, v5, v0, v2 after v5 on 11-16; last used 10-29, seven reels back; the §6 row assigns v0). Fresh shoot (prefix sd-social-20261118): 5 stills (A, B, C, D, E) + 2 LTX clips (c2, c4). B t1 failed the one-gold rule (fairy-light warm wash across the whole wall as a second gold zone) → B2 dimmer/farther lights passed; A, C, D, E first takes passed. All stills and first/mid/last clip frames vision-QA\u2019d (no legible words, no screens, no faces, exactly one gold element — the fairy-light string — indigo-violet shadows). Render: all machine checks PASS (19.0 s, hook at 0 s, −13.9 LUFS, −1.4 dBTP — no targeted dip needed). Look: dorm floor at night, half-unpacked charcoal suitcase with lecture notes spilling onto a grey rug, gold fairy-light string as the only gold, cold indigo-violet window glow, floor-level and overhead views — first dorm-floor/suitcase night scene; distinct from all 12 recent looks (10-28 was a floor binder stack in amber daytime sun; 11-16 an airplane at sunset; no lamp pool, kitchen, carrel, bus, café, lecture hall or quad; the gold is a fairy-light string, not a highlighter, pencil, mug, lid, tab, marker, pole, binder, dish or sunset). Gate 1 PASS; Claude design 20261118-1509, review round 1 PASS with 2 minor (FB science line → claim-sheet line, fixed before create; §6/§8 edits done after create). Scheduled 2026-11-26T17:00Z (Thu) — inside the row\u2019s week (Nov 23–29), §4 window 17:00–20:00Z, ≥20 h from 11-19T17:00Z (Nov 16 #3) and 11-29T17:00Z (Nov 23 #2); Sat 2026-11-28T17:00Z was the logged fallback (not needed). Watch: the platform publishes ready posts early once the 20 h gap is met (§8 2026-10-22); record the actual publish path when it goes out. Motion repo commit: docs/snapdeck-nov23-3.md, reels/snapdeck-nov23-3.json, assets/snapdeck-nov23-3/; NAS /nas/spark/videos/snapdeck-nov23-3/. |

- 2026-11-20 — no row due tonight: the first `queued` §6 row is Nov 30 #1 and its
  week starts Mon Nov 30 (10 days out; first due night is Nov 23). §7 review not
  due (Friday — the §7 procedure runs Mondays). `plan_prune` removed the
  published Nov 23 #4 row (6aff062e44a08357c0a2, published 2026-11-19T14:32Z —
  3 days before its recorded 2026-11-23T18:00Z slot, consistent with the
  platform publishing ready posts in the first 15-min cycle once the 20 h gap is
  met, §8 2026-10-22). Funnel 7d (11-13→11-20): profile taps 0, site landings
  0, App Store taps 0 (3 pageviews, 3 visits, 2 visitors, only referrer
  robert-jensen.dk=1) — still no attributed social traffic. Schedule checked:
  no `failed` posts to reschedule; only the stuck 2026-05-30 `publishing` post
  (6a0ab5e70017d53c950c, §9 owner Robert) and the Nov 16 #3 carousel at
  2026-11-19T17:00Z (publishing). Next build: Nov 30 #1 (reel, Countdown,
  Lamp · v2 g-min), due from the night of Nov 23.

- 2026-11-21 — no row due tonight: the first `queued` §6 row is Nov 30 #1 and
  its week starts Mon Nov 30 (9 days out; first due night is tomorrow,
  Nov 23). §7 review not due (Saturday — the §7 procedure runs Mondays).
  `plan_prune` removed nothing (no `posted`/published `built` rows). Funnel 7d
  (11-14→11-21): profile taps 0, site landings 0, App Store taps 0 (6
  pageviews, 5 visitors, 6 visits, only referrer robert-jensen.dk=1) — still
  no attributed social traffic. Schedule checked: no `failed` posts to
  reschedule; only the stuck 2026-05-30 `publishing` post
  (6a0ab5e70017d53c950c, §9 owner Robert) and the Nov 16 #3 carousel
  (6af328a22584cc1de91f), now 2 days past its 2026-11-19T17:00Z slot still in
  `publishing` — earlier posts published early, not late, so this one is worth
  watching. Next build: Nov 30 #1 (reel, Countdown, Lamp · v2 g-min, "Finals
  week: 4 exams in 5 days. Study what you don't know yet."), due tomorrow.
| 2026-11-23 | 6af47dcb88d54607ad57 "Notes so messy only you can read them." (reel, 1 a.m. / messy-notes) | IG r/l/c/s/sh n/a · FB r/l/c/s/sh n/a (collect-metrics wrote nothing; metricsUpdatedAt null, issue #27) · Umami 7d after publish (11-11→11-18): 0 pageviews, 0 visits, 0 IG/FB referrer visits, 0 appstore taps — not attributable (no /go hop) | NO-DATA | none — re-judge once collect-metrics fills metrics |
| 2026-11-23 | 6afb1908354238e7f109 "Flying home for Thanksgiving, finals the week after. Airplane mode, still studying." (reel, No signal) | IG r/l/c/s/sh n/a · FB r/l/c/s/sh n/a (collect-metrics wrote nothing; metricsUpdatedAt null, issue #27) · Umami 7d after publish (11-16→11-23): 0 pageviews, 0 visits, 0 IG/FB referrer visits, 0 appstore taps — not attributable (no /go hop) | NO-DATA | none — re-judge once collect-metrics fills metrics |
| 2026-12-08 | built `snapdeck-dec14-3` (postiz:cmxf7egle0015uw7rcxy7a165), §6 Dec 14 #3 "Last exam done. The 300 index cards on your floor: also done." (reel, 1 a.m., Decks on your phone) | IG/FB not yet published (scheduled 2026-12-14T17:00Z Mon — the week's Thu 12-17 / Sun 12-20 slots were held by #1/#2, both early-published on the platform Dec 7 / Dec 8; live schedule re-checked, no clash) · funnel 7d (12-01→12-08): 0 profile taps / 0 landings / 0 App Store taps (38 pageviews / 38 visitors vs 31/30) — product-focused | — (built, not yet published) | 19.0 s, 5 body shots + end card, 2 LTX clips (push-in over cards; lateral slide past a face-down phone), stills fresh (sd-social-20261208r; A/C re-rolled for cool pale low sun), every frame vision-QA'd: no text / faces / screens, one gold broom handle, phone always face-down; Lamp skin · v2 g-min (next in rotation); look: dorm floor, low cool morning sun stripe, gold broom — distinct from the 12 recent looks |
| 2026-12-09 | built `snapdeck-dec14-4` (postiz:cmxg7luyi001huw7r9iznoces), §6 Dec 14 #4 "No account, no email, no upload: what that means for your notes." (carousel, Yours only, No account/no upload) | IG/FB scheduled 2026-12-17T17:00Z Thu (Postiz publishes at scheduledAt; #1/#2 Thu 12-17 / Sun 12-20 slots already early-published Dec 7/8, live schedule clean, no clash) · funnel 7d (12-02→12-09): profile taps 0 / site landings 0 / App Store taps 1 (appstore-click), pageviews 45 vs 37 — product-focused | — (built, not yet published) | 7-slide T P T T P T T, serialized under the 2048 budget; two fresh 4:5 photos (A: closed indigo-grey notebook + one brass padlock on a frosty sash windowsill, high-key paper-white overcast late-morning light; B: overhead, one brass key on a blank card stack with navy band), padlock/key the only gold, indigo-lilac shadows, 0 retakes; look new vs the 12 recent (windowsill + high-key white + brass gold unused); IG 465 chars, 0 emoji, 0 questions, 5 hashtags #SnapDeckAI first; FB 746-char rewrite, inline App Store URL, plain share ask, 4 hashtags; claims verbatim (claim sheet + llms-full); CTA "Download free on the App Store" verbatim both captions + "Save this for exam season" on IG/slide 7; Claude review r1 FAIL (FB caption lacked the verbatim CTA; bookkeeping pending pre-create) → fixed, FB now "Download free on the App Store: <URL>" |
| 2026-12-10 | built `snapdeck-dec14-5` (postiz:cmxhnxp01001suw7r9xzlds4b), §6 Dec 14 #5 "Last review session before Friday's final, and the slides won't be posted." (reel, Snap it, Photos of slides) | IG/FB scheduled 2026-12-10T17:00Z Thu — first slot in §4's window after next-allowed 15:00Z; 20 h gap OK (last published 12-08T22:38Z), 5th feed post in the rolling 7 days · funnel 7d (12-03→12-10): profile taps 0 / site landings 0 / App Store taps 1 (pageviews 48 vs 36) — product-focused | — (built, not yet published) | 18.5 s reel: 5 body shots (3 stills + 2 LTX clips, 3.0/3.5/3.0/3.0/3.0 s) + 3 s end card with the real icon; Highlighter skin · music v3 e-min (last 6 reels v3,v4,v1,v5,v0,v2); overlays verbatim claim substrings (Photos & slides / Point your camera… / SnapDeck AI turns them… / Cards you miss come back.); fresh shoot — night tiered lecture hall from the side aisle at desk level, cold blue-white projector beam through dust, ink-indigo shadows, gold pencil the only gold (new vs Dec 3: afternoon, floor-height, scarf); all frames checked: no legible words, faces, phones or screens; IG CTA "Download free on the App Store", FB rewritten with link + share ask; set-status slug quirk: row had no slug cell after the spark#255 plan fill, matched on the Feature cell "Photos of slides" |
| 2026-12-14 | built `snapdeck-dec21-1` (postiz:cmxncrbdf000auw99tdfgpqm2) "Winter break, January exams: 4 ways to keep it fresh, ranked." (carousel, Ranked) | IG/FB scheduled 2026-12-14T17:00Z Mon (next-allowed 15:00Z + §4 window; 4th feed post in rolling 7d) · funnel 7d (12-07→12-14): 0 profile taps / 0 landings / 1 App Store tap (pv 50 vs 37) — product-focused | — | 9-slide T P T T T P T T T, 2 fresh 4:5 cottage-table photos (one gold enamel mug, snow-dusk window, ember haze no flame), vision-QA pass; single Cepeda citation; Claude review fixed 2 headlines + FB line; set-status matched on hook (feature cell ambiguous); watch early publish |
| 2026-12-15 | built `snapdeck-dec21-2` (postiz:cmxot0ug0000luw99b486wg4z), §6 Dec 21 #2 "Christmas-market menu in German? That's a vocab deck." (reel, Snap it, Vocab from anywhere) | IG/FB scheduled 2026-12-15T17:00Z Tue (first §4 window slot at or after next-allowed 15:00Z; 12-17 taken; 5 feed posts in rolling 7d) · funnel 7d (12-08→12-15): 0 profile taps / 0 landings / 1 App Store tap (pv 52 vs 37) — product-focused | — (built, not yet published) | 19.0 s: 5 body shots (c1 from A, still B, c2 from C, stills D/E; 3.5/3/3.5/3/3 s) + end card, 2 LTX clips vol 0.15; Lamp skin, v4 d-major (after v3 12-10); fresh shoot sd-social-20261215 — retakes A→00006 (menu text), B→00007 / C→00008 (two lanterns), D→00009 (sign text), E passed; stills + clip frames vision-QA: one gold (brass lantern), no words/faces/UI; shot-4 "It" capitalisation trim logged; render all PASS except true peak -0.9 dBTP + limiter 4.2 dB (logged as exception; brand shipped -0.7 on dec14-5); motion repo committed+pushed; Claude review round 1 FAIL = bookkeeping only, fixed |
| 2026-12-16 | built `snapdeck-dec21-3` (postiz:cmxq7tuno000uuw99eqebnva0), §6 Dec 21 #3 "January exam in 3 weeks, and it's Christmas: a 20-minute-a-day plan." (carousel, Countdown, Study mode) | IG/FB 2026-12-16T17:00Z Wed, first §4 slot ≥ next-allowed 15:00Z, 4th feed post in rolling 7d (12-17 taken) · funnel 7d: 0 profile / 0 landing / 0 App Store taps, pv 46 vs 45 — product-focused | — (built, not yet published) | 9-slide T P T T T T T P T; hook on text slide 1 (CLI renders photo slides without overlay; design's slide-8 payoff lines dropped to the caption); 2 fresh 4:5 photos, photo A re-shot ×3 — the tree kept rendering as several gold lights, so per the design fallback one warm gold table-lamp glow + a frosty December window; photo B overhead index cards + gold ribbon; vision-QA all pass; look: first living-room scene, sofa arm, indigo shadows, one gold lamp. Claude design + review PASS round 2. Early-publish watch: if Postiz publishes before 17:00Z, log the actual time. |
| 2026-12-17 | cmxf7egle0015uw7rcxy7a165 "Last exam done. The 300 index cards on your floor: also done." (reel, 1 a.m.) | IG r102/l0/c0/s0/sh0 · FB r0/l0/c0/s0/sh0 · Umami 7d: no /go hop, 0 App Store taps in 12-10 to 12-17 window | PASS (reach 102 >= 5) | keep series + format; no new 1 a.m. row added - plan already at the 5/week max in 4, next 1 a.m. row is Jan 4 #5; first row due after the Dec 21 week: Dec 28 #1 (week starts Mon Dec 28) |
| 2026-12-18 | cmxhnxp01001suw7r9xzlds4b "Last review session before Friday's final, and the slides won't be posted." (reel, Snap it, Photos of slides) | IG r1/l0/c0/s0/sh0 (views 5, skip 66%) · FB plays 0/reactions 0 · Umami 7d: 0 App Store taps (pv 41 vs 50) | FAIL (reach 1 <= 1 and eng 0) | no rewrite: next row Dec 28 #1 already names a concrete scene (cabin, no wifi) + exam (mocks in January); Snap it reel has 1 FAIL, no 2-in-a-row rotate-out |
| 2026-12-21 | built snapdeck-dec28-1 (postiz:cmxxd864r000fuw8twfmm9199), §6 Dec 28 #1 "No wifi. Mocks in January." (reel, No signal) | IG/FB 2026-12-21T17:00Z Mon, first §4 slot ≥ 15:00Z, 5th in rolling 7d · funnel: 0/0/1 App Store tap — product-focused | — | EXPLORE: first fully illustrated flat-vector reel (coral/teal/sun-yellow, punchy, no photography) — not §3/§5 precedent. 5 fresh 9:16 flat stills, vision-QA pass (no text/faces/phones); v1 a-major (free in last 6); 19.5 s, 5 shots + end card; verbatim claims; CTA "Try SnapDeck AI free"; Claude r1 fixed FB claim duplicate, r2 PASS.
| 2026-12-22 | cmxncrbdf000auw99tdfgpqm2 "Winter break, January exams: 4 ways to keep it fresh, ranked." (carousel, Ranked, snapdeck-dec21-1) | IG r0/l0/c0/s0/sh0 · FB impressions 0 reactions 0 clicks 0 · Umami 7d: 0 App Store taps (pv 45 vs 52) | FAIL (reach 0 <=1 and eng 0) | EXPLORE experiment: first ranked carousel on this account (cottage-table snow-dusk look); did not beat median reach (0 vs 0) — reach still ~0 on carousels; EXPLORE MODE: no row rewrites/rotate-outs |
| 2026-12-22 | built snapdeck-dec28-2 (postiz:cmxys3ox6000suw8t1ju3rpr3), §6 Dec 28 #2 "Three syllabi, week one, zero decks." (carousel, One deck per subject) | IG/FB 2026-12-22T17:00Z Mon, first §4 slot ≥ next-allowed 15:00Z · funnel 7d: 0 profile / 0 landing / 1 App Store tap (pv 45 vs 52) — product-focused | — | EXPLORE: first handmade cut-paper shadowbox look (bright high-key craft, sage/plum/cobalt/lemon on cream, overhead daylight) — not dim gold-and-indigo desks; brisk dry week-one tone; 7 slides T P T T P T T, 2 fresh 4:5 photos vision-QA pass; three-module scenario; CTA "Download free on the App Store" + "Save this for exam season"; Claude r1 PASS (1 minor FB wording fix applied). |
| 2026-12-23 | cmxot0ug0000luw99b486wg4z "Christmas-market menu in German? That's a vocab deck." (reel, video, snapdeck-dec21-2) | IG r4/l0/c0/s0/sh0 (views 4, skip 100%) · FB plays 0/reactions 0 · Umami 7d: 0 IG/FB referrer landings, 1 appstore-click (not post-attributable) | HOLD (reach 4 < 5, eng 0) | EXPLORE note: first night-market/lantern scene, Lamp skin, v4 d-major; beat the reviewed median (4 vs 2.5), not a breakout (best 102) — reach still ~0 account-wide |
| 2026-12-23 | built snapdeck-dec28-3 (postiz:cmy07n22j0006uwduc9zmg179), §6 Dec 28 #3 "New year, four modules: test yourself, don't re-read." (carousel, Science no numbers, Testing effect) | IG/FB 2026-12-23T17:00Z Wed, first §4 slot >= next-allowed 15:00Z · funnel 7d: 0 profile / 0 landing / 1 App Store tap (pv 45 vs 46) — product-focused | — | EXPLORE: first 35mm film-grain sunrise-skyline carousel in a quiet diary tone — not the usual dim desk-level gold-and-indigo look; 7 slides T P T T P T T, 2 fresh 4:5 photos vision-QA pass; study-mode message only; CTA "Download free on the App Store" + "Save this for exam season"; Claude r1 PASS |
| 2026-12-24 | cmxq7tuno000uuw99eqebnva0 "January exam in 3 weeks, and it's Christmas: a 20-minute-a-day plan." (carousel, Countdown, snapdeck-dec21-3) | IG r0/l0/c0/s0/sh0 (views 0) · FB imp 0 reactions 0 clicks 0 · Umami 7d: 0 IG/FB referrer landings, 1 appstore-click (not post-attributable) | FAIL (reach 0 ≤1, eng 0) | EXPLORE: first living-room scene (sofa-arm height, frosty dusk window, one gold lamp glow); reach 0, did not beat median (0 vs 2.5); carousels still ~0; no rewrites/rotate-outs (EXPLORE) |
| 2026-12-25 | cmxg7luyi001huw7r9iznoces "No account, no email, no upload: what that means for your notes." (carousel, Yours only, snapdeck-dec14-4) | IG r0/l0/c0/s0/sh0 · FB imp 0 reactions 0 clicks 0 · Umami 7d: 0 IG/FB referrer landings, 1 appstore-click (not post-attributable) | FAIL (reach 0 ≤1, eng 0) | EXPLORE: privacy-carousel experiment (frosty sash-window still life, high-key overcast look); reach 0 vs median 1 — did not beat it; carousels still ~0 reach; no rewrites/rotate-outs (EXPLORE) |
| 2026-12-28 | built snapdeck-jan4-1 (postiz:cmy7ee355000tuwafnkkaljw5), §6 Jan 4 #1 "January exams next week. Three modules, notes from September." (reel, Countdown) | IG/FB 2026-12-28T17:00Z Mon, first §4 slot ≥ 15:00Z · funnel 7d: 0/0/0 (pv 40 vs 45) — product-focused | — | EXPLORE: 8 s deadpan first-person micro reel (photo→deck) — testing shorter length + deadpan tone vs usual 15-20 s third-person; prescribed warm-lit-window dawn look made colder (hoarfrost macro, no lit windows); Lamp v5 c-min; fresh frost visuals vision-QA pass; CTA "Turn your notes into flashcards"; Claude PASS. |
| 2026-12-29 | cmxxd864r000fuw8twfmm9199 "No wifi. Mocks in January." (reel, video, snapdeck-dec28-1) | IG r10/l0/c0/s0/sh0 (views 14, skip 92%) · FB plays 0 reactions 0 · reach x20 of median (0.5, last 6) | PASS (reach 10 ≥ 5) | EXPLORE: first flat-vector illustrated reel (coral/teal/sun-yellow, no photography) — beat the median, 3x median = breakout sign; one variation of the illustrated look allowed next |
| 2026-12-29 | built snapdeck-jan4-2 (postiz:cmy8s98pi0014uwaf0bp3og2f), §6 Jan 4 #2 "Building a deck from one chapter: by hand vs with SnapDeck." (carousel, By hand vs SnapDeck) | IG/FB 2026-12-29T17:00Z Tue, first §4 slot ≥ next-allowed 15:00Z · funnel 7d: 0 profile / 0 landing / 0 App Store taps (pv 43 vs 45) — product-focused | — | EXPLORE: first flat-vector illustrated CAROUSEL (lilac/forest/cobalt, one gold, riso grain, overhead split-panel) — variation of the Dec 21 illustrated-reel breakout (reach 10, x20 median), deadpan whole-table side-by-side T P T T P T T; 2 fresh illustrations vision-QA pass; CTA "Download free on the App Store · Save this for exam season"; Claude PASS r1 (minor: slide-7 body 3 sentences, CTA slide, kept). |
| 2026-12-30 | cmxys3ox6000suw8t1ju3rpr3 \"Three syllabi, week one, zero decks.\" (carousel, cut-paper, dec28-2) | IG r1/l0/c0/s0/sh0 (views 1) · FB imp 0 reactions 0 clicks 0 · Umami 7d: 0 IG/FB referrer landings, 0 appstore-click (pv 57 vs 45) | FAIL (reach 1 ≤1, eng 0) | EXPLORE: bright handmade cut-paper carousel, brisk dry week-one copy — reach 1 vs median 1 (x1.0), did not beat it; no rewrites/rotate-outs (EXPLORE) |
| 2026-12-30 | built snapdeck-dec30-neon (postiz:cmya8cyz4001euwaf7s3t2yss), §6 Jan 4 #3 \"30-page chapter, first lecture tomorrow.\" (reel, Snap it) | IG/FB 2026-12-30T17:00Z Wed, first §4 slot ≥ next-allowed 15:00Z · funnel 7d: 0/0/0 (pv 57 vs 45) — product-focused | — | EXPLORE: first photoreal neon ramen-counter reel (magenta/cyan night, one gold highlighter, deadpan tone) vs the cozy/winter/illustrated looks; Highlighter skin, v0 c-major; phone-behind clip rejected (hands + Apple logo), fell back to chopsticks still; 4 fresh stills + 1 LTX clip, frames vision-QA pass; CTA \"Download free on the App Store\"; Claude PASS. |
| 2026-12-31 | cmy07n22j0006uwduc9zmg179 "New year, four modules: test yourself, don't re-read." (carousel, Science no numbers, dec28-3) | IG r0/l0/c0/s0/sh0 (views 0) · FB imp 0 reactions 0 clicks 0 · Umami 7d: 0 IG/FB referrer landings, 0 appstore-click | FAIL (reach 0 <=1, eng 0) | EXPLORE: quiet 35mm-film sunrise carousel, reflective diary tone — reach 0 vs median 1, did not beat it; NOT TESTED (0 views, 50 needed); no rewrites/rotate-outs (EXPLORE) |
| 2026-12-31 | built snapdeck-dec31-law (postiz:cmybomz7z0008uwesmc15931t), §6 Jan 4 #4 "Contract law: 40 cases, one deck per topic." (reel, One deck per subject) | IG/FB 2026-12-31T17:00Z Thu · funnel 7d: 0/0/0 (pv 63 vs 46) — product-focused | — | EXPLORE: first monochrome reel (B&W law-library desk, one gold element), mock-solemn courtroom stance tone ("admin, not revision"); carousel row built as reel per feed-brief numbers (Reels 1143 vs image posts 7 views); Lamp, v2 g-min; 5 stills + 2 LTX clips QA pass; CTA "Try SnapDeck AI free"; review r1 FAIL (FB extra messages + efficacy claim) -> r2 PASS |
| 2027-01-01 | built snapdeck-jan4-5 (postiz:cmyd3kulw0000uw85gr4ej5pf), §6 Jan 4 #5 "Back to uni tomorrow, stats exam on Tuesday, and the whole house is asleep." (reel, 1 a.m. topic) | IG/FB 2027-01-01T17:00Z Fri, first §4 slot ≥ next-allowed 15:00Z · funnel 7d: 0/0/0 (pv 73 vs 46) — product-focused | — | EXPLORE: first typography-forward reel — no scenery/objects/faces/phones, four fresh near-abstract dark-indigo textures under Anton caps in gold bars; a real stats sentence flips into a question and its answer on screen (median of 9,1,7,4,2 = 4, arithmetic verified); mechanic proof (last two were not-recorded/stance); Highlighter skin (last was Lamp), v3 e-min (next in cycle); review r1 PASS, one minor (FB break-colour phrase, left); FB link omitted per skill (no bare store URL); what-works block rewritten (9 posts with 7-day results) |

- 2026-12-09 — early-publish watch on `snapdeck-dec14-4` (postiz:cmxg7luyi001huw7r9iznoces, scheduled 2026-12-17T17:00Z): Postiz is set to publish at scheduledAt and never moves a post, but the previous Postiz post (cmxf7egle0015uw7rcxy7a165, slot 2026-12-14T17:00Z) actually published 2026-12-08T22:38Z, ~5 days early. If cmxg7luyi001huw7r9iznoces shows as published before Dec 17, log the actual publish time here; the plan_prune row removal then proceeds as normal. Do not re-create or reschedule it.
- 2026-12-11 — no row due tonight: first `queued` §6 row is Dec 21 #1, week starts Mon Dec 21 (10 days out; due only when ≤7 — first due night Mon Dec 14). §7 review not due (Friday — runs Mondays); social_metrics: 0 posts with 7-day results. `plan_prune` removed nothing. Funnel 7d (12-04→12-11): profile taps 0, landings 0, App Store taps 1 (pageviews 50, visitors 48, visits 49 vs 33/32/32) — next row product-focused. No failed posts; schedule next-allowed 2026-12-11T15:00Z but plan gate (≤7 days) not met. Next build: Mon Dec 14, Dec 21 #1 (carousel, Ranked, "Winter break, January exams: 4 ways to keep it fresh, ranked.")

## 9. Open questions & watch items

- **iOS requirement mismatch** (owner: Robert) — the site, `llms-full.txt`
  and `prompt.md` say iPhone 15 Pro or later with iOS 26; the App Store
  listing reports `minimumOsVersion` 18.1 (lookup 2026-10-15), and the app
  record says "iOS 18.1+ required". Posts follow the site. Confirm which is
  right and update the other.
- **Streaks & XP vs the brand rule** (owner: Robert) — the site sells "Streaks
  & XP"; the app record says "Never use gamification language"; an earlier
  post (2026-05-17) said "SnapDeck doesn't have streaks.", which the site
  contradicts. §3 follows the app record (no streak/XP talk, never claim there
  are none). Decide whether that stays.
- **Real app footage** (owner: Robert) — the en-US App Preview walkthrough
  (27.8 s, 1320×2868, real UI recorded with idb) is at
  `/Users/robert/Git/SnapDeck/fastlane/previews/en-US/IPHONE_67/walkthrough.mp4`
  on the Mac, not in `12fdk/motion`. The app record wants "screen recordings
  of photo-to-flashcard flow" in reels. Decide whether to copy it to
  `assets/snapdeck/footage-walkthrough.mp4` in the motion repo; §3 then lets
  reels use it.
- **No `/go` hop, bio link unknown** (owner: Robert) — the site has no
  `/go/?src=` hop (social shows only as referrers), and the bio link of
  `@snapdeckai_app` is not confirmed. Set the bio link (landing page or App
  Store); then "Link in bio" can join the §3 CTAs. A `/go` hop like the
  Event/Travel Stories sites would give per-source numbers.
- **Stuck post** (owner: Robert) — `6a0ab5e70017d53c950c` ("Group study
  energy check", image) has been `publishing` since 2026-05-30. Fail or delete
  it so the schedule is clean.
- **Carousels have no metrics** (owner: Hermes) — none of the 32 published
  carousels (Apr–Sep 2026) has metrics; all 57 measured posts are single
  images. Check after the first new carousel that `collect-metrics` fills it;
  if not, open an issue — §7 cannot judge carousels without it.
- **Look ledger empty** (owner: Hermes) — `marketing-post looks --app
  snapdeck` was empty on 2026-10-15. Run `marketing-post ledger-backfill --app
  snapdeck` once (spark#140 checklist).
- **Schedule owner** (owner: Robert) — set `apps.scheduleOwner = hermes` for
  snapdeck on the platform (spark#140 checklist), or `schedule-posts` re-times
  the posts. `marketing-post schedule` said "schedule owner: platform" on
  2026-10-15.
- **Languages** — the site says 39 languages; the App Store lookup lists 47
  language codes. Posts say 39 (the site), or no number.
- **Stories decision** (owner: Robert) — the app record wants daily stories
  (polls, quizzes, countdowns); 57 were posted Apr–Sep 2026 and 7 expired
  unpublished. The pipeline is feed-only today.
- **Audience markets unknown** (owner: Robert) — the plan mixes US (midterms,
  Thanksgiving, finals, MCAT) and UK (reading week, January exams, mocks)
  moments, per the app record's "US and UK" audience. Check the IG/FB audience
  by country and swap rows if it sits elsewhere.
- **Pattern moments have no date** — midterms, finals, reading week, January
  exams, semester start and board-exam dates vary by school. Posts never state
  a date or a statistic for them.
- **More CTAs** (owner: Robert) — "Start studying smarter today" and "Link in
  bio" are in ctaOptions but not used (§3). Decide whether to add them.
- **`optimize-guidelines` is dormant** (owner: Robert): decide whether to
  enable it once §8 has ≥ 4 weeks of logs.
| 2026-11-19 | built `snapdeck-nov23-4` (post 6aff062e44a08357c0a2), §6 Nov 23 #4 "History final: 60 names and dates across 4 lectures." (carousel, One deck per subject) | IG/FB not yet published (scheduled 2026-11-23T18:00Z) · funnel 7d (11-12→11-19): profile taps 0, site landings 0, App Store taps 0 (3 pageviews, 2 visitors, only referrer robert-jensen.dk=1) — product-focused per the flat funnel | — (built, not yet published) | 7-slide carousel T P T P T T T (slides serialized 1796 chars under the 2048 budget after shortening the two prompt records; no content changed); slide 1 hook from the row (headline "History final: 60 names and dates." + "It's spread across 4 lectures, and hand-writing 60 cards isn't happening."). A-deck-per-subject + photo→deck + study-mode claims verbatim-checked against the §5 claim sheet ("A deck per subject — Biology, Spanish, whatever Thursday's exam is.", "Take a photo of your textbook, lecture notes, or handout. SnapDeck AI reads the content and generates a complete flashcard deck in seconds.", "Flip, answer, mark it Know it or Review. SnapDeck keeps score so you stop re-reading the stuff you already know.", "Cards you miss come back.", "Free to start", "3 new decks every month", "No sign-up, no email, no upload. Your notes stay yours."); "60 names/dates/4 lectures" is the row's scenario, not a statistic; deliberately no "Save this for exam season" this post (Nov 23 #2 already carried it). CTA "Download free on the App Store" + the finals-row addition "Tag a friend who needs this for finals" (the row is a Nov 23 finals row; the CTA was on the Nov 23 #1 reel too). IG 735 chars, 0 emoji, 1 question (dropped the design's "Not quite right? Edit any card in a tap." from IG for exactly-1-question, per review round 1; the claim stays verbatim in the FB caption), 5 hashtags (#SnapDeckAI #ExamPrep #StudyTips #Flashcards #FinalsWeek); FB 881 chars rewritten story-driven with the inline App Store link, plain share ask ("send them this one"), 4 hashtags; requirement line before the hashtags on both. Look: used-bookshop history aisle at dusk, camera low at shelf height, muted oxblood/navy/bone cloth hardbacks with blank spines, one gold hardback pulled half out of the shelf the only gold, cold indigo-violet light down the aisle, no lamp; photo B straight overhead on an oak stool with blank oxblood/navy hardbacks and a fan of blank index cards, one gold paper clip — first bookshop scene and first gold-as-book/photo-clip; shifted from the row's brass-lamp/dark-green start because the 11-10 law-library banker's lamp and the 11-11 brass-lamp macro both read as "lamp pool on books" (design 20261119-1505). Fresh shoot (prefixes sd-social-20261119-a/-b): both first takes failed vision QA — A t1 (legible spine text "THE HISTORY OF…" + gold spine tooling + green spines) → t2 clean; B t1 (three gilded page edges instead of one gold, neutral shadows, 3/4 angle not overhead) → t2 clean (gold = the paper clip only; page edges plain un-gilded). Both finals vision-QA'd: no legible words, no faces, no screens/UI, exactly one gold element each, indigo shadows, no green, no lamp. Dry-run previews vision-checked (slides 1/5/7: text complete, no overflow, §3 colours from --colors-from). Gate 1 PASS (claims verbatim, no numbers beyond the scenario + free-tier "3 decks", hook = material + problem, CTA/hashtags/requirement line per §3, no streak/XP language, distinct from all 12 recent looks). Claude design 20261119-1505; review round 1 PASS with 3 minors (FB paraphrase → verbatim "No sign-up, no email, no upload. Your notes stay yours."; IG question count → dropped "Not quite right?" from IG; marketing.md edits pending create) → round 2 PASS. Scheduled 2026-11-23T18:00:00Z (Mon) — the row's "post by Nov 23" per the calendar hooks, 17:00–20:00Z window, ≥20 h from 11-19T17:00Z (Nov 16 #3), 11-22T17:00Z (Nov 23 #1), 11-26T17:00Z (Nov 23 #3) and 11-29T17:00Z (Nov 23 #2). Watch: the platform has published ready posts early once the 20 h gap is met (§8 2026-10-22); record the actual publish path when it goes out. |
- 2026-11-22 — no row due tonight: the first `queued` §6 row is Nov 30 #1 and its
  week starts Mon Nov 30 (8 days out; first due night is tomorrow, Nov 23). §7 review not
  due (Sunday — the §7 procedure runs Mondays). `plan_prune` removed nothing (no
  `posted`/published `built` rows). Funnel 7d (11-15→11-22): profile taps 0, site
  landings 0, App Store taps 1 (pageviews 8, visitors 6, visits 7 vs 1/1/1 prev 7d)
  — still no attributed social traffic. Schedule checked: no `failed` posts to
  reschedule; only the stuck 2026-05-30 `publishing` post (6a0ab5e70017d53c950c, §9
  owner Robert) and the Nov 16 #3 carousel (6af328a22584cc1de91f), now 3 days past its
  2026-11-19T17:00Z slot still in `publishing` — reschedule refused (`publishing` posts
  can only become ready/failed/draft first); watching, earlier posts publish early, not
  late. Next build: tomorrow, Nov 30 #1 (reel, Countdown, Lamp · v2 g-min, "Finals
  week: 4 exams in 5 days. Study what you don't know yet.").
| 2026-11-23 | built `snapdeck-nov30-1` (post 6b0455572bd0879a628c), §6 Nov 30 #1 "Finals week: 4 exams in 5 days. Study what you don't know yet." | IG/FB not yet published (scheduled 2026-12-03T17:00Z) · funnel 7d (11-16→11-23): profile taps 0, site landings 0, App Store taps 1 (pageviews 11, visitors 9, visits 10 vs 1/1/1 prev 7d) — product-focused per the flat funnel | — (built, not yet published) | 4-shot reel (13.0 s body + 3 s end card = 16.0 s): LTX c1 slow dolly forward down rows of empty pale-laminate carrels, one gold desk lamp far down the row, first snow at a tall right-side window (3.5 s, hook "Finals week: 4 exams in 5 days." at 0 s, sub "Study what you don't know yet.", volume 0.15); still B blank index-card stack under the gold lamp glow (3.0 s, "Flip, answer." / "Mark it Know it or Review."); LTX c2 slow push-in on a single lit carrel, snow drifting past the dark window (3.5 s, "Cards you miss come back." / "Due cards surface first.", volume 0.15); still D two blank card piles, lamp gold on the small pile's edge (3.0 s, "Stop re-reading what you already know." / "Free to start."). All study-mode/progress copy verbatim-checked against the §5 claim sheet ("Flip, answer, mark it Know it or Review", "Cards you miss come back.", "Due cards surface first.", "keeps score so you stop re-reading the stuff you already know" — full sentence carried in the FB caption; the on-screen trim "Stop re-reading what you already know." is a deliberate trim of it, per the design's risk note), ("Free to start", "3 new decks every month"); "4 exams in 5 days" is the row's scenario, not a statistic. CTA "Download free on the App Store" (default; end card + sub "Free on the App Store" + real icon, assets/snapdeck/app-icon.png, hash-verified 2026-11-18). IG 462 chars, 0 emoji, 1 question, 5 hashtags (#SnapDeckAI #FinalsWeek #ExamPrep #StudyTips #Flashcards); FB 815 chars rewritten story-driven with the inline App Store link, plain share ask ("send them this one"), 4 hashtags; requirement line before the hashtags on both. Slot: Thu 2026-12-03T17:00:00Z — inside the row's week (Nov 30 – Dec 6; per the Claude design note the preferred Thu Nov 26 / Sun Nov 29 fall before the week, and Nov 26 is Thanksgiving — first preferred slot inside the week), 17:00–20:00Z window, 20 h gap cleared (no upcoming slots; latest published 2026-11-19T14:32Z). Lamp skin (alternating the 11-18 Highlighter reel); music v2 g-min (the §6 row assigns v2; next in the SnapDeck order v3, v4, v1, v5, v0, v2 — last used 11-02, six reels back). Fresh shoot (prefix sd-social-20261123): 4 stills (A rows of carrels, B card stack, C single carrel, D two card piles) + 2 LTX clips (c1 from A, c2 from C); all stills and first/mid/last clip frames vision-QA'd — no legible text, no faces, no screens, exactly one gold element (the desk lamp), indigo shadows, no drift; first takes all passed. Render: size / length / hook / first sound / loudness (−13.9 LUFS) / limiter / no-empty-frame / accent / captions / new-visual / CTA / post-text all PASS; true peak +3.0 dBTP at the 13.0 s end-card hit (the known hard-clip, §8 10-19 / 10-21) → delivered MP4 (video untouched, audio AAC 192k) carries a 5 dB dip on 12.95–13.55 s → −14.3 LUFS / −1.0 dBTP (evidence: out/snapdeck-nov30-1/snapdeck-nov30-1-delivered.mp4 ebur128). Look: 24-hour open-plan study hall at deep night, long rows of empty pale-laminate carrels, one small gold desk lamp lit, first snow at a floor-to-ceiling window, cold indigo-blue fill — distinct from all 12 recent looks (not the 11-10 law library: that is dusk with a green banker's lamp and leather casebooks; not the 11-11 brass-lamp macro desk: this is wide and low, the lamp a small gold spot in a large dark room; the first snow + cold indigo fill is new). Gate 1 PASS; Claude design 20261123-1521, review round 1 PASS with 2 minor (the §8 rows' placement, fixed; the shot-4 on-screen trim, accepted with the full verbatim sentence in the FB caption). Motion repo commit 2b639ad; NAS /nas/spark/videos/snapdeck-nov30-1/ (delivered MP4 + silent + contact/phone/impacts/poster + post text).
| 2026-11-24 | built `snapdeck-nov30-2` (post 6b05a10a17df4c0e933a), §6 Nov 30 #2 "Finals week, ranked: all-nighter last, self-testing first." (carousel, Ranked) | IG/FB not yet published (scheduled 2026-12-03T17:00Z) · funnel 7d (11-17→11-24): profile taps 0, site landings 0, App Store taps 1 (appstore-click=1; site 14 pageviews / 13 visitors / 13 visits vs 3/2/3 prev 7d) — product-focused per the flat funnel | — (built, not yet published) | 8-slide carousel T P T T P T T T (serialized ~900 chars, under the 2048 budget). Ranking 4→1: #4 the all-nighter, #3 one four-hour block on one subject, #2 a plan (one exam per evening, hardest first), #1 self-testing; the reasons are reworded for the finals-week deadline angle per the 2026-10-16 note, so they stay distinct from Oct 19 #2 (re-reading worst) and Nov 9 #2 (highlighting #3, re-writing #2, flashcards #1) — no re-reading/highlighting/re-writing appear as ranked methods this time (re-reading only inside the verbatim claim line). Self-testing named qualitatively with the single allowed citation (Roediger & Karpicke, 2006), no percentages or other studies. Product claims verbatim-checked against the §5 claim sheet ("Flip, answer, mark it Know it or Review. SnapDeck keeps score so you stop re-reading the stuff you already know.", "Cards you miss come back.", "Due cards surface first.", "Point your camera at your textbook, lecture slides or messy handwriting — SnapDeck AI turns them into flashcards in seconds.", "Free to start", "3 new decks every month", "No sign-up, no email, no upload. Your notes stay yours."); the "four-hour block" / "one exam per evening" lines are scenario advice, not product claims. CTA "Download free on the App Store" (default) + the finals-row addition "Tag a friend who needs this for finals" (row is a Nov 23–Dec 14 finals row); no "Save this for exam season" this post (the Nov 23 #2 carousel already carried it). IG 1119 chars, 0 emoji, 1 question, 5 hashtags (#SnapDeckAI #FinalsWeek #StudyGram #StudySmarter #StudyMotivation); FB 1346 chars rewritten story-driven, inline App Store link, plain share ask ("Send this to someone who has finals this week." — not the reserved group-study CTA), 4 hashtags; requirement line before the hashtags on both. Look: pre-dawn university reading room, desk level and side-on with a long lens — a receding row of seven matte gold-glazed espresso cups on a pale ash-wood table, tall arched windows fading ink-indigo to cold blue, soft out-of-focus book spines, no lamps, cool light only — distinct from all 12 recent looks (no lamp, no snow, no outdoors, no dusk, no leather/casebooks; the gold is a row of gold cups on a pale ash table in cold dawn light, not a cup lid on a bench). Fresh shoot (prefix sd-social-20261130): photo A the row of seven gold cups, photo B two stacks of blank index cards with one blurred gold cup behind; both first takes passed vision QA (no legible text, no faces, no screens, indigo shadows, cold pre-dawn light, gold = the cups only). All 8 slide previews vision-checked (text complete, no overflow, white-on-indigo contrast). Gate 1 PASS; Claude design 20261124-1524, review round 1 FAIL (repo side pending — expected) → round 2 after creation and the §6/§8 edits. Scheduled 2026-12-03T17:00Z (Thu) — inside the row's week (Nov 30–Dec 7), 17:00–20:00Z window, preferred Thursday; 20 h gap checked (latest published 6b0455572bd0879a628c 2026-11-23T15:16Z; only the stuck 2026-05-30 `publishing` post and the stuck Nov 16 #3 carousel at a past slot in the schedule, §9 owner Robert). Watch: the platform has published earlier posts before their recorded slots (§8 2026-10-22); record this post's actual publish path when it goes out.
| 2026-11-25 | built `snapdeck-nov30-3` (post 6b06f602c9afaa43f4de), §6 Nov 30 #3 "It's Tuesday, the exam is Thursday, and the notes are a mess." (reel, Snap it, Photo → deck) | IG/FB not yet published (scheduled 2026-12-03T17:00Z) · funnel 7d (11-18→11-25): profile taps 0, site landings 0, App Store taps 1 (pageviews 14, visitors 13, visits 13 vs 3/2/3 prev 7d) — product-focused per the flat funnel | — (built, not yet published) | 5-shot reel (16.0 s body + 3.0 s end card = 19.0 s): still A bed-level wide along the duvet toward the headboard, gold string-light strand, loose notes (3.0 s, hook "Exam Thursday. Notes: a mess." at 0 s); LTX c2 slow lateral drift over the sheets at duvet level (3.5 s, trim 0.5, "Point your camera at it.", volume 0.15); still C overhead macro, smudged page + blank cards + pencil, strand curl in the corner (3.0 s, "A deck before you've found a pen."); LTX c4 near-static shimmer of the strand coiled on the pillow (3.5 s, trim 0.5, "Cards you miss come back.", volume 0.15); still E wide from the foot of the bed (3.0 s, "Free to start."). Overlays 2/3/4 are trims of claim-sheet lines that appear in full in the captions. Photo→deck + study-mode claims verbatim-checked against the §5 claim sheet ("Point your camera at your textbook, lecture slides or messy handwriting — SnapDeck AI turns them into flashcards in seconds.", "A textbook page, a lecture slide, your own scribbles. Take the photo and you have a deck before you've found a pen.", "Not quite right? Edit any card in a tap.", "Flip, answer, mark it Know it or Review", "Cards you miss come back.", "Free to start", "3 new decks every month", and the finals-rescue line "It's Tuesday, the exam is Thursday, and the notes are a mess. Turn what you have into questions tonight and spend Wednesday finding out what you don't know yet." — the row hook is its first sentence, verbatim); no numbers beyond the claim-sheet "3 new decks every month"; scenario framing only ("half of them are on the bed"). CTA "Download free on the App Store" (default; end card + sub "Free on the App Store" + real icon, hash-verified 2026-11-25) + the finals-row addition "Tag a friend who needs this for finals" (row is a Nov 23–Dec 14 finals row; the Nov 30 #1 reel and the Nov 30 #2 carousel already carried it in their windows, so it stays consistent here too). IG 726 chars, 0 emoji, 1 question, 5 hashtags (#SnapDeckAI #AIFlashcards #ExamPrep #StudentLife #FinalsWeek); FB 876 chars rewritten story-driven with the inline App Store link, plain share ask ("send them this one"), 3 hashtags; requirement line before the hashtags on both. Look: dorm single bed at night at mattress height, loose notes strewn across a charcoal duvet, one gold string-light strand along the headboard as the only gold, ink-navy room with deep indigo shadows, no window — first dorm-BED scene; distinct from all 12 recent looks (not the 11-18 dorm floor: no suitcase, no rug, no window glow, and a bed at mattress height, not the floor; the gold is a string-light strand, not a lamp, mug, lid, tab, marker, rail, grab pole, binder, pie dish, espresso cup or sunset). Highlighter skin (bold, #FBBF24 / #16151F) alternating the 11-23 Lamp reel; music v3 e-min — next in the SnapDeck order v3, v4, v1, v5, v0, v2 (last six reels: v3, v4, v1, v5, v0, v2, so the rotation restarts at v3; the §6 row also assigns v3). Fresh shoot (prefix sd-social-20261125-*): 5 stills (A–E) + 2 LTX clips (c2 from B, c4 from D); all first takes passed vision QA (every still + first/mid/last clip frame: exactly one gold element — the string lights; no legible words — READABLE-NO; no phone screen / app UI; no faces; deep indigo shadows; stable, no warp/melt). Render: all machine checks PASS (19.0 s, hook at 0 s, −13.9 LUFS, −1.4 dBTP — no targeted dip needed; evidence out/snapdeck-nov30-3/checks.json). scheduledAt 2026-12-03T17:00Z (Thu) — inside the row's week (Nov 30–Dec 6), 17:00–20:00Z window, preferred day, 20 h gap checked (latest published 6b05a10a17df4c0e933a 2026-11-24T14:48Z and 6b0455572bd0879a628c 2026-11-23T15:16Z; only the stuck 2026-05-30 `publishing` post and the stuck Nov 16 #3 carousel at its past slot in the schedule, §9 owner Robert). Sun Dec 6 left free for sibling rows #4/#5. Gate 1 PASS; Claude design 20261125-1513, review round 1 FAIL (expected — post/bookkeeping pending) → round 2 after creation and the §6/§8 edits. Motion repo commit c43da38 (docs/snapdeck-nov30-3.md, reels/snapdeck-nov30-3.json, assets/snapdeck-nov30-3/); NAS /nas/spark/videos/snapdeck-nov30-3/. Watch: the platform has published earlier posts before their recorded slots (§8 2026-10-22); record this post's actual publish path when it goes out. |
| 2026-11-26 | built `snapdeck-nov30-4` (post 6b0840cf8682d4593dc2), §6 Nov 30 #4 "Learned it Monday, gone by Wednesday? The forgetting curve." (carousel, Science, no numbers) | IG/FB not yet published (scheduled 2026-12-03T17:00Z — Thursday per §4; the design's Dec 6 fallback rejected: the three posts recorded at Dec 3 17:00Z all published Nov 23–25, so the live schedule shows the slot free) · funnel 7d (11-19→11-26): profile taps 0, site landings 0, App Store taps 1 (pageviews 18 / prev 3) — product-focused per the flat funnel | — (built, not yet published) | 9-slide carousel T P T T P T T T T (serialized 1220 chars, under the 2048 budget; the first dry run failed at 2241 before the two photo prompt records were shortened — records only, media unchanged). Forgetting curve named qualitatively on slides 1 and 3 (the single allowed reference, Ebbinghaus 1885, in the IG caption only), no percentages or other studies; ends on the A/B question (slide 8, reworded "B) Answer cards on it." to avoid duplicating the "Cards you miss come back." claim from slide 7). Product claims verbatim-checked against the §5 claim sheet ("Take a photo of your textbook, lecture notes, or handout. SnapDeck AI reads the content and generates a complete flashcard deck in seconds.", "Flip, answer, mark it Know it or Review. SnapDeck keeps score so you stop re-reading the stuff you already know.", "Cards you miss come back.", "Free to start", "3 new decks every month"); no other numbers. CTA "Download free on the App Store" + the allowed carousel addition "Save this for exam season"; "Tag a friend who needs this for finals" deliberately not used (already on Nov 23 #1, Nov 23 #4, Nov 30 #2). IG 777 chars, 0 emoji, 1 question, 5 hashtags (#SnapDeckAI #AIFlashcards #StudyTips #ExamPrep #FinalsWeek); FB 861 chars rewritten story-driven with the inline App Store link, plain share ask, 3 hashtags; requirement line before the hashtags on both. Look: shared student-house bay-window seat on a rainy blue-hour evening — grey-violet light, indigo shadows, steaming slate mug + closed linen notebook, one gold satin ribbon bookmark (photo A, desk-level) and one gold pencil (photo B, overhead); first rain-on-window scene; distinct from all 12 recent looks (no dorm bed, reading room, study hall, bookshop, kitchen, airplane, brass-lamp desk, law library, quad or break room; the gold is a ribbon + pencil, not string lights, cups, lamps, hardbacks, pie dish, sunset rim or tea tin). Fresh shoot (prefix sd-social-20261126): both photos first takes, vision-QA'd (no legible words, no faces, no screens, exactly one gold element each, grey-violet light); all 9 preview slides vision-QA'd (text complete, no overflow; layout auto-rotated to bar). Gate 1 PASS; Claude design 20261126-1507, review round 1 PASS with 1 minor (this marketing.md edit, done here). Watch: the platform publishes ready posts early (first 15-min cycle once the 20 h gap is met, §8 2026-10-22) — this post may go out before the recorded slot; record the actual publish path. |
| 2026-11-27 | built `snapdeck-nov30-5` (post 6b0998802a4e055b9549), §6 Nov 30 #5 "1 a.m., roommate asleep, anatomy final at 9." (reel, 1 a.m., Dark mode) | IG/FB not yet published (scheduled 2026-12-03T17:00Z) · funnel 7d (11-20→11-27): profile taps 0, site landings 0, App Store taps 1 (24 pageviews / 23 visitors / 23 visits vs 3/2/3 prev 7d) — product-focused per the flat funnel | — (built, not yet published) | 5-shot reel (16.0 s body + 3.0 s end card = 19.0 s): still A desk-level side-on through the curtain gap, open anatomy textbook + matte-black clip-on book light (3.0 s, hook "1 a.m. Anatomy final at 9." at 0 s, sub "Roommate asleep."); LTX c2 slow push-in on the clamp and curled pages (3.5 s, trim 0.5, "Dark mode — built for the 1 a.m. session", volume 0.15); still C overhead macro, open book + blank index-card stack + black pencil in the light pool (3.0 s, "Flip, answer." / "Mark it Know it or Review."); LTX c4 near-static curtain divider, gold sliver on the near edge, dust in the beam (3.5 s, trim 0.5, "Cards you miss come back." / "Due cards surface first.", volume 0.15); still E wide low across the desk, small gold pool, cold night at a distant window edge (3.0 s, "Free to start."). Dark-mode/study-mode/pricing claims verbatim-checked against the §5 claim sheet ("Dark mode — built for the 1 a.m. session", "Flip, answer, mark it Know it or Review", "SnapDeck keeps score so you stop re-reading the stuff you already know", "Cards you miss come back.", "Due cards surface first.", "Free to start", "3 new decks every month", "No sign-up, no email, no upload. Your notes stay yours"); "1 a.m." and "anatomy final at 9" are the row's scenario, not a statistic. CTA "Try SnapDeck AI free" (allowed §3 reel alternative; every recent post ran "Download free on the App Store" and it was last used 2026-10-19, so it varies the feed best); the finals addition "Tag a friend who needs this for finals" deliberately not used (already on Nov 23 #1, #4, Nov 30 #2 and #3); end card + sub "Free on the App Store" + real icon (assets/snapdeck/app-icon.png, hash-verified 2026-11-27). IG 626 chars, 0 emoji, 1 question, 5 hashtags (#SnapDeckAI #FinalsWeek #StudentLife #ExamPrep #Flashcards); FB 809 chars rewritten story-driven, inline App Store link, plain share ask ("Send this to someone with a final at 9." — Gate 1 fix: the design's FB share ask was a second question, rewritten to an imperative so the caption has exactly one), 4 hashtags; requirement line before the hashtags on both. Look: shared dorm room at 1 a.m., split by a hung curtain divider — matte-black clip-on book light on an open anatomy textbook on a pale-laminate fold-down desk against painted cinderblock, warm LED pool the only gold in a big ink-indigo room, the roommate's side dark and unlit behind the curtain, desk level and side-on; Lamp skin (clean, #FBBF24 / #FFFFFF / #3730A3) · music v4 d-major; first curtain-divided shared-room scene and first book-light pool; distinct from all 12 recent looks (not the 11-25 string-light bed, the 11-18 floor/suitcase fairy lights, the 11-11 brass-lamp handwriting page or the 11-23 carrel desk lamp; the gold is a book-light pool, not a lamp, string, mug, lid, tab, marker, rail, grab pole, binder, pie dish or sunset). Lamp skin (alternating the 11-25 Highlighter reel); music v4 d-major (next in the SnapDeck order after the 11-25 v3; last used 11-08, six reels ago — clears the 6-reel window). Fresh shoot (prefix sd-social-20261127): 5 stills (s1–s5) + 2 LTX clips (c2, c4); all first takes passed vision QA (every still + first/middle/last clip frame: no legible text, no screens, no faces, exactly one gold element — the book-light pool with a matte-black lamp body, indigo shadows, no drift). Render: all machine checks PASS except true peak −0.9 dBTP (end-card hit at 16.0 s) and a ~3.8 dB AAC re-encode overshoot on the SFX hits (frame-0 hit, 1 s transient) → targeted pre-AAC dips on the PCM (frame-0 hit −6 dB 0–0.3 s, 1 s transient −4 dB 0.85–1.4 s, end-card hit −5 dB 15.8–16.45 s; an expression-based ffmpeg volume dip first corrupted the audio and was abandoned) → delivered MP4 −1.3 dBTP / −14.8 LUFS (evidence: out/snapdeck-nov30-5/delivered-ebur128-check.txt). Contact sheet and phone mockup vision-checked (hook at 0 s readable, overlays in the safe zone, end card correct). Scheduled 2026-12-03T17:00:00Z (Thu per §4, inside the row's week Nov 30 – Dec 6, 17:00–20:00Z window, ≥ 20 h from latest published 2026-11-26T14:33Z; live schedule showed only the two long-stuck `publishing` posts). Motion repo commit 4675899; NAS /nas/spark/videos/snapdeck-nov30-5/. Gate 1 PASS; Claude design 20261127-1507, review round 1 PASS (1 minor: this marketing.md edit, done here). Watch: the platform publishes ready posts early (first 15-min cycle once the 20 h gap is met, §8 2026-10-22) — this post may go out before the recorded slot; record the actual publish path when it goes out. |
- 2026-11-28 — no row due tonight: the first `queued` §6 row is Dec 7 #1 and its
  week starts Mon Dec 7 (9 days out; first due night is Dec 1). §7 review not
  due (Saturday — the §7 procedure runs Mondays). `plan_prune` removed the
  published Nov 30 #5 row (6b0998802a4e055b9549, published 2026-11-27T15:01Z —
  consistent with the platform publishing ready posts in the first 15-min cycle
  once the 20 h gap is met, §8 2026-10-22; actual publish path recorded).
  Funnel 7d (11-21→11-28): profile taps 0, site landings 0, App Store taps 1
  (27 pageviews, 26 visitors, 26 visits vs 6/5/6 prev 7d) — still no attributed
  social traffic. Schedule checked: no `failed` posts to reschedule; only the
  stuck 2026-05-30 `publishing` post (6a0ab5e70017d53c950c, §9 owner Robert)
  and the Nov 16 #3 carousel (6af328a22584cc1de91f), now 9 days past its
  2026-11-19T17:00Z slot still in `publishing` — reschedule retried tonight and
  refused (`publishing` posts can only become ready/failed/draft first);
  watching. Next build: Dec 7 #1 (reel, No signal, "Train home for the
  holidays, tunnels all the way, exam in January.", Highlighter · v1 a-major),
  due from the night of Dec 1.

- 2026-11-29 — no row due tonight: the first `queued` §6 row is Dec 7 #1 and its
  week starts Mon Dec 7 (8 days out; due only when ≤7 — first due night is
  Mon Dec 1). §7 review not due (Sunday — the §7 procedure runs Mondays).
  `plan_prune` removed nothing (no `posted`/published `built` rows — the Nov 30
  rows published Nov 16–27 and are already pruned; Nov 16 #3 still `built`/
  publishing at 2026-11-19T17:00Z). Funnel 7d (11-22→11-29): profile taps 0,
  site landings 0, App Store taps 0 (27 pageviews, 27 visitors, 27 visits vs
  8/6/7 prev 7d) — still no attributed social traffic. Schedule checked: no
  `failed` posts to reschedule; only the stuck 2026-05-30 `publishing` post
  (6a0ab5e70017d53c950c, §9 owner Robert) and the Nov 16 #3 carousel
  (6af328a22584cc1de91f), now 10 days past its 2026-11-19T17:00Z slot still in
  `publishing` — reschedule refused (`publishing` posts can only become
  ready/failed/draft first); watching. Next build: Dec 7 #1 (reel, No signal,
  "Train home for the holidays, tunnels all the way, exam in January.",
  Highlighter · v1 a-major), due from the night of Dec 1.

| 2026-11-30 | 6afc62df80d6e2d1d91d "Back from Thanksgiving break, finals in 10 days: the plan." (carousel, Countdown) | IG r/l/c/s/sh n/a · FB r/l/c/s/sh n/a (collect-metrics wrote nothing; metricsUpdatedAt null, issue #27) · Umami 7d after publish (11-17→11-24): 14 pageviews / 13 visits, IG/FB referrer pageviews 0, appstore-click 1 | NO-DATA | none — re-judge once collect-metrics fills metrics |
| 2026-11-30 | 6afdb7de085b1efefdea "Sunday night after break: six lectures to catch up on." (reel, 1 a.m.) | IG r/l/c/s/sh n/a · FB r/l/c/s/sh n/a (collect-metrics wrote nothing; metricsUpdatedAt null, issue #27) · Umami 7d after publish (11-18→11-25): 14 pageviews / 13 visits, IG/FB referrer pageviews 0, appstore-click 1 | NO-DATA | none — re-judge once collect-metrics fills metrics |
| 2026-11-30 | 6aff062e44a08357c0a2 "History final: 60 names and dates across 4 lectures." (carousel, One deck per subject) | IG r/l/c/s/sh n/a · FB r/l/c/s/sh n/a (collect-metrics wrote nothing; metricsUpdatedAt null, issue #27) · Umami 7d after publish (11-19→11-26): 18 pageviews / 17 visits, IG/FB referrer pageviews 0, appstore-click 1 | NO-DATA | none — re-judge once collect-metrics fills metrics |
| 2026-11-30 | 6b0455572bd0879a628c "Finals week: 4 exams in 5 days. Study what you don't know yet." (reel, Countdown) | IG r/l/c/s/sh n/a · FB r/l/c/s/sh n/a (collect-metrics wrote nothing; metricsUpdatedAt null, issue #27) · Umami 7d after publish (11-23→11-30): 30 pageviews / 29 visits, IG/FB referrer pageviews 0, appstore-click 0 | NO-DATA | none — re-judge once collect-metrics fills metrics |
| 2026-11-30 | built `snapdeck-dec7-1` (post 6b0d9da71fdacc05330f), §6 Dec 7 #1 "Train home for the holidays, tunnels all the way, exam in January." (reel, No signal) | IG/FB not yet published (scheduled 2026-12-10T17:00Z) · funnel 7d (11-23→11-30): profile taps 0, site landings 0, App Store taps 0 (30 pageviews, 29 visitors vs 11/9 prev) — product-focused per the flat funnel | — (built, not yet published) | 4-scene reel (13.5 s body + 3 s end card = 16.5 s): LTX c1 (3.5 s, hook "Tunnels all the way." / "Exam in January." at 0 s, volume 0.15), LTX c2 (3.5 s, "Airplane mode." / "The AI doesn't need a connection."), still C slow push-in (3.0 s, "Flip, answer." / "Mark it Know it or Review."), LTX c3 (3.5 s, "Cards you miss come back." / "Due cards surface first."); all overlays verbatim claim-sheet lines or trims ("Airplane mode — the AI doesn't need a connection", "making decks and studying both work in a basement seminar room, on a train, or in airplane mode.", "Flip, answer, mark it Know it or Review", "Cards you miss come back.", "Due cards surface first.", "Free to start", "3 new decks every month"); hook lines are the row's scenario, not a statistic. CTA "Download free on the App Store" (default; the reel variant "Try SnapDeck AI free" was used on the 11-27 reel); end card + sub "Free on the App Store" + real icon (assets/snapdeck/app-icon.png). IG 641 chars, 1 emoji (🚆), 1 question, 5 hashtags (#SnapDeckAI #AIFlashcards #StudentLife #ExamPrep #WinterBreak — one calendar tag); FB 957 chars rewritten story-driven with the inline App Store link, share ask, 4 hashtags; requirement line before the hashtags on both. Highlighter skin (bold, #FBBF24 / #16151F) alternating the 11-27 Lamp reel; music v1 a-major (per §6; next in the SnapDeck order v3, v4, v1, v5, v0, v2 after 11-27 v4; last used 11-11, seven reels back — clears the 6-reel window). Fresh shoot (prefix sd-social-20261130-*): 4 stills (A t2, B t2, C t1, D t1) + 3 LTX clips (c1 from A, c2 from B, c3 from D); all stills and first/middle/last clip frames vision-QA'd (no legible text, no screens, no faces, exactly one gold element — the reading lamp, indigo-violet shadows, no drift); first takes all passed. Render: all machine checks PASS except true peak −0.2 dBTP at the 13.5 s end-card hit → delivered MP4 (video untouched, audio AAC 192k) with targeted 6 dB dips at the frame-0 hit (0–0.4 s) and the end-card hit (13.3–14.3 s) → −14.2 LUFS / −1.3 dBTP. Look: train table seat, snowy fields blurred past the cold window, one small gold reading lamp, indigo-violet shadows — first train-interior scene; distinct from all 12 recent looks (no dorm room, airplane, carrel rows, kitchen, café, quad, law library, bookshop or floor; the gold is a reading lamp, not a highlighter, pencil, mug, lid, tab, marker, pole, binder, pie dish, espresso cup or sunset). Scheduled 2026-12-10T17:00Z (Thu per §4, inside the row's week Dec 7–13, 17:00–20:00Z window, ≥ 20 h from every taken slot — live schedule shows only the two stuck `publishing` posts). Gate 1 PASS; Claude design 20261130-1549, review round 1 PASS (1 minor: this bookkeeping). Motion repo commit f23a17f; NAS /nas/spark/videos/snapdeck-dec7-1/. Note: the 2026-11-28/29 entries' "first due night Dec 1" was an off-by-one — Dec 7 − 7 days = Nov 30, so tonight was the first due night. Watch: the platform publishes ready posts early once the 20 h gap is met (§8 2026-10-22); record the actual publish path when it goes out. |
| 2026-12-01 | built `snapdeck-dec7-2` (post 6b0ed7399f841009c93f), §6 Dec 7 #2 "Final in 72 hours: the last-three-days plan." (carousel, Countdown, study mode) | IG/FB not yet published (scheduled 2026-12-10T18:00Z) · funnel 7d (11-24→12-01): profile taps 0, site landings 0, App Store taps 0 (31 pageviews / 30 visitors / 30 visits vs 14/13/13 prev 7d) — product-focused per the flat funnel | — (built, not yet published) | 8-slide carousel T P T T P T T T (serialized 651 chars, under the 2048 budget; text slides layout centered). Slide 1 hook from the row (headline "Final in 72 hours. Here's the plan." + "The notes are a mess. Swipe for the last-three-days plan."); day-by-day framing keeps it distinct from the Nov 23 #2 Countdown carousel (back-from-break, 10-day plan). Study-mode/photo→deck/pricing claims verbatim-checked against the §5 claim sheet ("Take a photo of your textbook, lecture notes, or handout. SnapDeck AI reads the content and generates a complete flashcard deck in seconds.", "Flip, answer, mark it Know it or Review", "Due cards surface first.", "Cards you miss come back.", "SnapDeck keeps score so you stop re-reading the stuff you already know.", "Percent mastered per deck and per week — not \"time spent studying\".", "Free to start", "3 new decks every month"); "72 hours" is the row's scenario, not a statistic; no scheduling/algorithm wording, no gamification language. CTA "Download free on the App Store" + allowed carousel addition "Save this for exam season"; "Tag a friend who needs this for finals" deliberately not used (already on Nov 23 #1, #4 and Nov 30 #2, #3). IG 694 chars, 0 emoji, 1 question, 5 hashtags (#SnapDeckAI #FinalsWeek #AIFlashcards #StudyTips #StudyNotes); FB 1004 chars rewritten story-driven (Monday morning, final Thursday, kitchen counter buried under notes) with the inline App Store link, plain share ask ("Share this with whoever has a final coming up." — not the reserved "Tag a friend" / "Share to your study group" lines), 4 hashtags; requirement line before the hashtags on both. Look: kitchen counter at dawn, desk level — first dawn kitchen scene (the 11-17 kitchen post was at dusk, walnut, pie dish; the 11-24 pre-dawn post was a reading room); bright cold blue-white window light, deep indigo shadows, one slice of honey-gold toast on a slate plate (photo A) and one gold rubber band on a fanned card stack (photo B, straight overhead) — toast and gold rubber band are new gold objects (not a lamp, highlighter, pencil, mug, lid, tab, marker, pole, binder, pie dish, espresso cup, ribbon or sunset); distinct from all 12 recent looks. Fresh shoot (prefixes sd-social-20261201a / sd-social-20261201b): photo A t1 re-shot once (a butter pat read as a second gold element and the shadows were neutral grey, not indigo) → t2 plain toast, blue-dawn cast, indigo shadows; photo B first take passed. Both finals and all 8 dry-run previews vision-QA'd (no legible text, no faces, no screens, exactly one gold element per photo, indigo shadows, text complete, no overflow). Gate 1 PASS; Claude design 20261201-1506, review round 1 FAIL (expected — bookkeeping not yet in the tree) → round 2 after the §6/§8 edits. Scheduled 2026-12-10T18:00:00Z (Thu per §4, inside the row's week Dec 7–13, 17:00–20:00Z window; avoids the Dec 7 #1 recorded slot 2026-12-10T17:00Z, which published early 2026-11-30T16:16Z; ≥ 20 h from every taken slot — live schedule shows only the two stuck `publishing` posts). Watch: the platform publishes ready posts early once the 20 h gap is met (§8 2026-10-22); record the actual publish path when it goes out. |
| 2026-12-02 | built `snapdeck-dec7-3` (post 6b1032119b8a4ee7e0b7), §6 Dec 7 #3 "Study guide posted: 14 pages. Exam tomorrow." (reel, Snap it) | IG/FB not yet published (scheduled 2026-12-10T17:00Z) · funnel 7d (11-25→12-02): profile taps 0, site landings 0, App Store taps 0 (37 pageviews / 36 visitors / 36 visits vs 14/13/13 prev 7d) — product-focused per the flat funnel | — (built, not yet published) | 4-scene reel (13.0 s body + 3 s end card = 16.0 s): LTX c1 (3.5 s, hook "14 pages. Exam tomorrow." at 0 s, volume 0.15), still B straight overhead on the tray stack (3.0 s, "Take the photo." / "You have a deck before you've found a pen."), LTX c2 (3.5 s, trim 0.5, "Cards you miss come back." / "Due cards surface first.", volume 0.15), still D desk-level macro on the card stack at the tray edge (3.0 s, "Flip, answer, mark it Know it or Review." / "Free to start."). All overlays are verbatim claim-sheet lines or trims ("Point your camera at your textbook, lecture slides or messy handwriting — SnapDeck AI turns them into flashcards in seconds." — full sentence in the IG caption; "Take the photo and you have a deck before you've found a pen." — trim of "A textbook page, a lecture slide, your own scribbles. Take the photo and you have a deck before you've found a pen."; "Cards you miss come back."; "Due cards surface first."; "Flip, answer, mark it Know it or Review."; "Free to start."; "3 new decks every month"); "14 pages" is the row's scenario, not a statistic; "all on your phone" (FB) is §2 product fact, not a new claim. CTA "Download free on the App Store" (default; the reel variant "Try SnapDeck AI free" was used on the 11-27 reel) + the finals-row addition "Tag a friend who needs this for finals" in IG only (row is inside the Nov 23–Dec 14 finals window); FB carries the plain share ask "Send this to someone with a final tomorrow." instead. IG 618 chars, 0 emoji, 1 question, 5 hashtags (#SnapDeckAI #FinalsWeek #AIFlashcards #ExamPrep #StudyTips); FB 821 chars rewritten story-driven (11 p.m. lab printer, 14-page study guide) with the inline App Store link, 0 questions, 4 hashtags; requirement line before the hashtags on both. Look: late-night campus computer lab, desk-level at the printer's open output tray — first computer-lab / printer scene; the printer's amber ready glow washing a fresh stack of blank pages is the only gold (a new gold object — not a lamp, highlighter, pencil, mug, lid, tab, marker, pole, binder, pie dish, string lights, book light, espresso cup or sunset), dark powered-off monitors far out of focus, cool blue-white fluorescent fill, deep indigo shadows, low side-on at tray height plus overhead and macro angles; distinct from all 12 recent looks (not the 11-23 gold desk-lamp carrel wide, not the 12-01 cold dawn kitchen, no bed, floor, carrel, window seat, bus, plane, bookshop, café or break room). Fresh shoot (prefix sd-social-20261202): 3 stills (A t2 — t1 had a legible "READY" on the printer display; B t1; D t1) + 2 LTX clips (c1 slow push-in from A, c2 slow lateral drift from D); every still and first/mid/last clip frame vision-QA'd (exactly one gold element, no legible text, no screens, no faces, indigo shadows, no drift). Render: all machine checks PASS (16.0 s, hook at 0 s, −13.9 LUFS, −1.2 dBTP, limiter takes 1.4 dB — no dip needed). Lamp skin (clean, #FBBF24 / #FFFFFF / #3730A3) alternating the 11-30 Highlighter reel; music v5 c-min (per §6; last used the 11-16 reel, seven reels back — clears the 6-reel window). Motion repo commit 63ee7af (docs/snapdeck-dec7-3.md, reels/snapdeck-dec7-3.json, assets/snapdeck-dec7-3/); NAS /nas/spark/videos/snapdeck-dec7-3/. Gate 1 PASS; Claude design 20261202-1508, review round 1 PASS with 1 minor (the §6/§8 bookkeeping — this row). Scheduled 2026-12-10T17:00:00Z (Thu per §4, inside the row's week Dec 7–13, 17:00–20:00Z window; the Dec 7 #1 recorded slot 2026-12-10T17:00Z published early 2026-11-30T16:16Z, so the live schedule showed the slot free — checked; ≥ 20 h from every taken slot; only the two stuck `publishing` posts). Watch: the platform publishes ready posts early once the 20 h gap is met (§8 2026-10-22); record the actual publish path when it goes out. |
| 2026-12-03 | built `snapdeck-dec7-4` (post 6b11797867101a9d80fb), §6 Dec 7 #4 "Losing your flashcards the week before finals? 'Genuinely possible.'" (carousel, By hand vs SnapDeck) | IG/FB not yet published (scheduled 2026-12-10T19:00Z) · funnel 7d (11-26→12-03): profile taps 0, site landings 0, App Store taps 0 (36 pageviews / 35 visitors / 35 visits vs 18/17/17 prev 7d) — product-focused per the flat funnel | — (built, not yet published) | 7-slide carousel T P T P T T T (poster layout; slide 1 headline wraps to 4 lines, the two photo prompt records kept short so the serialized slides stay well under the 2048 budget). Slide 1 hook from the row (headline "Losing your flashcards the week before finals?" + body "'Genuinely possible.'"). By-hand vs on-phone claims verbatim-checked against the §5 claim sheet ("Building a deck from one chapter: 20–40 minutes of copying" vs "Seconds", "Losing them the week before finals: Genuinely possible" vs "They're on your phone", "What it costs: Index cards, pens, your evening" vs "Free to start", "Point your camera at your textbook, lecture slides or messy handwriting — SnapDeck AI turns them into flashcards in seconds.", "Flip, answer, mark it Know it or Review. SnapDeck keeps score so you stop re-reading the stuff you already know.", "Cards you miss come back.", "Free to start", "3 new decks every month"); no other numbers, no ratings, no gamification words, no competitor names. CTA "Download free on the App Store" + the allowed carousel addition "Save this for exam season"; "Tag a friend who needs this for finals" deliberately not used (already on Dec 7 #3 yesterday and the Nov 23 / Nov 30 rows). IG 782 chars, 0 emoji, 1 question ("Which would you rather lose before finals: a scarf or the stack?"), 5 hashtags (#SnapDeckAI #FinalsWeek #AIFlashcards #Flashcards #StudentLife); FB 824 chars rewritten story-driven with the inline App Store link, plain share ask ("Send this to someone with finals coming up."), 4 hashtags; requirement line before the hashtags on both. Look: lecture hall after the last class of term, camera at floor height under raked folding seats, pale lilac-white winter-afternoon light, deep indigo shadows, blank index cards fanned on a carpeted step, a dropped mustard-gold wool scarf as the only gold — first lecture-hall-seat scene and first scarf gold; distinct from all 12 recent looks (no computer lab, kitchen counter, train, dorm, bay window, reading room, study hall, bookshop, floor or airplane; the gold is a dropped scarf, not a printer glow, toast, reading lamp, book light, ribbon, string lights, espresso cups, desk lamp, hardback, fairy lights, pie dish or sunset rim). Fresh shoot (prefix sd-social-20261203a / sd-social-20261203b): both photos first takes passed vision QA (no legible text, no faces, no hands, no screens, exactly one gold element each, indigo shadows). Dry-run previews vision-checked (no cut-off text, no bad wraps; slide 7 body merged from 3 to 2 sentences after review round 1 and re-checked). Gate 1 PASS (IG "your whole evening" → "your evening" for the verbatim claim line; FB opening polished); Claude design 20261203-1505, review round 1 FAIL (slide 7 body three sentences) → fixed, round 2 after creation and the §6/§8 edits. Schedule note: scheduledAt orders and does not hold — the platform publishes ready posts in the first 15-min cycle once the 20 h gap is met (latest published 2026-12-02T15:15Z). |
| 2026-12-04 | built `snapdeck-dec7-5` (post 6b12cd477503f54e3d40), §6 Dec 7 #5 "Group study for finals: quiz each other, don't re-read together." (carousel, Science, no numbers) | IG/FB not yet published (scheduled 2026-12-10T17:00Z) · funnel 7d (11-27→12-04): profile taps 0, site landings 0, App Store taps 0 (32 pageviews / 31 visitors / 31 visits vs 25/24/24 prev 7d) — product-focused per the flat funnel | — (built, not yet published) | 7-slide carousel T P T T P T T (serialized 1126 chars, under the 2048 budget; text-slide layout bar, rotated by itself). Slide 1 hook from the row (headline "Group study for finals: stop re-reading together." + "Quiz each other instead. Here's why."). Science row: the testing effect named qualitatively on slide 4, the single allowed citation (Roediger and Karpicke, 2006) in the IG/FB captions only, no percentages or other studies; the A/B question ends the IG caption (re-read together, or quiz each other). Product claims verbatim-checked against the §5 claim sheet and the live site ("Flip through cards, mark what you know and what needs review." — live-site line; "Cards you miss come back."; "A textbook page, a lecture slide, your own scribbles. Take the photo and you have a deck before you've found a pen."; "Take a photo of your textbook, lecture notes, or handout. SnapDeck AI reads the content and generates a complete flashcard deck in seconds."; "Free to start"; "3 new decks every month"); no other numbers. CTA "Download free on the App Store" + "Share to your study group" (group-study row; first use of that CTA — "Tag a friend who needs this for finals" and "Save this for exam season" deliberately not used: already on Dec 7 #3 and Dec 7 #2/#4). IG 704 chars, 0 emoji, 1 question, 5 hashtags (#SnapDeckAI #StudyTips #Flashcards #StudyGram #FinalsWeek); FB 1111 chars rewritten story-driven with the inline App Store link, plain share ask, 4 hashtags; requirement line before the hashtags on both. Look: campus café table at first-snow dusk, desk level and side-on: dark pewter table-top, two matte pale-stone mugs, two squared stacks of blank white index cards, fogged window bleeding cold slate-teal snow-light into deep indigo shadows, one golden glazed pastry on a saucer as the only gold; photo B low three-quarter macro on the card stacks — distinct from all 12 recent looks (no lecture hall, kitchen, computer lab, train, shared room, bay window, dorm bed, reading room, study hall, bookshop or family kitchen; the gold is a pastry, not a scarf, toast, ribbon, lamp, cup or hardback; differs from the Nov 4 café reel — first snow vs rain, pastry vs brass lamp). Fresh shoot (prefix sd-social-20261204): 2 photos, both vision-QA'd on first takes (no legible text, no faces, no screens, exactly one gold element, indigo shadows, photoreal); no retakes. Dry-run previews vision-checked (all 7 slides, text complete, no overflow; §3 colours via --colors-from). Gate 1 PASS after one IG caption fix (line 3 "So photo the chapter and turn it into cards." → "So take the photo of the chapter, and you have a deck in seconds."; "a deck in seconds" is a trim of the claim-sheet line). Slot check before create: Dec 10 17:00Z free — Dec 7 #2 (6b0ed7399f841009c93f) published 2026-12-01T14:32Z, last published 2026-12-03T14:32Z is ~170 h earlier; only the stuck 2026-05-30 and Nov 19 `publishing` posts remain (§9 owner Robert). Claude design 20261204-1509; review round 1 FAIL (bookkeeping only — post not yet created) → round 2 after creation and the §6/§8 edits. Schedule note: scheduledAt orders and does not hold — the platform publishes ready posts in the first 15-min cycle once the 20 h gap is met (latest published 2026-12-03T14:32Z). |
| 2026-12-07 | 6b05a10a17df4c0e933a "Finals week, ranked: all-nighter last, self-testing first." (carousel, Ranked) | IG r/l/c/s/sh n/a · FB r/l/c/s/sh n/a (collect-metrics wrote nothing; metricsUpdatedAt null, issue #27) · Umami 7d after publish (11-24→12-01): 32 pageviews / 31 visits, IG/FB referrer pageviews 0, appstore-click 0 | NO-DATA | none — re-judge once collect-metrics fills metrics |
| 2026-12-07 | 6b06f602c9afaa43f4de "It's Tuesday, the exam is Thursday, and the notes are a mess." (reel, Snap it) | IG r/l/c/s/sh n/a · FB r/l/c/s/sh n/a (collect-metrics wrote nothing; metricsUpdatedAt null, issue #27) · Umami 7d after publish (11-25→12-02): 33 pageviews / 32 visits, IG/FB referrer pageviews 0, appstore-click 0 · doc carries errorMessage "Failed on: instagram" despite status published | NO-DATA | none — re-judge once collect-metrics fills metrics |
| 2026-12-07 | 6b0840cf8682d4593dc2 "Learned it Monday, gone by Wednesday? The forgetting curve." (carousel, Science, no numbers) | IG r/l/c/s/sh n/a · FB r/l/c/s/sh n/a (collect-metrics wrote nothing; metricsUpdatedAt null, issue #27) · Umami 7d after publish (11-26→12-03): 38 pageviews / 37 visits, IG/FB referrer pageviews 0, appstore-click 0 | NO-DATA | none — re-judge once collect-metrics fills metrics |
| 2026-12-07 | 6b0998802a4e055b9549 "1 a.m., roommate asleep, anatomy final at 9." (reel, 1 a.m.) | IG r/l/c/s/sh n/a · FB r/l/c/s/sh n/a (collect-metrics wrote nothing; metricsUpdatedAt null, issue #27) · Umami 7d after publish (11-27→12-04): 35 pageviews / 34 visits, IG/FB referrer pageviews 0, appstore-click 0 | NO-DATA | none — re-judge once collect-metrics fills metrics |
| 2026-12-07 | 6b0d9da71fdacc05330f "Train home for the holidays, tunnels all the way, exam in January." (reel, No signal) | published 2026-11-30T16:16Z (7 days before its recorded 2026-12-10T17:00Z slot, consistent with the platform publishing ready posts in the first 15-min cycle once the 20 h gap is met, §8 2026-10-22; actual publish path recorded) · IG r/l/c/s/sh n/a · FB r/l/c/s/sh n/a (collect-metrics wrote nothing; metricsUpdatedAt null, issue #27) · Umami 7d after publish (11-30→12-07): 37 pageviews / 37 visits, IG/FB referrer pageviews 0, appstore-click 0 | NO-DATA | none — re-judge once collect-metrics fills metrics |
| 2026-12-07 | built `snapdeck-dec14-1` (post 6b16cfdbbe52249d7c14), §6 Dec 14 #1 "Last final on Friday. See what's mastered, honestly." (reel, Countdown, progress stats) | IG/FB not yet published (scheduled 2026-12-17T17:00Z — Thursday per §4, 17:00–20:00Z window, inside the Dec 14–20 week; live schedule re-checked before create: only the two stuck `publishing` posts, last published 2026-12-04T14:33Z; per the §8 2026-10-22 behaviour the platform publishes ready posts in the first 15-min cycle once the 20 h gap is met, so the slot only orders — expect early publish, record the actual path when it goes out) · funnel 7d (11-30→12-07): profile taps 0, site landings 0, App Store taps 0 (pageviews 37 / visitors 37 / visits 37 vs 30/29/29 prev 7d) — product-focused per the flat funnel | — (built, not yet published) | 5-shot reel (16.0 s body + 3.0 s end card = 19.0 s): LTX c1 from A (3.5 s, hook "Last final on Friday." / "Two piles and a feeling?" at 0 s, volume 0.15 — the push-in runs the foreground card stack out of frame by the end of the clip, a composition choice, all frames clean; shot 2 re-establishes the cards in macro); still B macro (3.0 s, "Flip, answer." / "Mark it Know it or Review."); LTX c2 from C (3.5 s, trim 0.5, "Percent mastered per deck and per week." / "See what's mastered, honestly.", volume 0.15); still D top-down flat-lay (3.0 s, "Cards you miss come back." / "Due cards surface first."); still E wide deeper dusk (3.0 s, "Free to start."). All overlays verbatim claim-sheet lines or allowed trims ("Flip, answer" / "Mark it Know it or Review" split, "Percent mastered per deck and per week." trim, "Free to start.", "3 new decks every month"; "Two piles and a feeling" is the site's own by-hand comparison-table line "Knowing what you've mastered: Two piles and a feeling"); no other numbers. CTA "Download free on the App Store" (default; end card + sub "Free on the App Store" + real icon assets/snapdeck/app-icon.png) + the finals-row addition "Tag a friend who needs this for finals" in IG only (row is a Nov 23–Dec 14 finals row); FB carries the plain share ask "Send this to someone with a final on Friday." instead. IG 621 chars, 0 emoji, 1 audience question ("Which chapter do you trust least right now?" — the hook's rhetorical "Two piles and a feeling?" not counted, per the Dec 7 #4 convention), 5 hashtags (#SnapDeckAI #FinalsWeek #AIFlashcards #ExamPrep #StudyTips); FB 859 chars rewritten story-driven with the inline App Store link, 4 hashtags; requirement line before the hashtags on both. Gate 1: the design's IG opening "...and you still can't say which chapters you actually know?" was rewritten to "...and your notes are two piles and a feeling?" (it echoed the pruned Nov 16 #1 hook "Which chapters do you actually know?"; the design's own risk note kept "Two piles and a feeling?" as the problem line); the FB opening was likewise reworked off "four chapters / which of them do you actually know". Highlighter skin (bold, #FBBF24 / #16151F) alternating the 12-02 Lamp reel; music v0 c-major (per §6; last used 11-18, six reels back — clears the 6-reel window). Fresh shoot (prefixes sd-social-20261207 / b / c / d / e): finals A = c_00002 (t4 — t1/t2/t3 rendered multiple lit posts, t1/t2 with lit windows), B = b_00002 (t2 — t1 rendered a candle-like warm mass instead of lamp bokeh), C = e_00001 (t3 — t1 15–20 lit posts, t2 ~6 background light points), D = e_00003 (t4 — t1/t2/t3 kept a diagonal angle instead of the true overhead), E = d_00003 (t2 — t1 a row of 8–10 lit posts + lit windows); 2 LTX clips (c1 4.5 s from A, c2 4.5 s from C, both first takes; first/middle/last frames QA'd). All finals stills and clip frames vision-QA'd (exactly one gold lamp post, indigo shadows, no legible text, no faces, no screens; the single-solitary-post anchors fixed every multi-lamp failure). Render: all machine checks PASS (19.0 s, hook at 0 s, −13.9 LUFS, −1.4 dBTP — no targeted dip needed). Look: campus footpath at snow-dusk, first snowfall, one lit gold lamp post as the only gold with the other posts dark, indigo-violet dusk sky, blank index-card stack on a snow-dusted low stone ledge, shallow DOF, 35–50 mm, desk-to-knee height — first lamp-post/path scene; distinct from all 12 recent looks (the gold is a lit lamp post, not a desk lamp, book light, string lights, printer glow, pastry, scarf, toast, mug, ribbon, cup lid or carrel; the only earlier outdoor post is the 11-09 frosty sunrise quad). §7 (Monday): the 5 posts published 11-24→11-30 (6b05a10a, 6b06f602, 6b0840cf, 6b099880, 6b0d9da7) all NO-DATA — metricsUpdatedAt null (collect-metrics wrote nothing, issue #27), 0 IG/FB referrer pageviews and 0 appstore-clicks in each 7-day post-publish window; rows appended above. 6b0d9da7 published 2026-11-30T16:16Z, 7 days before its recorded 2026-12-10T17:00Z slot (early-publish behaviour, actual path recorded). Claude design 20261207-1521 → review round 1 FAIL (FB caption paraphrased the photo-to-deck claim and the "time spent studying" quote punctuation — fixed verbatim per the fix: "Take a photo of your textbook, lecture notes, or handout. SnapDeck AI reads the content and generates a complete flashcard deck in seconds." + "PDF import — drop in a handout or reading list" + verbatim "Percent mastered per deck and per week — not \"time spent studying\"."; minor: question-count logging and the pre-create bookkeeping, addressed here) → round 2 after creation and the §6/§8 edits. Motion repo commit 0a9b0be (docs/snapdeck-dec14-1.md, reels/snapdeck-dec14-1.json, the 7 used asset files); NAS /nas/spark/videos/snapdeck-dec14-1/ (both MP4s + contact/phone/poster/impacts + post text). Watch: the platform published the earlier Dec 7 week posts before their recorded slots (§8 2026-10-22); record this post's actual publish path when it goes out. |

- 2026-12-05 — no row due tonight: the first `queued` §6 row is Dec 14 #1 and
  its week starts Mon Dec 14 (9 days out; due only when ≤7 — first due night
  is Fri Dec 7). §7 review not due (Saturday — the §7 procedure runs
  Mondays). `plan_prune` removed the published Dec 7 #5 row (6b12cd477503f54e3d40,
  published 2026-12-04T14:33Z — consistent with the platform publishing ready
  posts in the first 15-min cycle once the 20 h gap is met, §8 2026-10-22;
  actual publish path recorded). Funnel 7d (11-28→12-05): profile taps 0, site
  landings 0, App Store taps 0 (31 pageviews, 30 visitors, 30 visits vs
  27/26/26 prev 7d) — still no attributed social traffic. Schedule checked:
  no `failed` posts to reschedule; only the stuck 2026-05-30 `publishing`
  post (6a0ab5e70017d53c950c, §9 owner Robert) and the Nov 16 #3 carousel
  (6af328a22584cc1de91f), now 16 days past its 2026-11-19T17:00Z slot still in
  `publishing` — reschedule retried tonight (target 2026-12-11T17:00Z) and
  refused (`publishing` posts can only become ready/failed/draft first);
  watching. Next build: Dec 14 #1 (reel, Countdown, progress stats,
  Highlighter · v0 c-major, "Last final on Friday. See what's mastered,
  honestly."), due from the night of Dec 7.

- 2026-12-06 — no row due tonight: the first `queued` §6 row is Dec 14 #1 and
  its week starts Mon Dec 14 (8 days out; due only when ≤7 — first due night
  is tomorrow, Sun Dec 7). §7 review not due (Sunday — the §7 procedure runs
  Mondays). `plan_prune` removed nothing (no `posted`/published `built` rows —
  Dec 7 #1–#4 built/scheduled 2026-12-10; Dec 7 #5 published Dec 4, pruned
  2026-12-05). Funnel 7d (11-29→12-06): profile taps 0, site landings 0,
  App Store taps 0 (pageviews 35 / prev 27, visitors 34 / prev 27, visits 34 /
  prev 27) — still no attributed social traffic. Schedule checked: no `failed`
  posts to reschedule; only the stuck 2026-05-30 `publishing` post
  (6a0ab5e70017d53c950c, §9 owner Robert) and the Nov 16 #3 carousel
  (6af328a22584cc1de91f), now 17 days past its 2026-11-19T17:00Z slot still in
  `publishing` (reschedule refused on every retry since 2026-11-28 —
  `publishing` posts can only become ready/failed/draft first); watching.
  Next build: tomorrow, Dec 14 #1 (reel, Countdown, progress stats,
  Highlighter · v0 c-major, "Last final on Friday. See what's mastered,
  honestly.") — first due row; fresh shoot required, scene per the row (snowy
  campus path at dusk, gold lamp posts).

| 2026-12-08 | built `snapdeck-dec14-2` (post 6b1811e1c1ab9ffe8e8c), §6 Dec 14 #2 "Six hours of chemistry, then nothing else? Try mixing subjects." (carousel, Science, no numbers, interleaving) | IG/FB not yet published (scheduled 2026-12-20T17:00Z — Sunday of the Dec 14–20 week per §4; the Dec 14 #1 reel holds Thu 2026-12-17T17:00Z; live schedule re-checked before create: only the two stuck `publishing` posts + that slot, so the 20 h gap holds; per the §8 2026-10-22 behaviour the platform publishes ready posts in the first 15-min cycle once the gap is met, so the slot only orders — expect early publish, record the actual path when it goes out) · funnel 7d (12-01→12-08): profile taps 0, site landings 0, App Store taps 0 (37 pageviews / 37 visitors / 37 visits vs 31/30/30 prev) — product-focused per the flat funnel | — (built, not yet published) | 8-slide carousel T P T T P T T T (slides serialized 1114 chars, under the 2048 budget; text-slide colours from §3 via `--colors-from`). Science row: interleaving named qualitatively (the §3-allowed finding; no citation is given for it, so none invented), no percentages or other studies; ends on the A/B (slide 8 "Block it or mix it?" + IG caption "Team A / Team B / Drop your letter below" — the hook is the caption's only question mark). Product claims verbatim-checked against the §5 claim sheet ("A deck per subject — Biology, Spanish, whatever Thursday's exam is.", "Cards you miss come back.", "Free to start", "3 new decks every month", "Take a photo of your textbook, lecture notes, or handout. SnapDeck AI reads the content and generates a complete flashcard deck in seconds." (FB)); "six hours of chemistry" is the row's scenario, not a statistic. CTA "Download free on the App Store" (default; slide 8 headline verbatim) — "Save this for exam season", "Tag a friend" and "Share to your study group" all already on the Dec 7 week posts, so no addition this post. IG 829 chars, 1 emoji (📚, the one allowed), 1 question, 5 hashtags (#SnapDeckAI #StudyTips #AIFlashcards #ExamPrep #StudentLife); FB 1024 chars rewritten story-driven with the inline App Store link, plain share ask, 4 hashtags; requirement line before the hashtags on both, on no slide. Look: chemistry-department common room, long oak table, straight overhead then low desk level; low warm mid-afternoon December sun with deep indigo shadows, one yellow pencil as the only gold; 40/50mm feel, shallow DOF — first chemistry-room scene and first warm-afternoon-overhead look (not the snow-dusk path, café, lecture hall, lab, kitchen counter, train, dorm, bay window, reading room, study hall or bookshop; the gold is a pencil in a warm room, not a lamp post, pastry, scarf, printer glow, toast, lamp, book light, ribbon, string lights, espresso cup or hardback). Fresh shoot (prefix sd-social-20261208): photo A straight overhead (t1 warm shadows + angled shot → t2 straight overhead with indigo shadows, PASS), photo B desk-level (t1 legible spine text + warm shadows → t2 plain covers, indigo shadows, PASS); all four takes vision-QA'd (no legible words, no screens, no faces, exactly one yellow pencil, indigo shadows); dry-run previews 1/8–8/8 vision-checked (colours from marketing.md, no overflow, text verbatim). Gate 1 PASS; Claude design 20261208-1506, review round 1 PASS with 1 minor (the uncommitted §6 Dec 14 #1 row deletion is plan_prune's published-row removal, §8 2026-12-07, not a lost trail).
