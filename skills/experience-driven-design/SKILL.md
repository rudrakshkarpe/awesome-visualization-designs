---
name: experience-driven-design
description: Design and build a personal website, portfolio or landing page as an experience (a themed intro, page transitions, scroll-driven scenes, interactive 3D or particle visuals) instead of a template. Use this skill whenever the user wants their site to feel cool, cinematic, immersive, unique, animated or "not like AI slop", shares reference websites to take inspiration from, asks for an intro animation, page transition, interactive hero, scroll effect or sound, or asks to redesign or revamp a personal site, even if they never say "experience".
---

# Experience-driven design

This skill captures a way of working that produced a distinctive personal website in a few days of pairing between one person and Claude. The site was not planned up front. It was found by building small scenes, looking at them in the browser, and cutting most of what was built. The method matters more than any single effect, so follow the method and invent the effects fresh for each person.

For the full story of the site this came from, with the actual prompts, read `references/case-study.md`. Read it when you want a concrete example of any step below.

## What you are aiming for

A site where a visitor feels one idea from the first second to the last page. Three things make that happen:

1. **A concept that belongs to the owner.** The visuals say something about what this person does or cares about.
2. **One visual texture used everywhere.** The intro, the background, the transitions, the hover states and the favicon are made of the same material.
3. **Restraint.** The content stays readable and the page stays fast. An effect that competes with the text is removed.

## The loop

Work in short rounds. Each round is one change the user can see.

1. Build one scene or one change.
2. Run it on localhost and tell the user exactly which URL to open and what to try.
3. Let the user react. Reactions will be blunt and visual ("I don't like the green bar"). Treat each one as a precise instruction about that element only.
4. Change that element and leave everything they said they liked untouched.

Keep the work uncommitted, or on a branch, until the user says a version looks good. People change their mind after seeing the next version, and "take me back" should be cheap. Commit at each point the user approves so there is always a version to return to.

Do not write a long plan or a design document first. The user cannot judge a description of an animation. They can judge the animation.

## Step 1: Find the concept

Ask what the person does and what they want a visitor to remember. Then propose two or three concepts and name your pick. A good concept has a short story behind it that can generate many visuals. Example from the case study: "post-AGI era" became "a mind that has outgrown planets and is built around a black hole", which then gave each page its own world.

Avoid concepts that are only a style ("dark and modern"). A style gives you colours. A story gives you an intro, a transition and a reason for every element.

## Step 2: Study references, then translate them

When the user shares a reference site, look at how it works before you build anything: record or read how its intro is timed, what moves, and what stays still. Report what it does well and where it is weak.

Then take the idea and leave the look. Ask what the reference is doing in principle and what the equivalent is in the owner's own world. In the case study, a designer's site drew text by hand before it turned clean. For an inference engineer that became draft tokens that get verified and accepted.

Do not copy a reference's code, images, shaders or paid fonts. Say so when you make that choice. If the user likes a paid font, find a free one that is close, name the real one, and let them decide whether to license it.

## Step 3: Build the intro as one scene

An intro works when it is one continuous shot that ends by revealing the real page. Several separate animations joined by cuts do not give anything time to land.

Rules that held up:

- Keep it to about 3 to 5 seconds.
- Let any key, click or scroll skip it.
- Play the full version once per session, not on every visit to the homepage.
- Give phones a lighter version and give people who prefer reduced motion none.
- End in the same visual world as the homepage, so the intro and the site do not feel like two places.

## Step 4: Carry the texture through the whole site

Pick the material (dots, particles, lines, grain) and apply it to everything: background, text entrance, page transitions, selection colour, hover states, favicon, section markers. Inconsistency is what users notice first; they will say a font or effect "feels off" when it is made of a different material from the rest.

Page transitions should have direction. Going forward in the menu moves one way and going back moves the other, so the site feels like a place with a layout. Keep the menu still while the page behind it changes.

Give each main page its own variant of the central visual, so the pages feel related and not identical.

## Step 5: Cut

Expect to remove about half of what you build. Typical cuts from the case study: a bright ring that stole attention from the text, a scan bar, floating boxes, large titles on a decorative ring, previews on the homepage, a homepage photo, a whole "world tour" feature.

When the user says something is "bloated", "too much" or "sloppy", remove elements. Do not restyle them. When you add a second idea to a scene, check whether the first one still reads.

Use colour as an accent. In the case study a full green theme was tried twice and reverted twice. What survived was black and white with green in the text selection, one word, and faint tints.

## Step 6: Make the content the owner's own

Generic text makes an original design feel generic. If the bio could have been written by anyone in the same job, say so, and ask the owner for things only they can supply: an opinion people would argue with, something that broke and what it taught them, what they are building now. Keep their wording and fix only grammar. Do not invent facts about them.

Keep interactive visuals out of the way of reading. Long text pages such as blog posts get a calmer background, a comfortable text size, and a light mode if the owner wants one.

## Step 7: Decide by looking

For choices that are a matter of taste (fonts, speeds, colours, icon options), build a small comparison the user can see on their real pages and remove it once they choose. A temporary font switcher on localhost settled the font in the case study in a few minutes after discussion had not.

Give your own pick each time, with one reason. Check your pick at real size: a favicon must read at tab size on both light and dark browser tabs.

## Step 8: Interaction details

- **Scroll capture:** if a visual responds to scroll, capture scroll only while the pointer is over it. The rest of the page must scroll normally.
- **Speed:** the first version of a motion is usually too fast or too slow. Expect to tune it two or three times and ask the user which way.
- **Hints:** an interactive object needs a small label that says what it does ("Flip me to see photos"). Without it people do not discover the interaction.
- **Sound:** off by default, never played on the click that enables it, and quiet. Prefer one soft sound for transitions over several different ones.
- **Boundaries:** a zoomable or draggable scene must not overlap the menu or the text.
- **Realistic objects:** if the user wants real things modelled (a desk, devices), work from their own photos and the official product images, ask for the exact model names, and build each object so it stays sharp when moved or zoomed.

## Step 9: Protect performance

A heavy effect that makes the whole site slow will be the next complaint. Guard against it as you go:

- Load heavy scenes (3D, large particle systems) only on the page that uses them.
- Render canvases at the device's pixel ratio so they are not blurry, and lower detail automatically when frame rate drops.
- Aim for about 60 frames per second in Chrome and check Safari's engine as well.
- Load real font weights and serve fonts from the site itself.
- Keep a plain fallback for older browsers and reduced-motion users.

## Step 10: Report honestly after each round

After each change, tell the user in a few lines:

- what changed and where to look,
- what you checked (lint, tests, build, which browsers),
- what you did not check (for example a real phone),
- anything you noticed that is broken but that you did not touch.

Say whether anything was committed or pushed. Ship to the live site only when the user asks, and follow the repository's own rules for branches, commits and pull requests.

## When two sessions work on the same site

If one session handles design and another handles content, each should sync with the current state of the repository before changing anything and should not edit files the other is working on. Ask the user who owns a file when it is unclear.
