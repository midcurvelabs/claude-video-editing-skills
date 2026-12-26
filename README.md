# 8 video editing skills for Claude Code

I gave Claude the same 19-second talking clip three times. Each time I gave it a different page of editing instructions. Those three edits became **I Taught Claude the 3 Most Addictive Editing Styles**. I also made five bonus edits with the same clip. All eight skills are here.

## The original three

| Try this | What you get |
| --- | --- |
| [1. Kallaway style](kallaway-style/SKILL.md) | A short headline, a moving diagram and the speaker popping out of the camera box. This version includes the framing fix I made after measuring 15 reels. |
| [2. Statue edit](statue-edit/SKILL.md) | One big red word behind a black-and-white figure. The word lands as you say it. |
| [3. Paper documentary](paper-documentary/SKILL.md) | Torn headlines, cut-out photos and marker strokes. The collage moves at 12 fps while your footage plays at 30. |

## Five bonus styles

| Try this | What you get |
| --- | --- |
| [4. Terminal](terminal-build/SKILL.md) | The speaker resolves from text into footage while the shirt turns into code. |
| [5. Blueprint](blueprint/SKILL.md) | One camera travels across a technical drawing. Spoken words become measurements. |
| [6. Comic book](comic-book/SKILL.md) | The camera jumps from panel to panel. Only the panel you’re reading moves. |
| [7. Risograph](riso-poster/SKILL.md) | Three inks overlap to form a moving poster, with the speaker inside the lettering. |
| [8. 3D world](depth-world/SKILL.md) | The camera moves through a miniature set with the speaker and the words inside it. |

## Try one on your own clip

1. [Download all eight skills as a ZIP](https://github.com/midcurvelabs/claude-video-editing-skills/archive/refs/heads/main.zip) and unzip it.
2. On a Mac, run `mkdir -p ~/.claude/skills` in Terminal. In Finder press **Command + Shift + G** and enter `~/.claude/skills`. Copy the style folders you want from inside the unzipped folder into that directory. Keep each `SKILL.md` inside its own folder. If you already have a folder with the same name, back it up first.
3. Put a copy of a short talking clip in a fresh project folder as `clip.mp4`. Add a transcript with word-level timestamps as `transcript.json`. If you only have the clip, ask Claude Code to generate the word timings first using a local transcription tool.
4. Open Claude Code in the project folder. Try one of these prompts.

```text
/kallaway-style Edit clip.mp4 using transcript.json. Save the result as kallaway.mp4. Keep the original untouched.
```

```text
/statue-edit Edit clip.mp4 using transcript.json. Save the result as statue.mp4. Keep the original untouched.
```

```text
/paper-documentary Edit clip.mp4 using transcript.json. Save the result as paper.mp4. Keep the original untouched.
```

For the bonus edits, replace the slash command with `/terminal-build`, `/blueprint`, `/comic-book`, `/riso-poster` or `/depth-world` and give each export a different filename.

For a fair comparison, use a separate project folder and a fresh session for each style. That also keeps each edit’s `plan.md` and `score.md` separate.

## What you need

Each skill is a plain Markdown brief for Claude Code. It describes the layout, timing, motion and review process for a vertical 1080 × 1920 edit. Claude still needs tools to transcribe, composite and render video, plus access to any fonts and images it uses. This download contains the instructions only. Your result will depend on the clip, tools and assets available.

If you’re unsure what’s installed, try this prompt.

```text
Check which local tools you can use for word timestamps, speaker cutouts, motion graphics and rendering. Tell me what's missing before you start. Ask before installing anything, using a paid service or uploading my footage.
```

When you review the first pass, look at the frame where you lean closest to the camera. That’s where I caught the framing problem. If you keep giving the same feedback, add that rule to your copy of the skill.

[Claude Code’s guide to skills](https://code.claude.com/docs/en/skills) covers other installation options.

## Credits

Kallaway popularized the first look. [Joseph’s breakdown](https://www.youtube.com/watch?v=TxiP5B4TzTU) helped me map the layout and pacing. [Jad M.H’s experiment](https://www.youtube.com/watch?v=oEu-pVEZcX4) inspired the test. These are my own instructions. None of those creators made or endorsed them.

Rik Eerdekens · RikGPT
