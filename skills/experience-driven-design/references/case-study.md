# Design inspiration: rudrakshkarpe.com

How the current site design came together over four days of Claude Code sessions, 24 to 27 December 2026. The prompts are quoted from the session history, with typos tidied and long ones trimmed.

## Where the ideas came from

| Reference | What was taken from it |
|---|---|
| [Kimi K3.1 Pro launch page](https://www.kimi.ai/blog/kimi-k3-1-pro) | An intro that plays as one continuous scene, and full-screen page transitions |
| [himanshusangshetti.com](https://himanshusangshetti.com/) | Text that arrives in stages, a scroll-driven layout, and the GitHub activity graph |
| moonshot.ai | The dark, black-and-white, "classy" mood that replaced the green galaxy |
| [Baseten Labs articles](https://labs.baseten.co/articles/running-multi-lora-rl-inference-at-scale) | The font, the article outline on the side, and the reading layout for blog posts |
| My own desk (iPhone photos) | The interactive 3D `/desk` page |

The rule throughout was to borrow the idea and not the look. One prompt says it directly: "take some more references / inspiration from this without copying its original style".

## The prompts

**1. Starting point: the landing intro**

> I want to make some quick changes into the intro when someone lands on the website, the inference workflow that we have currently, "Who is Rudraksh?" Take some animated references from Kimi [...] help me ideate a bit on how we can make these more cool?

**2. Page transitions**

> I also want a very good screen-changing effect, for example if I click on blogs or projects or photos. I want a full universal changing experience, you can find that in the Kimi website.

**3. From green galaxy to black and white**

> I like the transition part but the overall green galaxy theme moving around, I am not liking. Can't we keep something better, more darker, with the black and white theme? Which has more realistic views and looks classy.

**4. The brief that set the theme**

> We should build a post-AGI era design or something like this. Think super creatively here.

**5. Less is more**

> The overall globe design is quite impressive. I think we should remove the strong white Saturn-like structure, just keep that faded globe.

> Honestly this looks great, but additional big talk titles over the ring isn't something great. It should be minimalistic. This looks too much bloated right now.

**6. The intro questions**

> First "Who is Rudraksh?" should appear, and then in random places there should be these questions. We want to have tons of questions so that the screen should be full of them.

**7. The bio**

> Currently it just simply feels like AI slop honestly, and space on the left side is purely black and underutilized.

> Write it like a mature guy who thinks in very long-term things: inference, RL, and all sorts of stuff which powers the era.

**8. The ring as navigation**

> I want you to put another ring on the right side which is sort of a half circle, and onto that ring I want you to put the navigation bar items that we have. Those will come forward as someone scrolls through the ring.

**9. Bringing a little green back**

> Right now, it is completely black and white. I want to add a little shade of green into this, not like what we had earlier. Just a little shade of green so that it should look more aesthetic.

**10. Transitions with memory**

> If I went from About to Talks, and then I'm coming from Talks to About, it should not come from left to right. It should come from right to left. It should feel like a very seamless experience.

**11. Fonts and the reading experience**

> Look at how Baseten put the outline over the side, how they have kept structure around the diagrams, and the font size for the blog. I want to build that experience for my blogs as well.

**12. The desk**

> I want the desk to be as realistic as possible. The details should be super original, fine-grained: keyboard, camera, even the MacBook grills, the souvenirs, everything should be very detailed. Ask me whatever you need to make it super realistic.

## The thought process

- **One scene, not seven.** The old intro was seven separate diagrams in about 5 seconds. Kimi's intro works because it is one continuous shot, so the intro became a single scene that ends by revealing the real page.
- **Translate the reference into my own field.** Himanshu's site sketches text by hand before it turns clean. The first version of that idea here was speculative decoding: draft tokens, a verify sweep, then the accepted text. The handwriting and paint stayed his.
- **A story behind the visuals.** "Post-AGI" became a concrete idea: a mind that has outgrown planets and is built around a black hole. Each page got its own world (archive layers for writing, orbiting rings for talks, a camera iris for photos).
- **Cut whatever steals attention.** The bright Saturn-like disk, the green scan bar, the floating boxes, the talk titles on the ring and the "look inside" previews were all built, tried and removed.
- **One texture everywhere.** The dotted, particle look is used for the globe, the intro, the text gathering on scroll, the page transitions and the favicon (a dotted R with one green dot).
- **Green as an accent only.** Full green was tried twice and rolled back both times ("these designs and lots of greenery isn't that great, take me back"). It survives in the text selection, the word "Inference" and faint tints in diagrams.
- **Write what only I could write.** The first bio read like any AI engineer's. It was rewritten in my own words, the company name moved to the experience section, and the long-view line on inference, RL and compute was added.
- **Choose fonts by looking, not guessing.** A temporary switcher on localhost compared Inter, Geist, IBM Plex and a Baseten-like pair on real pages. The Baseten-like pair won: Instrument Sans with Chivo Mono. Baseten's actual font, FT Aktual, is paid, so it was not copied.
- **Real objects for the desk.** The desk was rebuilt from photos of the actual setup: MacBook, Keychron keyboard, MX Master 3, Fujifilm X-M5, LG monitor, Sony XM4, lamp and standing desk. Each object does something, for example the camera flips to open Photos.

## How it evolved

| Date | What happened |
|---|---|
| 24 Dec | Studied the Kimi page and prototyped a new intro on localhost |
| 25 Dec | Green galaxy, then black-and-white "post-AGI" worlds; question-cloud intro; new bio; GitHub graph; ring navigation; subtle green; dotted R favicon; first merge to the live site |
| 26 Dec | Sidebar menu; talks page on a globe and flat map; experience section; transition sound; Baseten-style fonts and blog layout; desk page started |
| 27 Dec | Desk page polished object by object and shipped to the live site |

Experiments that were tried and dropped: a "world tour" intro, a photo on the homepage, a dedicated experience page, a left-aligned menu, and the site-wide light mode (light mode now exists only on blog posts, toggled with L and D).
