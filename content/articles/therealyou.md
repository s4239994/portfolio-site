Title: TheRealYOU
Date: 2026-12-23
Tags: react, typescript, productivity
Summary: A study timer for students who have every study tool and still can't lock in: walk-in song, cinematic hype, rewards you only get by finishing.

**Source code:** [github.com/s4239994/therealyou](https://github.com/s4239994/therealyou) · **Live:** [s4239994.github.io/therealyou](https://s4239994.github.io/therealyou/)

Most students don't need another study technique. They need their phone
to stop winning. TheRealYOU turns a study session into an event you walk
into, and pays you out only when you finish it.

## How it works

- Name your mission and set a timer, from 25 minutes to 4 hours
- Choose your gatekeepers: the few people who can still reach you
- Pick a walk-in song (free full-length tracks from Audius, or any YouTube
  link) and get a full-screen "the real you has arrived" entrance
- Full-screen focus mode keeps the screen awake and counts every time you
  leave the tab
- Long sessions can offer breaks; the clock pauses while you rest
- Finish to unlock free time plus the reward you picked: manga from
  MangaDex, music, hype edits, or plain phone time. Quit early and you
  get nothing.
- Fading mid-session? The Hype Room has Diva mode (cinematic lines over
  WebGL lightning) and Legends (your favourite motivation reels via
  official embeds)

## Squad and the Android app

Squads let students lock in together: invite links, discovery by subject
and uni, live timers for every member, and a chat limit of 1-10 texts an
hour during a session that is enforced inside Postgres, not the browser.

The Android app goes further than a website can: a native Capacitor
plugin blocks every other app for the session, a call-screening service
lets only your chosen gatekeepers ring through, and Do Not Disturb keeps
notifications quiet until the timer ends.

## Stack

React 19, TypeScript, Vite, Tailwind CSS 4, React Bits animated components,
Supabase (Postgres, RLS, Realtime), Capacitor with a native Java plugin,
Audius and MangaDex APIs, Vitest, PGlite, GitHub Actions and Pages.
