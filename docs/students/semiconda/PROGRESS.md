# semiconda — PROGRESS

- Language: English
- Background: soldered before; used a CAD program before; never read a schematic
- Section: **C** — front panel board
- Ring: reviews Section A's PR; reviewed by Section B
- Project 1 — Huayu Pocket (Taiwanese Mandarin drills): repository https://github.com/semiconda/huayu-pocket ·
  app https://semiconda.github.io/huayu-pocket/app/ · project page https://semiconda.github.io/huayu-pocket/
- Project 2 — esp32-morse: repository https://github.com/semiconda/esp32-morse

## 2026-11-01 — L1 (between workshops)

- **Done:** Project 2 started. Chose the project: a phone app that sends typed text as Morse
  code on the board's LED (buzzer possibly later), to be followed by a WiFi signal mapper.
  Repository `esp32-morse` created public under `semiconda` and pushed (first commit: README
  with the timing rule, .gitignore). `VISION.md` written as the step-1 vision document —
  send-once with Resend and Stop, 5–40 WPM speed control, three-level live display,
  blocking validation that names unsupported characters, all gap durations from one function
  so Farnsworth timing stays a one-place change later. Working documents (VISION, SPEC, PLAN,
  handover, notes) are gitignored by choice: they stay local, the public repository carries
  only code, README and the project page. Step 1 of Project 2 done — class reference
  firmware and phone app flashed as the hardware baseline.
- **Verified:** board enumerated as `303A:1001` on COM4 (already flashed before, so no
  BOOT+RST needed); `upload` and `uploadfs` both reported *Hash of data verified*; phone
  joined `instrument-F1D8`, opened http://192.168.4.1, **tapping Red turned the LED red and
  the chart of `base.counter` updated live**. `git check-ignore -v VISION.md` printed its
  .gitignore line, so the working documents cannot be committed by accident.
- **Next:** in a second VS Code window, have my own Claude session read `VISION.md`, answer
  its questions, then write `SPEC.md` and `PLAN.md` — no code yet. Review the plan in a
  fresh Claude session before building. Headline test to verify on hardware: ten PARIS at
  10 WPM must take 60.0 s by the phone stopwatch. Then the WiFi map project. Still to do:
  commit the .gitignore change; project website and class-wall entry at the end.
- **Gotchas:** the board's access point did not appear in the phone's WiFi list at first —
  it needs a moment and a rescan; it is not a fault. The serial port opens but prints
  nothing once the board has booted, because the firmware only prints at startup, so silence
  on the port proves nothing either way — press RST to see the boot log. The system Python
  has no pyserial; PlatformIO's own Python (`~/.platformio/penv/Scripts/python.exe`) does.

## 2026-11-02 — Project 2: built, and the project page up

- **Done:** SPEC and PLAN written, then the firmware and app built in stages, each flashed and checked before
  its commit: the board boots, serves the app and holds a WebSocket (T1), the Morse core with host tests (T2),
  the LED and its panel (T3), sending with Stop (T4), the live display (T5) and a README a stranger can use (T7).
  The access point uses WPA2 with the published passphrase `instrument`. At my request: Resend dropped (the
  message stays in the box, so Send again does it), the course credit line removed, and the app restyled as a
  telegraph operator's desk. The project page was written and published at
  https://semiconda.github.io/esp32-morse/.
- **Verified:** 76 host tests pass, and the Morse table matches the ITU reference (54/54). The board's own timing
  matched the prediction to the millisecond (HELLO at 20 WPM, 2940 ms), with no events lost even for a
  254-character message sent to three phones at once. Every bad request (unknown character, speed out of range,
  too long) is refused by the firmware. A clean clone builds, flashes and passes its tests.
- **Next:** T6, my own measurements (ten PARIS, the slow-motion video), then the page's numbers and its wall
  entry.
- **Gotchas:** the iPhone's Safari has no console reachable from Windows, so the raw-command checks go over USB
  serial instead. Windows' 260-character path limit breaks the build in a deep folder, so clone into a short
  path. My phone cannot film at 240 fps, so the slow-motion test needs rewriting before T6.

