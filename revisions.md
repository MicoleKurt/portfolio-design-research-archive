# Revisions

Site commits in time order (UTC). Messages redacted, authors omitted, changed files from `git log --numstat` (+added / -deleted lines). The link to a prompt is **inferred**: the latest kept prompt within 6 hours before the commit.

<a id="c-repo-a-8eab964"></a>
## repo-a `8eab964` · 2026-08-15T14:12:29Z
**Initial commit**

- Inferred prompt: none within 6 h
- Files changed (45):
  - `.gitignore` (+35 / -0)
  - `my-portfolio-draft/.gitignore` (+4 / -0)
  - `my-portfolio-draft/.vercelignore` (+5 / -0)
  - `my-portfolio-draft/index.html` (+25 / -0)
  - `my-portfolio-draft/package-lock.json` (+2677 / -0)
  - `my-portfolio-draft/package.json` (+23 / -0)
  - `my-portfolio-draft/postcss.config.js` (+6 / -0)
  - `my-portfolio-draft/public/CCS225-Quantum-Coin-Toss.pdf` (+- / --)
  - `my-portfolio-draft/public/favicon.svg` (+6 / -0)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[file removed]` (+- / --)
  - `my-portfolio-draft/public/robots.txt` (+2 / -0)
  - `my-portfolio-draft/public/videos/[SAMPLE_VIDEO].mp4` (+- / --)
  - `my-portfolio-draft/public/videos/[SAMPLE_VIDEO].mp4` (+- / --)
  - `my-portfolio-draft/public/videos/[SAMPLE_VIDEO].mp4` (+- / --)
  - `[file removed]` (+- / --)
  - `my-portfolio-draft/public/videos/[SAMPLE_VIDEO].mp4` (+- / --)
  - `my-portfolio-draft/src/App.jsx` (+53 / -0)
  - `my-portfolio-draft/src/components/About.jsx` (+138 / -0)
  - `my-portfolio-draft/src/components/Certifications.jsx` (+161 / -0)
  - `my-portfolio-draft/src/components/Contact.jsx` (+230 / -0)
  - `my-portfolio-draft/src/components/DesignPatterns.jsx` (+162 / -0)
  - `my-portfolio-draft/src/components/Hero.jsx` (+265 / -0)
  - `my-portfolio-draft/src/components/Navbar.jsx` (+345 / -0)
  - `my-portfolio-draft/src/components/Projects.jsx` (+384 / -0)
  - `my-portfolio-draft/src/components/TechStack.jsx` (+110 / -0)
  - `my-portfolio-draft/src/hooks/useTypewriter.js` (+49 / -0)
  - `my-portfolio-draft/src/index.css` (+255 / -0)
  - `my-portfolio-draft/src/main.jsx` (+10 / -0)
  - `my-portfolio-draft/tailwind.config.js` (+48 / -0)
  - `my-portfolio-draft/vite.config.js` (+6 / -0)
  - `package-lock.json` (+6 / -0)

<a id="c-repo-b-9e14972"></a>
## repo-b `9e14972` · 2026-11-06T17:00:58Z
**Shinobi portfolio: hero intro, 3D shinobi world, sections opened from the ring**

- Inferred prompt (not certain): [e005-00001](timeline/005_2026-11-06_37144080.md#e005-00001)
- Files changed (341):
  - `.gitattributes` (+20 / -0)
  - `.gitignore` (+4 / -0)
  - `.vercelignore` (+7 / -0)
  - `.vscode/settings.json` (+5 / -0)
  - `README.md` (+56 / -0)
  - `[file removed]` (+45 / -0)
  - `docs/PROMPT-2026-10-17-readability.md` (+30 / -0)
  - `index.html` (+29 / -0)
  - `package-lock.json` (+2684 / -0)
  - `package.json` (+24 / -0)
  - `postcss.config.js` (+6 / -0)
  - `public/CCS225-Quantum-Coin-Toss.pdf` (+- / --)
  - `[file removed]` (+- / --)
  - `[file removed]` (+- / --)
  - `public/favicon.svg` (+6 / -0)
  - `public/fonts/reggae-one-latin.woff2` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[file removed]` (+- / --)
  - `[file removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - ... and 281 more

<a id="c-repo-b-d6b53f9"></a>
## repo-b `d6b53f9` · 2026-11-06T17:08:12Z
**Madara theme, HD hand sign, no navbar, back button on every section**

- Inferred prompt (not certain): [e005-00018](timeline/005_2026-11-06_37144080.md#e005-00018)
- Files changed (7):
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `src/App.jsx` (+7 / -1)
  - `src/components/ShinobiRing.jsx` (+8 / -2)
  - `src/components/shinobi.css` (+27 / -0)

<a id="c-repo-b-718d87f"></a>
## repo-b `718d87f` · 2026-11-06T17:11:31Z
**Super-HD Susanoo and Mangekyo, Naruto lettering site-wide**

- Inferred prompt (not certain): [e005-00018](timeline/005_2026-11-06_37144080.md#e005-00018)
- Files changed (4):
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `src/index.css` (+11 / -3)
  - `tailwind.config.js` (+3 / -3)

<a id="c-repo-b-3caee77"></a>
## repo-b `3caee77` · 2026-11-06T17:14:17Z
**Gaara theme: drifting love kanji and Shukaku; drop View Projects from hero**

- Inferred prompt (not certain): [e005-00018](timeline/005_2026-11-06_37144080.md#e005-00018)
- Files changed (4):
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `src/components/Hero.jsx` (+0 / -13)
  - `src/components/ShinobiRing.jsx` (+44 / -16)

<a id="c-repo-b-2c8b2a3"></a>
## repo-b `2c8b2a3` · 2026-11-06T17:21:15Z
**Charge power for every shinobi, Minato theme, Gaara rebalanced**

- Inferred prompt (not certain): [e005-00018](timeline/005_2026-11-06_37144080.md#e005-00018)
- Files changed (5):
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `src/App.jsx` (+2 / -2)
  - `src/components/ShinobiRing.jsx` (+126 / -28)
  - `src/components/shinobi.css` (+23 / -0)

<a id="c-repo-b-8f43e7d"></a>
## repo-b `8f43e7d` · 2026-11-06T17:24:41Z
**Susanoo as the drifting centrepiece, Uchiha crests, Gaara sand**

- Inferred prompt (not certain): [e005-00018](timeline/005_2026-11-06_37144080.md#e005-00018)
- Files changed (5):
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `src/components/Footer.jsx` (+2 / -1)
  - `src/components/ShinobiRing.jsx` (+123 / -29)

<a id="c-repo-b-e1668d8"></a>
## repo-b `e1668d8` · 2026-11-06T17:30:38Z
**Hand cursor on clickables, click guard, darker forest and desert, fixes**

- Inferred prompt (not certain): [e005-00018](timeline/005_2026-11-06_37144080.md#e005-00018)
- Files changed (2):
  - `src/components/ShinobiRing.jsx` (+54 / -10)
  - `src/components/shinobi.css` (+90 / -3)

<a id="c-repo-b-b0b2777"></a>
## repo-b `b0b2777` · 2026-11-06T17:34:41Z
**Jiraiya toad summon, Sharingan awakening into Mangekyo**

- Inferred prompt (not certain): [e005-00064](timeline/005_2026-11-06_37144080.md#e005-00064)
- Files changed (5):
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `src/components/ShinobiRing.jsx` (+99 / -3)
  - `src/components/shinobi.css` (+19 / -0)

<a id="c-repo-b-02770ea"></a>
## repo-b `02770ea` · 2026-11-06T17:35:14Z
**Activate Susanoo: it rises and grows to tower over the ring**

- Inferred prompt (not certain): [e005-00064](timeline/005_2026-11-06_37144080.md#e005-00064)
- Files changed (1):
  - `src/components/ShinobiRing.jsx` (+4 / -2)

<a id="c-repo-b-7f4996d"></a>
## repo-b `7f4996d` · 2026-11-06T17:43:03Z
**Themed section pages, sand shield dome, gold kunai, toad summon, mobile**

- Inferred prompt (not certain): [e005-00093](timeline/005_2026-11-06_37144080.md#e005-00093)
- Files changed (4):
  - `[screenshot removed]` (+- / --)
  - `src/App.jsx` (+27 / -7)
  - `src/components/ShinobiRing.jsx` (+213 / -43)
  - `src/components/shinobi.css` (+83 / -0)

<a id="c-repo-b-926a8d0"></a>
## repo-b `926a8d0` · 2026-11-06T17:46:06Z
**Calm Susanoo before activation, yellow Yellow Flash, no stray summons**

- Inferred prompt (not certain): [e005-00093](timeline/005_2026-11-06_37144080.md#e005-00093)
- Files changed (3):
  - `[screenshot removed]` (+- / --)
  - `src/components/ShinobiRing.jsx` (+25 / -10)
  - `src/components/shinobi.css` (+14 / -0)

<a id="c-repo-b-0b2018d"></a>
## repo-b `0b2018d` · 2026-11-06T17:59:32Z
**Hashirama from your pictures, Rinnegan, wood backdrop, cleaner toads**

- Inferred prompt (not certain): [e005-00093](timeline/005_2026-11-06_37144080.md#e005-00093)
- Files changed (6):
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `src/App.jsx` (+0 / -1)
  - `src/components/ShinobiRing.jsx` (+61 / -16)
  - `src/components/shinobi.css` (+85 / -0)

<a id="c-repo-b-dfb6654"></a>
## repo-b `dfb6654` · 2026-11-06T18:03:23Z
**Itachi: Sharingan at rest, Mangekyo only on awakening, clouds always on**

- Inferred prompt (not certain): [e005-00176](timeline/005_2026-11-06_37144080.md#e005-00176)
- Files changed (5):
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `src/App.jsx` (+2 / -1)
  - `src/components/ShinobiRing.jsx` (+16 / -7)
  - `src/components/shinobi.css` (+6 / -1)

<a id="c-repo-b-9496701"></a>
## repo-b `9496701` · 2026-11-06T18:13:01Z
**Section sidebar, kunai picture, low-spec mode, transition fix**

- Inferred prompt (not certain): [e005-00176](timeline/005_2026-11-06_37144080.md#e005-00176)
- Files changed (6):
  - `[screenshot removed]` (+- / --)
  - `src/App.jsx` (+24 / -23)
  - `src/components/SectionRail.jsx` (+86 / -0)
  - `src/components/ShinobiRing.jsx` (+17 / -6)
  - `src/components/shinobi.css` (+51 / -0)
  - `vite.config.js` (+13 / -0)

<a id="c-repo-b-aaa0109"></a>
## repo-b `aaa0109` · 2026-11-07T01:02:13Z
**Chidori drift, Yellow Flash 3D, toad smoke, bluer Rasengan, privacy notice**

- Inferred prompt: none within 6 h
- Files changed (8):
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `src/App.jsx` (+2 / -0)
  - `src/components/Footer.jsx` (+4 / -2)
  - `src/components/PrivacyNotice.jsx` (+67 / -0)
  - `src/components/ShinobiRing.jsx` (+159 / -18)
  - `src/components/shinobi.css` (+25 / -0)

<a id="c-repo-b-3a2900b"></a>
## repo-b `3a2900b` · 2026-11-07T01:05:39Z
**Section groups rail only, white summoning scroll, bigger great toads**

- Inferred prompt: none within 6 h
- Files changed (4):
  - `src/App.jsx` (+1 / -1)
  - `src/components/SectionRail.jsx` (+6 / -24)
  - `src/components/ShinobiRing.jsx` (+44 / -21)
  - `src/components/shinobi.css` (+10 / -2)

<a id="c-repo-b-9306c34"></a>
## repo-b `9306c34` · 2026-11-07T01:16:12Z
**Realistic Wood Style, radial Chidori burst, white Jiraiya scene**

- Inferred prompt (not certain): [e005-00208](timeline/005_2026-11-06_37144080.md#e005-00208)
- Files changed (2):
  - `src/components/ShinobiRing.jsx` (+142 / -72)
  - `src/components/shinobi.css` (+21 / -0)

<a id="c-repo-b-c23bf00"></a>
## repo-b `c23bf00` · 2026-11-07T01:16:39Z
**Featured work: deep warm ink-brown scene instead of white**

- Inferred prompt (not certain): [e005-00208](timeline/005_2026-11-06_37144080.md#e005-00208)
- Files changed (1):
  - `src/components/shinobi.css` (+7 / -16)

<a id="c-repo-b-e606951"></a>
## repo-b `e606951` · 2026-11-07T01:17:55Z
**Hashirama's button: Awaken the Sage Jutsu**

- Inferred prompt (not certain): [e005-00208](timeline/005_2026-11-06_37144080.md#e005-00208)
- Files changed (1):
  - `src/components/ShinobiRing.jsx` (+1 / -1)

<a id="c-repo-b-e73a3f5"></a>
## repo-b `e73a3f5` · 2026-11-07T01:19:01Z
**Hashirama's eyes: big and fully visible when the Sage Jutsu awakens**

- Inferred prompt (not certain): [e005-00208](timeline/005_2026-11-06_37144080.md#e005-00208)
- Files changed (1):
  - `src/components/ShinobiRing.jsx` (+1 / -1)

<a id="c-repo-b-14ddcd5"></a>
## repo-b `14ddcd5` · 2026-11-07T01:20:29Z
**Yellow Flash: thin golden arcs crawling along the kunai**

- Inferred prompt (not certain): [e005-00208](timeline/005_2026-11-06_37144080.md#e005-00208)
- Files changed (1):
  - `src/components/ShinobiRing.jsx` (+89 / -38)

<a id="c-repo-b-bb1e423"></a>
## repo-b `bb1e423` · 2026-11-07T01:21:57Z
**Plain section descriptions and a clearer hint**

- Inferred prompt (not certain): [e005-00208](timeline/005_2026-11-06_37144080.md#e005-00208)
- Files changed (1):
  - `src/components/ShinobiRing.jsx` (+7 / -7)

<a id="c-repo-b-c0a2f82"></a>
## repo-b `c0a2f82` · 2026-11-07T01:24:49Z
**Opening legal, trademarks & privacy scrolls to the notes**

- Inferred prompt (not certain): [e005-00208](timeline/005_2026-11-06_37144080.md#e005-00208)
- Files changed (2):
  - `src/components/Footer.jsx` (+10 / -1)
  - `src/components/PrivacyNotice.jsx` (+2 / -1)

<a id="c-repo-b-cf5a282"></a>
## repo-b `cf5a282` · 2026-11-07T01:25:23Z
**Charging clears the stage: other items fade back, toads emphasised**

- Inferred prompt (not certain): [e005-00208](timeline/005_2026-11-06_37144080.md#e005-00208)
- Files changed (1):
  - `src/components/ShinobiRing.jsx` (+11 / -8)

<a id="c-repo-b-3a31bff"></a>
## repo-b `3a31bff` · 2026-11-07T01:34:54Z
**Section menu styled like the main navbar; no window scroll snapping**

- Inferred prompt (not certain): [e005-00245](timeline/005_2026-11-06_37144080.md#e005-00245)
- Files changed (2):
  - `src/components/SectionRail.jsx` (+61 / -56)
  - `src/components/shinobi.css` (+55 / -2)

<a id="c-repo-b-a27cf4f"></a>
## repo-b `a27cf4f` · 2026-11-07T01:39:47Z
**Section menu as a sidebar showing every item; buttons grow and glow**

- Inferred prompt (not certain): [e005-00245](timeline/005_2026-11-06_37144080.md#e005-00245)
- Files changed (2):
  - `src/components/SectionRail.jsx` (+41 / -12)
  - `src/components/shinobi.css` (+132 / -0)

<a id="c-repo-b-c6ca104"></a>
## repo-b `c6ca104` · 2026-11-07T01:45:39Z
**Sidebar picks always land at the top of the page**

- Inferred prompt (not certain): [e005-00245](timeline/005_2026-11-06_37144080.md#e005-00245)
- Files changed (3):
  - `src/components/Certifications.jsx` (+1 / -1)
  - `src/components/SectionRail.jsx` (+8 / -3)
  - `src/components/shinobi.css` (+2 / -0)

<a id="c-repo-b-ff8c7bc"></a>
## repo-b `ff8c7bc` · 2026-11-07T01:48:05Z
**Section items beside headings; sidebar by category only**

- Inferred prompt (not certain): [e005-00245](timeline/005_2026-11-06_37144080.md#e005-00245)
- Files changed (5):
  - `src/App.jsx` (+5 / -1)
  - `src/components/SectionRail.jsx` (+7 / -42)
  - `src/components/SectionSigil.jsx` (+12 / -0)
  - `src/components/shinobi.css` (+15 / -0)
  - `src/sectionTheme.js` (+6 / -0)

<a id="c-repo-b-10cbe53"></a>
## repo-b `10cbe53` · 2026-11-07T01:51:26Z
**Fix: page kept jumping back while scrolling**

- Inferred prompt (not certain): [e005-00245](timeline/005_2026-11-06_37144080.md#e005-00245)
- Files changed (2):
  - `src/App.jsx` (+5 / -0)
  - `src/components/SectionRail.jsx` (+9 / -1)

<a id="c-repo-b-52f5fa1"></a>
## repo-b `52f5fa1` · 2026-11-07T01:52:55Z
**Remove the Enter button; clicking the front item enters**

- Inferred prompt (not certain): [e005-00245](timeline/005_2026-11-06_37144080.md#e005-00245)
- Files changed (1):
  - `src/components/ShinobiRing.jsx` (+0 / -3)

<a id="c-repo-b-395085a"></a>
## repo-b `395085a` · 2026-11-10T03:18:30Z
**Collapsible in-section nav, landing-style About, per-shinobi entrances**

- Inferred prompt (not certain): [e004-00271](timeline/004_2026-11-06_59de6fa8.md#e004-00271)
- Files changed (8):
  - `[file removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `src/App.jsx` (+33 / -6)
  - `src/components/About.jsx` (+87 / -103)
  - `src/components/FloatingNav.jsx` (+205 / -0)
  - `src/components/Projects.jsx` (+48 / -0)
  - `src/components/TeleportFX.jsx` (+66 / -0)
  - `src/components/shinobi.css` (+380 / -5)

<a id="c-repo-b-7669110"></a>
## repo-b `7669110` · 2026-11-11T03:23:27Z
**Shukaku grows from the old picture; Minato teleports; clean cutout**

- Inferred prompt: none within 6 h
- Files changed (2):
  - `[screenshot removed]` (+- / --)
  - `src/components/ShinobiRing.jsx` (+36 / -3)

<a id="c-repo-b-907ed9f"></a>
## repo-b `907ed9f` · 2026-11-11T03:43:16Z
**Visible great toads, Minato teleports away, Shukaku face in frame**

- Inferred prompt (not certain): [e004-00302](timeline/004_2026-11-06_59de6fa8.md#e004-00302)
- Files changed (2):
  - `src/components/ShinobiRing.jsx` (+33 / -19)
  - `src/components/shinobi.css` (+5 / -0)

<a id="c-repo-b-ce0a338"></a>
## repo-b `ce0a338` · 2026-11-14T15:50:29Z
**Finish pass: gated loader that preloads the world art, reading progress, calmer backdrops, card type fixes**

- Inferred prompt: none within 6 h
- Files changed (4):
  - `src/App.jsx` (+6 / -3)
  - `src/components/LoadingScreen.jsx` (+52 / -25)
  - `src/components/ScrollProgress.jsx` (+9 / -0)
  - `src/components/polish.css` (+76 / -0)

<a id="c-repo-b-fa5344e"></a>
## repo-b `fa5344e` · 2026-11-16T01:52:05Z
**Hand cursor: a shaded ninja hand on screen everywhere, leans in 3D, lifts over links, presses on click**

- Inferred prompt: none within 6 h
- Files changed (3):
  - `src/App.jsx` (+3 / -1)
  - `src/components/HandCursor.jsx` (+146 / -0)
  - `src/components/handcursor.css` (+43 / -0)

<a id="c-repo-b-98512c6"></a>
## repo-b `98512c6` · 2026-11-16T01:54:12Z
**Hand cursor: armoured glove with glowing seams, fingertip light, chakra trail and click ripple**

- Inferred prompt: none within 6 h
- Files changed (2):
  - `src/components/HandCursor.jsx` (+130 / -63)
  - `src/components/handcursor.css` (+70 / -23)

<a id="c-repo-b-040b7e6"></a>
## repo-b `040b7e6` · 2026-11-16T01:58:54Z
**Hand cursor: leaf mark engraved on the glove plate**

- Inferred prompt: none within 6 h
- Files changed (2):
  - `src/components/HandCursor.jsx` (+17 / -4)
  - `src/components/handcursor.css` (+2 / -0)

<a id="c-repo-b-597765e"></a>
## repo-b `597765e` · 2026-11-16T02:12:59Z
**Project views: label strip above every view, covers for projects without media, loading sweep, lighter image variants**

- Inferred prompt: none within 6 h
- Files changed (62):
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `[screenshot removed]` (+- / --)
  - `src/components/DeviceShowcase.jsx` (+12 / -2)
  - `src/components/Projects.jsx` (+52 / -23)
  - ... and 2 more
