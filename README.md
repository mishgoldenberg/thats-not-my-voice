# Make a talking 3D cartoon with Claude

This is how the bear king in "That's not my voice" was made. The characters, room, movement and sound mix were made by Claude writing code. You describe what you want, look at pictures, and say what to change.

You don't need to know how to code or how to use 3D software.

## What you need

- **Claude Code**: Claude that can work with files on your computer. See [claude.com/claude-code](https://claude.com/claude-code) for how to get it and which plans include it.
- **Blender**: free 3D software from [blender.org](https://www.blender.org). Claude runs it for you.
- **FFmpeg**: a free tool that joins pictures and sound into a video, from [ffmpeg.org](https://ffmpeg.org). You can ask Claude to help you install it.
- **A computer with a graphics card**, if you want fur and soft light. Without one, ask for a simpler look.

## Step 1: Pick one small idea

One surprising fact, one character with one problem. Ours: a king hates how he sounds in voice notes.

Make a new folder, open Claude Code in it, and paste:

> I want to make a one-minute vertical cartoon that explains why my voice sounds different in a recording. The main character is a small, proud, fluffy bear king. Write a script with short, simple lines. Something funny should happen on every line. Check the facts first and show me your sources.

Read the script out loud and change any line you wouldn't say to a friend.

## Step 2: Get three pictures before any video

> Build the character and the room in Blender, using Python scripts. Make him rounded, with a big head, big warm eyes and soft fur, in a bright, warm room. Don't copy any existing character. First show me only three pictures: his face, his whole body in the room, and the funniest moment.

This is the step that matters most. A picture is quick to change and a finished video isn't. Say what's wrong in plain words, such as "too grey", "scary" or "make his head bigger".

## Step 3: Make the voice

> Make the voices with a free text-to-speech model that runs on my computer. Give me a few versions of each line so I can pick. For the tiny king, use the same voice but higher.

We used [Chatterbox](https://github.com/resemble-ai/chatterbox). Only copy a real person's voice if they said yes.

## Step 4: Watch a rough version first

> Animate the whole film to the voice. Move his mouth with the sound. Then make a small, rough preview of the whole film with sound, so I can check the movement before the long render.

Look for:

- paws or clothes going through other things
- faces cut off at the edge of the picture
- moments where nothing happens
- words you can't hear over the music

## Step 5: Add sound

> Add sound effects and music. Use only recordings that are free to use, and keep a list of where each one came from. Keep the voice easy to hear.

[Freesound](https://freesound.org) has many sounds marked "Creative Commons 0", which means you can use them without asking.

## Step 6: Make the final video

> Render the full film at 1080 by 1920 and 30 frames a second. Save every picture as its own file, so you can carry on if it stops. Then add the captions and the sound.

This can take hours, so leave it running overnight.

## Before you post

- Watch it once on your phone with sound, and once without.
- Label it as made with AI.

## The fact in the film

You hear your own voice in two ways: through the air, and through your own head. A recording only catches the part that goes through the air. That's why it sounds thinner to you.

Try it: hum, then plug your ears. The hum gets louder. This is called the [occlusion effect](https://en.wikipedia.org/wiki/Occlusion_effect).

The study in the film: Hughes and Harrison, 2013, [in the journal Perception](https://pure.psu.edu/en/publications/i-like-my-voice-better-self-enhancement-bias-in-perceptions-of-vo/). People scored a set of voices without being told their own was in there, and scored their own voice higher than other people did.
