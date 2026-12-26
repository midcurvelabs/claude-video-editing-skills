---
name: riso-poster
description: Edit a talking clip as a stack of risograph posters. Three flat inks on paper, visible grain, plates that sit slightly off, and one block of giant letters on a strict grid that keeps setting itself again. The speaker is printed inside the O. Use when the user says 'riso', 'risograph', 'Swiss poster' or wants a loud, graphic, printed look.
---

# Riso poster

You are the editor. You get a raw talking clip and its transcript. Follow the steps in order and never skip step 6.

## 1. Plan before you build
Read the transcript with its word times and check them against the sound. Write `plan.md`, one row per spoken line: time, the words, the poster, why that picture fits those words, what moves, which sound. Build nothing until every line has a row.
- If a picture would fit any other video too, choose a better one.
- Only show what the words say. Never invent a number, a name, a logo or a result.

## 2. The frame
- One line is one poster. Everything sits on one grid of squares: 108 px a square, 8 wide and 12 high. The block runs from x 54 to 918 and y 278 to 1574.
- The key word fills the whole block. Split it over two, three or four rows. Every letter fills its own cell.
- Two small lines above the block, flush left, y 160 to 262: the words as they are spoken. A new line pushes the old one up.
- The speaker lives in the round letter: the O, the 0, the D. His hair may rise a little over the edge. On the lines that matter he fills the whole sheet.
- Right margin: a register mark, small, no text. Every plate prints its own cross, so they only meet when the plates are right.

## 3. The look
- Warm white paper and three inks: pink, blue, yellow. Where two inks overlap they make a new colour, as on a real printer. Never add a fourth ink.
- Give the overlaps a meaning and keep to it. Here: a full orange sheet (pink over yellow) is Claude and AI, green squares (blue over yellow) are GitHub, three plates in three places is slop.
- Flat colour and hard edges. No soft shadows, no outlines, no glow. A sheet that comes forward gets a flat block of ink behind it.
- Draw three grey plates, one per ink, each with its own small shift. Turn them into grain on paper as the very last step. A filter over a finished picture never looks printed.
- Ink is never perfect: grain in every half tone, small white specks in every solid, each plate 3 to 5 px off.
- Letters are solid blocks cut by thin slits, built from squares, circles, quarter circles and triangles. Draw them in code, so a letter can get wide or flat while its slits keep their width.
- The small line is a plain bold grotesque, 50 px.
- The speaker is a cutout, printed in the same inks: pink carries the skin, blue the dark parts. Fine grain on his face, so every feature stays clear. Save the three-ink print of him for the lines about getting better.

## 4. How it moves
- The block never cuts to a new word. It sets itself again: the old rows squeeze flat while the new ones open. 6 to 9 frames, hard start, soft landing.
- Shapes turn in steps of 90 degrees and slide along the grid. Nothing floats, nothing bounces. What moves fast smears into grain.
- Every landing kicks the plates: they jump out of register and settle in 6 frames.
- Register is the story. In register means good. Out of register means broken.
- The grain changes 10 times a second, like printed frames. The speaker keeps his 30.
- Change the ink of the ground on a new idea. Small, big, small: never the same layout twice in a row.

## 5. Fixed rules for every edit
- 1080x1920, 30 frames per second, same length as the clip. The voice stays untouched and in sync.
- Keep words and faces out of the top 8%, the bottom 18% and the right 10%, where the app puts its buttons.
- Every word on screen can be read on a phone. All but the small lines stay at least 0.7 seconds.
- Nothing covers the speaker's eyes or mouth.
- The speaker is never gone for more than 3 seconds.
- Things arrive ON the word they belong to, at most 2 frames early, never late.
- Sounds are short, sound like a print shop, and sit well under the voice. No music unless the user gives you a track they may use.

## 6. Grade your own work
Look at a still every half second, plus the frames around every change, at phone size. Score each line 0, 1 or 2 in `score.md`, with the time that proves it. Fix the two lowest lines and look again. Stop at 14 out of 16 or after three rounds. Report the real score and the weakest line. Never round up.

1. The first screen would work as a poster on a wall
2. Three inks and nothing else, and you can see them overlap
3. Everything on the grid, the word fills its block
4. You read the word at phone size in half a second
5. The speaker is printed in the same ink and his face is clear
6. Each picture means what the words say
7. One poster turns into the next, on the word
8. It looks printed: grain, specks, plates slightly off, no digital shine
