# Mt Fuji Climb Planner

A single-page, step-by-step web app for planning a Mt Fuji climb, written for first-timers:

1. Start: what the climb involves, key facts, glossary
2. About you: questions, then a recommended trail
3. Trail: pros and cons, how to get there, compare all four
4. Date and hut: 2027 calendar, types of stay, hut prices against effort
5. Your plan: elevation chart, hour-by-hour timeline, group cost
6. Book and pack: personalised booking checklist, packing list, safety, copy-my-plan

## Open it

Double-click `index.html`, or from Terminal in this folder:

    open index.html

## Hosted on Railway

This repo is deployed on Railway as a static site: Railpack serves `index.html` from the
root with no extra config. Every push to `main` redeploys automatically.

## Run it as a local site (optional, to view from your phone on the same Wi-Fi)

    python3 -m http.server 8000

Then open http://localhost:8000 on the Mac, or http://<your-Mac's-IP>:8000 on your phone.

## Notes

- Prices, bus fares and rules are 2026-season figures. Update them when 2027 rules are announced.
- Everything (data, styles, script) lives in `index.html`. Trail data is in `TR`, huts in `HUTS`,
  transport fares in `TRV`, quiz questions and scoring in `Q`, holiday peaks in `PEAK`.
  Choices are saved in the browser (localStorage key `fuji-v2`).
- Hosted copy: https://claude.ai/artifact/MYWVfKMHo2dMFpgEg3b5MS

## Photos

Real photos load from Wikimedia Commons when the page is opened from this folder or from the Railway site (internet needed).
On the hosted claude.ai copy they are blocked and the app shows its drawings instead.
All photos are freely licensed (CC0, CC BY or CC BY-SA); each one shows its author and licence
with links, which those licences require. Keep the credits if you share the app.
Photo data lives in the `PH` object in `index.html`.
