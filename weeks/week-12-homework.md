# Week 12 Homework — Your Science-Fair Demo

*Assigned the week-12 session · team · a live, two-minute demo of your
app that every teammate can give alone · one PR adding `docs/demo.md` to
your team repo, merged before demo day · no slides, no recording*

# tl;dr

Demo day is a science fair. Nobody sits through a presentation. People
walk up to your table, give you about two minutes, and move on, and then
somebody else walks up. So build a demo that survives that: one story,
told live on the real app, that any one of you can tell without the
others, forty times in a row.

## The trailer, not the movie

You've spent twelve weeks making the movie, and the instinct is to show
all of it: every page, every feature, the settings screen. A trailer
doesn't do that. It picks one character with one problem, shows the best
moment, and stops while you still want more. It's two minutes long, and
it plays on a loop.

That's the job. And a trailer isn't shot, it's cut, from footage that
already exists. Your footage is the app you already built. Everything
below is editing: what to show, in what order, with which data on the
screen, and what to leave out.

## 1 · One story

Write down one person and one problem, in a sentence each. Then the path
through your app that solves it, in three screens or fewer. That's the
whole demo:

1. Who this is for, and what's annoying about their day. Ten seconds.
2. The click path, on the live app. This is most of it.
3. The moment it pays off: the thing they couldn't do before.
4. One line about what's underneath, if they're still standing there.

Start signed in, with data already on the screen. Never open on a login
form or an empty list. Nobody's first ten seconds should be watching you
type a password.

## 2 · Stage it

The data on the screen is part of the demo. `test test asdf` tells a
visitor nobody uses this. Seed it with things that look like a real
person's week: real company names, real dates, a few items in every
state your app has. If you have a seed script, that's where this lives.
If you don't, this is the week to write one.

Then make it repeatable, because you'll give this demo over and over, and
the last visitor changes what the next one sees. Decide how you get back
to the starting state in under ten seconds: a demo account you reset, a
seed command, or a second account that's always clean. Write that down.

Zoom the browser until someone standing three feet back can read it.
Turn off notifications. Close the other forty tabs.

## 3 · The address

The target is your demo address,
`https://<team>.c12.demos.cunytechprep.org`. The steps are in
[`demo-address.md`](../demo-address.md), and they take longer than you'd
think the first time, so don't leave them for the night before. If your
app is live there, put the address on your table as a QR code, and let
visitors try it on their own phones.

If you aren't deployed by demo day, you still demo. Run the app on a
laptop or in a Codespace, with the same seeded data, and say so plainly
if someone asks. A working app on localhost beats a broken one on the
internet.

## 4 · Everybody can give it

At a science fair you can't count on all of you being at the table at
once. People wander, visitors arrive in clumps, and somebody's always
getting water. So each of you gives the whole demo, alone, start to
finish, to a teammate holding a timer. Two minutes. If it runs long, cut
a screen. Don't talk faster.

When you're all there, split the work: one person drives, one person
talks to whoever's waiting, and the rest pull in people walking past.

## 5 · One thing each, underneath

Visitors who stay will ask what you built, and they mean you. Each of
you picks one thing you can explain in thirty seconds, with something to
point at. You've been collecting these since week 8:

- the sign-in you wired up, and what actually happens when you sign out
- the test you wrote, and the line you deleted to prove it could fail
- one request traced from a click to its query
- the deploy pipeline, and what stops a bad version from going live
- the component you made accessible, and how you checked

One each, and no two of you take the same one.

## 6 · Plan for it breaking

It's live, so something will go wrong at least once. Decide now what you
do, in order: the demo address, then the app's Azure address, then a
laptop running it locally with seeded data. Bring the laptop charged and
the charger anyway. If the room's wifi dies, whose phone is the hotspot?

One week-9 thing bites here: your app scales to zero. The first visitor
of the morning gets a ten-second cold start unless one of you loads the
app a few minutes before the doors open. Put that in the plan too.

## The PR

One PR adds `docs/demo.md` to your team repo:

- the person and the problem, a sentence each
- the click path, screen by screen
- how to reset to the starting state
- who explains what from section 5
- the fallback order from section 6, and who brings what
- each teammate's name next to the time of their solo run-through

Your reviewer is the teammate who timed you.

## Done means

`docs/demo.md` is merged. Every one of you has given the two-minute demo
alone, out loud, to another person. The app starts from seeded data and
gets back to it in seconds, and you know what you'll do when it breaks.

## What we didn't cover

Slides, a recorded video, and a pitch about the market. A science fair
doesn't need any of them. If someone wants to know where the product
goes next, that's a conversation, and you've had twelve weeks of
practice having it.

So, who is your demo about, and what's their problem? 🔰
