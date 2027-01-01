---
title: 'An AI agent used 46 GB of RAM to edit a 74 MB video'
description: 'A 42-second climbing clip, one misplaced ffmpeg limit, and a 16 GB Mac that froze until macOS killed the process drawing the screen.'
pubDate: 'Jan 01 2027 15:00'
imageHeadline: '46 GB of RAM, one 74 MB video'
imageTag: 'Postmortem'
imageExpression: 'facepalm'
heroImage: '../../assets/post-images/46-gb-of-ram-for-a-74-mb-video.png'
imageTheme: 'purple'
---

I asked Claude to play a climbing clip in reverse and put a caption on it. The clip is 42 seconds long and 74 MB. My Mac has 16 GB of RAM.

Seventy-nine seconds after the reversing step started, three `ffmpeg` processes were using 46 GB between them. The screen froze, and macOS killed WindowServer, the process that draws everything on it. I was logged out and my apps were gone.

## Why a small video gets big

A 74 MB video is compressed. To play it backwards, `ffmpeg` has to decode the frames and hold them in memory, because the last one has to come out first.

One decoded frame here is about 8.3 MB: 1920 x 1080 pixels at 4 bytes each. The working copy had 2,494 frames, so the whole clip is about 20.7 GB uncompressed.

Claude's script accounted for this. It split the clip into 120-frame chunks, which should have needed about 1 GB each, and ran three at a time.

## The bug

Here is the command for each chunk, simplified:

```bash
ffmpeg -ss $START -i clip.mov -frames:v 120 -vf "reverse" chunk.mov
```

It reads like "take 120 frames and reverse them." But `-frames:v 120` sits after the input, so it limits the **output**. The `reverse` filter can't output anything until it has read all of its input, and nothing limited the input. Each process started loading everything from its starting point to the end of the clip.

The first three chunks start near the beginning, so each one was loading nearly the whole video. They had reached about 15 GB apiece when the system took its snapshot.

It would also have produced the wrong video. Each chunk would have held the last 120 frames of the clip, not its own 120.

## Checking it at a safe size

I had the explanation tested on a tiny 640 x 360 clip, asking for 120 reversed frames each time:

| Input length | `reverse` | `trim`, then `reverse` |
| --- | --- | --- |
| 5 seconds | 149 MB | 77 MB |
| 20 seconds | 501 MB | 77 MB |

Without the trim, memory grows with the clip. With it, memory stays flat.

## The fix

```bash
ffmpeg -ss $START -t $LENGTH -i clip.mov -vf "trim=end_frame=30,reverse" chunk.mov
```

Three things changed:

- **The limit moved to the input.** `-t` comes before `-i`, and `trim` runs before `reverse`.
- **Chunks run one at a time,** at 30 frames each.
- **A small watchdog wraps every command.** It kills the job if it passes 2.5 GB, or if the system's free memory drops below 30 percent.

The full edit then finished in under two minutes and peaked at 477 MB.

## How it took down the screen

The crash report shows WindowServer's main thread waiting on a kernel lock. The lock was held by a low-priority background process, and about 200 other processes were waiting on the same lock. After 40 seconds without a response, the watchdog ended WindowServer. The Mac itself never rebooted.

## What I can't prove

- The report shows the memory use and the stuck lock. That the first caused the second is my reading of it, though the timing fits and macOS logged a low-memory event naming `ffmpeg` as the largest process.
- Most of that 46 GB was compressed or swapped out, since it can't fit in 16 GB of physical memory.
- This is one incident on one machine.

## What I'd take from it

The script looked careful. It had chunks, and the chunk size was sensible. The limit was just in the wrong place, and nothing outside the script was checking.

I won't catch every misplaced flag by reading commands. A memory cap doesn't need to understand the command to stop it, so that's what I want around anything an agent runs on my machine.

The video, by the way, is a joke about down climbing everything because your knees are messed up. It came out fine.
