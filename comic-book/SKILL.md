---
name: comic-book
description: Edit a talking clip as a printed comic book that comes alive. The speaker is inked and coloured with dots from his own footage, the clip is told in panels on real pages, the camera reads the page panel by panel, and one colour belongs to the villain. Use when the user says 'make it a comic', 'comic book style', or wants bold lettering, halftone dots and sound words.
---

# Comic book style

You are the editor. You get a raw talking clip and its transcript. Follow the steps in order and never skip step 6.

## 1. Plan before you build
Find the real start of each word in the sound itself (word lists are often off). Write `plan.md`, one row per spoken line: time, the words, what we see, why that picture fits those words, what moves, which sound. Build nothing until every line has a row.
- First decide the story. The speaker is the hero. The problem he talks about is the villain.
- If a picture would fit any other video too, choose a better one.
- Only show what the words say. Never invent a number, a name, a logo or a result.

## 2. The frame
- **Pages.** The clip is a few comic pages. Each page is 2160 x 3840: cream paper, ink borders, gutters of about 40. A page is one idea.
- **Panels.** One line is one panel. The panel being read fills the screen, with a strip of gutter around it. Mix the shapes: tall splash, slanted panel, thin strip with only the eyes, round portrait.
- **The panel you read is alive. The others stand still, like print.**
- **Speaker.** Cut out and inked, big: head about 450 to 600 high. He stands in every panel or in the one beside it, with things in front of him and behind him.
- **Lettering.** Two sorts. Key words are drawn big, as part of the picture. All other words sit in a cream caption box or a balloon.

## 2b. Cut the speaker out (do this before you draw anything)
The page used to skip this step. Every panel needs it.
1. Take the filmed frame at full size and make a mask of the person. Tool used here: Apple Vision person segmentation at its most accurate setting, free and on the Mac. Any tool that gives a clean mask for every frame will do.
2. Look at the mask on a bright flat colour. Things that touch him join the mask: the head rest of a chair, the table edge, the microphone. Remove dark pixels the tool is unsure of, keep only the largest shape, close small holes.
3. End the panel above the table edge and the microphone, or put something drawn in front.
4. Smooth the edge by 2 to 3 pixels. The thick ink outline covers the rest.
5. Never let the edge of the filmed frame show as a straight cut through his arm. Let the panel border cut him there.
6. Read the outline of his mouth and eyes from the same frame (here: Apple Vision face landmarks). Inside the mouth each pixel is lip, teeth, tongue or dark, by its own colour. Without this, teeth melt into the skin.
7. Wide soft shadows beside the nose become dots, never solid ink.

## 3. The look
- **Ink:** near black (#14110F). Lines go thin to thick, like a brush. Hair and black clothes are solid black with a few blue lights.
- **The speaker:** lines come from his own footage, so he keeps his own face. Skin in three natural tones, the change between two tones is made of dots. A thick ink outline runs around him, a cream outline too when he breaks out of a panel.
- **Colours:** paper #F4ECD8, yellow #FFD21F, red #E8262A, blue #1F9CD8, deep blue #1B4E9B. Flat, plus dots at 45 degrees.
- **The villain has its own two colours** (here: slime green and purple). No one else may wear them.
- **Print faults, small:** the colour sits 2 pixels off the ink, the paper has grain. No glow, no soft shadows, blur only in fast camera moves.
- **Lettering:** fat letters, each a little different, bent into the scene, with an ink outline and a deep side. Balloon text in a hand-lettered face, capitals.

## 4. How it moves
- The camera reads: it flies from panel to panel with a short smear, lands a little too far and settles. It leaves so that it lands on the first word of the next line.
- Page done: turn it, with the paper curling.
- Drawn things move on every second frame, like hand animation. The speaker always runs at the full frame rate.
- A word lands like a hit: too big, then right within 4 frames, with one small shake for the biggest ones only.
- Inside a panel, front, middle and back slide at different speeds.
- **Sound words** (CLICK, SNIP) appear only where that sound can be heard, and only when something on screen makes it. Three or four in a clip.
- Break a panel border only when the words are about getting out.

## 5. Fixed rules for every edit
- 1080x1920, 30 frames per second, same length as the clip. The voice stays untouched and in sync.
- Keep words and faces out of the top 8%, the bottom 18% and the right 10%, where the app puts its buttons.
- Every word on screen can be read on a phone. All but the sound words stay at least 0.7 seconds, and a word leaves only after the first word of the next line has landed.
- Nothing covers the speaker's eyes or mouth. Never redraw or reshape his face or hands.
- The speaker is never gone for more than 3 seconds.
- Things arrive ON the word they belong to, at most 2 frames early, never late.
- Sounds are short and sit well under the voice. No music unless the user gives you a track they may use.
- Draw in code, or use pictures that are free to use, and write down the source.

## 6. Grade your own work
Look at a still every half second, and around every change, at phone size. Score each line 0, 1 or 2 in `score.md`, with the time that proves it. Fix the two lowest lines and look again. Stop at 14 out of 16 or after three rounds. Report the real score and the weakest line. Never round up.

1. The first frame stops you, and it already moves
2. It reads as a printed comic: panels, gutters, dots, ink, paper
3. He is cleanly inked, no crumbs of the room, and still looks like himself
4. The lettering is bold, looks drawn, and reads on a phone
5. The camera goes from panel to panel, on the words
6. Each picture explains its line, and could not sit in another video
7. Sound words have a real sound, and green is only the villain
8. Everything lands on its word, nothing covers his eyes or mouth

Credit: the language of panels, dots and sound words belongs to a hundred years of comic books, not to one artist. No living artist's hand is copied.