## 2026-11-03 — HW1 (between workshops): Project 1

- **Done:** Project 1, Huayu Pocket — a phone-sized drill app for Taiwanese Mandarin from zero, built on the
  course textbook (lessons 1-6, 179 words). Followed the AI method twice: v1 (word quiz in eight directions,
  listening with the Ministry of Education's Taiwanese recordings, practice table with stroke order), then v2
  (writing a word stroke by stroke, putting sentence tiles in order, filling a gap). v2 spec and plan were
  reviewed by a fresh session (14 findings, folded in) before any code; 73 sentences written new from each
  lesson's SYNTAX PRACTICE, reviewed again by a fresh session (missing word orders and one tone fixed). A deck
  validator with 35 test fixtures runs on every commit and in GitHub Actions. Deployed on GitHub Pages; project
  page written (`index.html` at the repository root).
- **Verified:** predicted next to measured, on the project page and in `SPEC.md`: 0 repeated wrong-option sets
  in 18,464 repeat showings; every word once before any repeat; 6,776 of 6,776 option sets the answer's length;
  word-order tiles never dealt already correct; gap options exactly as written (20/20); writing traced correctly
  gives "Clean", two deliberate wrong strokes give "2 mistakes". On my phone: writing graded right at the
  default tolerance, and I read all 73 sentences (one changed: no "hot" about a person).
- **Next:** the class wall entry for Project 1; lessons 7-12 as the course reaches them; then Project 2's spec
  and plan.
- **Gotchas:** 我 (wǒ) has no recording in the Ministry's package, so words with it are reading-only — accepted,
  not worked around. Headless Chrome with virtual time barely fires `requestAnimationFrame`, so stroke
  animations never finish there unless shimmed. Removing a pushed commit needs a force-push, which Claude Code's
  auto mode blocks until you say to run it.

## 2026-11-08 — HW1 (between workshops): Project 1, Sounds

- **Done:** Sounds (added 2026-11-06) — hear one syllable, pick it among four that differ only in tone or in one
  look-alike sound — tried on my phone. The project page now describes it as the fourth question kind, explains
  how its options are built, and lists its checks; `handover.md` and `PLAN.md` record the phone check. Commit and
  author names in both project repositories are now `semiconda`; the two repositories were recreated on GitHub to
  drop the old history, so their GitHub Actions run history starts again.
- **Verified:** Sounds on my phone: it works. Headless, before that: 400 of 400 sound questions had four
  different options. Both project sites load after the repositories were recreated.
- **Next:** rewrite the Huayu Pocket project page in my own words; then its class-wall entry. Project 2: T6
  measurements, a video, its page numbers and wall entry.
- **Gotchas:** the project page's kind-share check (⅓ each) was measured before Sounds existed; it was dropped
  from the page rather than left stale — with Sounds on, the expected share is ¼ each, not yet measured. The
  course asks for the spec's checks, predicted next to measured, so the page keeps those and puts the phone
  checks in one line.

## 2026-11-09 — HW1 (between workshops): Project 1 finished

- **Done:** the start screen is now three rows: what to practise (Words, Sentences, Sounds), how (Reading,
  Hearing, Writing) and show in (Pinyin, Characters). I went through the project page line by line: impersonal
  wording, plainer descriptions of each question kind, and a pointer to the guide for adding lessons. The class
  wall card is up.
- **Verified:** the page and the app load at their addresses; the card shows on the class wall.
- **Next:** Project 2: agree a filming method, T6 measurements, a video, the page's numbers and its wall entry.

## 2026-11-17 — Project 2: the project page in my own words

- **Done:** I checked the whole project page line by line and reworded it in my own words. It now opens with what
  the project does, a translator from phone to LED, and presents the tests as how it was checked rather than as
  its purpose. Other changes: plainer wording for what the board does with the message, the oscilloscope aside
  removed, and the dot formula now shows where 1200 / WPM comes from. No semicolons or long dashes inside
  sentences.
- **Verified:** the page loads at https://semiconda.github.io/esp32-morse/ after each push.
- **Next:** the "What was verified" section waits for the measurements. Find the phone's real frame rate, since
  it cannot film at 240 fps.

## 2026-11-18 — Project 1: lessons 1–6 completed, lesson 7 added

- **Done:** lessons now take their words from the whole chapter, not only its VOCABULARY section, keeping only
  words that belong to what the lesson teaches. Lesson 4 gains 找 and the footnoted measure words 份 輛 雙 件 瓶 罐.
  Lesson 2 gains 高 累 餓 渴, lesson 5 隻 and 阿姨, lesson 6 矮 胖 瘦, 像機 and 怎麼樣 (my calls where it was
  unclear). Lesson 7 (你的法文念得真好聽) added: 42 words and 13 sentences on its patterns. The textbook PDF now sits
  at the repository root, gitignored.
- **Verified:** the deck validator passes on every commit. A fresh session reviewed lesson 7's sentences and
  found gap options that were ungrammatical in their slot or also a right answer, all fixed.
- **Next:** go through the printed vocabulary of lessons 5 and 6 for sub-entries and variants the first pass
  skipped.
- **Gotchas:** erhua words are kept as printed and stay reading-only, since the recordings don't cover them.

## 2026-11-26 — Project 1: lessons 5 and 6 sub-entries; Project 2: wall card

- **Done:** Project 1: lesson 5 gains 子, 兒, 姊姊 and 張 (measure word), lesson 6 gains 電視機, 照相機 and 相機, my
  picks from printed sub-entries and variants (25 and 26 November). The lesson guide now says to keep printed
  sub-entries and variants, with me deciding each case. Project 2: the class wall card is up, with the blurb in
  my words and no image yet.
- **Verified:** the validator passes. 張 is now in two decks with different meanings, which the validator notes
  instead of refusing, and no question shows two rows with the same character.
- **Next:** Project 2: the measurements, then the GIF on the wall card and the project page.
- **Gotchas:** Zhāng the surname and zhāng the measure word play the same recording, so the sound-only homophone
  rule now ignores case.

## 2026-11-27 — Project 2: measurements done

- **Done:** my phone films at 60 fps, not 240, so the slow-motion test now times four long runs (`EEEEEEEEEE`,
  `TTTTTTTTTT`, `E E E E E`, `IIIII`) instead of single dots and dashes. I filmed them, plus a long message for the
  display test and a short video for the GIF. Claude measured the videos with a script that reads the LED's
  brightness in every frame. The featuring video was sideways and is now upright, and the GIF is made (4 MB).
- **Verified:** ten PARIS timed by the board at 59.160 s (10 WPM) and 118.320 s (5 WPM), exactly as predicted. The
  four runs are each within one frame of the prediction, so a dash is 3 dots, a letter gap 3 and a word gap 7. At
  40 WPM the screen follows the LED by 67 ms, the same at the end as at the start, and no events were lost.
- **Next:** put the numbers and the GIF on the project page, rewrite its test descriptions for 60 fps, review the
  "What was verified" section, then add the GIF to the wall card.
- **Gotchas:** I can't stop a stopwatch to the millisecond, so test 1 rests on the board's own timing. The iPhone
  marked the video as portrait although it was filmed level, so players turned it sideways.

## 2026-11-27 — Project 2: results on the page, the page reviewed, the GIF on the wall

- **Done:** the project page now shows the measured results and the GIF at the top. Tests 2 and 4 are described
  for the 60 fps camera, and test 1 is the board's own time only. I went through "What was verified", the last
  part of the page I hadn't reviewed: no stopwatch, no dates, no test that wasn't run, and a plainer sentence for
  the laptop tests. The GIF is now sharper (760 px, readable phone text, 6 MB) and is on the class wall card too.
- **Verified:** the page loads at https://semiconda.github.io/esp32-morse/ with the GIF and every result
  filled in. The wall card shows the GIF.
- **Next:** nothing required for Project 2. Optional: the results in the README, and keeping or dropping the
  in-browser PARIS demo now that the GIF shows the real board.
- **Gotchas:** a GIF of a phone video gets large fast, because camera noise changes every frame. Ordered dithering
  and light denoising kept it under the wall's 8 MB limit.
