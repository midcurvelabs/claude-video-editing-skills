---
name: terminal-build
description: Edit a talking clip as if Claude Code builds it in a terminal, with pictures made of characters and a speaker who turns from characters into real footage. Use for 'terminal style', 'ASCII edit' or a video that looks typed.
---

# Terminal build

You get a raw talking clip and its transcript. Never skip step 6.

The idea: what the speaker says is the prompt, what you see is the answer. Everything is made of characters. Only the speaker can be real.

## 1. Plan before you build
Read the transcript with its word times. Write `plan.md`, one row per spoken line: time, words, picture, why it fits those words, what moves, sound. Build nothing until every line has a row.
- If a picture would fit any other video too, choose a better one.
- Never invent a number, a name, a logo or a result. No fake output: no green ticks, no "done", no scores, no error messages. Work in progress is fine.

## 2. The frame
- **One grid.** A cell is 10 x 20 pixels, so the screen is 108 by 96 cells. Other fixed sizes: 12, 15, 20, 24, 30, 40 or 60 wide, always twice as high.
- **The prompt line:** a thin box on the speaker's chest, x 50 to 990, y 1430 to 1530. In it a `>` and the spoken words, typed letter by letter while they are said, about 50 px, at most 28 characters. The box never moves.
- **The status line** under it, about 40 px: one orange word (Looking…) and, in grey, the name of the function that draws this picture, like `donuts()`. Let the code fill in that name itself, so it is always true.
- **One picture per line,** above the speaker or behind his head.
- **The speaker:** cut out, in front of the picture. Face, hair, neck and hands are the real footage. His shirt is made of the code that draws this edit, one line further on every spoken word. At the outside he falls apart into characters, never a hard edge.
- At least a third of the screen stays black.

## 3. The look
- Ground: warm black (#0B0A09). Type: JetBrains Mono.
- **A colour is a voice.** Cream (#EFE8DC) is what the speaker says and what is normal. Orange (#E07B53) is Claude at work, and nothing else. Green (#86B83A) is the thing that is wrong. Real colours belong to the speaker only.
- **One orange cursor in the whole edit.** It types, draws the picture, becomes a playhead, goes from box to box.
- Use pictures a terminal really has: split panes, a branch graph, a spinner, a player bar, the spinning donut, the cow that says what you type.
- Pick every character by its shape, not only by how bright it is. A slanted edge gets a slash, a flat edge gets a dash. Lines and blocks must join without gaps. One cell holds one character: where two things meet, one gives way.
- A face made of characters keeps its eyes, brows and mouth. Follow what is darker than the skin around it.
- Large words are built out of blocks, behind the speaker's head. Only for a word that is a picture itself.

## 4. How it moves
- A character stays until another one fits clearly better, in slop too. If still places flicker, it is wrong.
- Nothing glides and nothing fades. Things are typed, wiped, or jump a whole cell. The speaker's own video keeps moving normally.
- **The camera is the font size.** It jumps in a few quick steps on a word.
- **The resolve.** The speaker goes from large rough characters to fine ones to real footage, cell by cell, starting at the face. Do it on the word that means it, and let him fall back into characters once. When he is the one to look at, his face is real.
- **Slop has weight.** Characters let go, run down, hang in drips and flow around the speaker.
- One scene grows out of the last one: a pane opens, a branch pulls back.

## 5. Fixed rules for every edit
- 1080x1920, 30 frames per second, same length as the clip. The voice stays untouched and in sync.
- Keep words and faces out of the top 8%, the bottom 18% and the right 10%, where the app puts its buttons.
- Every word can be read on a phone. All but the typed line stay at least 0.7 seconds. Small characters are texture, never something to read.
- Nothing covers the speaker's eyes or mouth.
- The speaker is never gone for more than 3 seconds.
- Things arrive ON the word they belong to, at most 2 frames early, never late.
- Sounds are short and well under the voice: a key for every typed letter, a low hit for every jump. No music unless the user gives a track.

## 6. Grade your own work
Look at a still every half second, plus the frames around every change, at phone size. Score each line 0, 1 or 2 in `score.md`, with the time that proves it. Fix the lowest line and look again. Stop at 14 out of 16 or after three rounds. Report the real score and the weakest line.

1. The first frame would stop you as a still picture
2. Everything around the speaker is made of characters on one grid
3. His face is real when you look at him, with no halo and no hard cut
4. The line types along with his voice
5. Each picture explains its line and belongs in a terminal
6. The resolve lands on the word that means it
7. It moves in jumps, and each scene grows out of the last one
8. Readable on a phone, and nothing on screen claims a result
