---
title: 'Claude crashed my computer trying to play a video backwards'
description: 'It used 46 GB of RAM on a 74 MB climbing video. My Mac has 16.'
pubDate: 'Jan 01 2027 15:00'
imageHeadline: '46 GB of RAM, one 74 MB video'
imageTag: 'Postmortem'
imageExpression: 'facepalm'
heroImage: '../../assets/post-images/46-gb-of-ram-for-a-74-mb-video.png'
imageTheme: 'purple'
---

I have this climbing video where I walk backwards up to the wall, do the climb, and somebody else walks backwards through the frame. Play it in reverse and we're all walking normally, and I'm down climbing the whole thing. The caption is "when your knees are messed up so you down climb everything."

The joke is that there are dynos in it. You can't dyno in reverse.

So I asked Claude to reverse the video and put the caption on it. It's 42 seconds long and 74 MB.

A few minutes later my screen froze, and then my Mac logged me out. Every app I had open was gone.

I went back to Claude and told it, "You crashed my computer with your stupid half-baked reversal script." Then I pasted in the crash report.

It had used 46 GB of RAM. My Mac has 16.

## What it did

To play a video backwards, you need the last frame first, so you have to unpack the frames and hold them in memory. They're about 8 MB each, and this video has around 2,500 of them. That's 20 GB for a 74 MB file.

Claude knew that, so it split the video into chunks of 120 frames. Good idea. Then it wrote this:

```bash
ffmpeg -ss $START -i clip.mov -frames:v 120 -vf "reverse" chunk.mov
```

That doesn't mean "grab 120 frames and reverse them." It means "reverse everything from here to the end of the video, then give me 120 frames." So every chunk was loading almost the entire video.

And it ran three of them at the same time. They got to about 15 GB each before my Mac killed the process that draws the screen.

It wouldn't even have worked. Every chunk would have come out as the same last two seconds of the video.

## The fix

Put the limit before the reverse:

```bash
ffmpeg -ss $START -t $LENGTH -i clip.mov -vf "trim=end_frame=30,reverse" chunk.mov
```

The second time around, it did 30 frames at a time, one chunk at a time, with a script watching that would kill it if it went over 2.5 GB. The whole thing took less than two minutes and never used more than half a gig.

Same video, same laptop.

If you let an AI run stuff on your computer, put a memory limit on it. I got my video. It just had to take my whole computer down first.
