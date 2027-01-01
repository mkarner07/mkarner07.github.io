# CES post: outline for a 1-hour draft

- **Length:** 600 to 750 words. That's enough.
- **Filter for everything:** *Would this survive contact with a real organization?*
- **Works offline.**

## Timeline

| When | What |
| --- | --- |
| Wed to Fri, each evening | 3 lines of notes (2 minutes, see below) |
| Sat/Sun, flight | Rough draft, 1 hour |
| Sun, train home | Sharpen with AI, check facts, add photos, 1 hour |
| Sun evening | Publish on the blog |
| Mon morning | LinkedIn post |

If Sunday evening doesn't work out, publish both on Monday. I wouldn't wait longer than Tuesday.

## Each evening: 3 lines

1. **One moment:** what did I see, hear or touch?
2. **One sentence** somebody said (who, where)
3. **Real or demo?** How could I tell?

Plus one photo per day that not everybody else has.

A question for every booth: *"Who is running this in production today?"*

---

## The outline

Title: **Three Days at CES 2027: What Stayed With Me**

### 1. Opening (60 words, write it last)
One moment. No "CES is the world's largest tech show".
> The first thing I noticed was ...

### 2. Why I went (60 words)
> I had wanted to go to CES for years. This year it worked out. I went mostly out of curiosity and with one question in mind: would this survive contact with a real organization?

### 3. Three things that stuck (350 words, write this first)
For each one, three short answers:
- What did I see?
- Why did it stick?
- What would have to be true for it to work in a factory or an IT department?

Pick three from different corners: AI and computing, robotics and manufacturing, maker and 3D printing, security.

**1. ...**
> ...

**2. ...**
> ...

**3. ...**
> ...

### 4. Demo or real? (table, 3 rows)

| What I saw | Ready today? | What's missing |
| --- | --- | --- |
| ... | Yes / Almost / Demo | ... |

### 5. What surprised me (60 words)
One thing nobody talked about, or one honest disappointment.
> What surprised me most was ...

### 6. What I take home (80 words)
> At work, I want to try ...
> At home, I want to try ...
> And one thing I will happily ignore: ...

### 7. Closing question
> Which technology do you hear about constantly, but have never seen working in a real company?

---

## The hour on the plane

| Minutes | Step |
| --- | --- |
| 0 to 10 | Read notes, pick the three things |
| 10 to 35 | Section 3, without correcting anything |
| 35 to 45 | Table (4) |
| 45 to 55 | Sections 5 and 6 |
| 55 to 60 | Opening |

Stuck on something? Write `TODO` and move on. Short on time? Drop section 5.

---

## The hour on the train

Paste this together with your draft:

```
This is a rough draft for my blog (matthiaskarner.com).
Keep my voice: casual, first person, short sentences, honest. Subtle edits only, no rewrite and no added flourish.
1. Tell me first what is unclear, weak or too long.
2. Then give me the corrected version.
3. List every product name, company name and number I should verify.
4. Don't add facts or experiences I didn't write.
Then write a LinkedIn post: a short personal moment, one insight, a closing question and 3 to 5 hashtags.
```

Before publishing:
- [ ] Product names and numbers checked
- [ ] No internal projects, suppliers or buying intentions recognizable
- [ ] Nothing from confidential conversations, people in photos are fine with it
- [ ] `date` in the front matter set to the actual day

## LinkedIn skeleton

> [The one moment from the opening, 2 sentences.]
>
> I spent three days at CES and asked the same question at almost every booth: who is running this in production today?
>
> [The most surprising answer.]
>
> I wrote down what stuck with me and what I'd call a demo: [link]
>
> What have you seen lately that actually works outside of a demo?

Only keep the second paragraph if you really did ask that.

## Front matter

```yaml
---
title: "Three Days at CES 2027: What Stayed With Me"
description: "TODO: first two sentences of the post"
date: 2027-01-10
excerpt_separator: "<!--more-->"
categories:
  - Tools in the Real World
tags:
  - Tools in the Real World
  - Tech
  - AI
  - Digitalization
  - My Journey

---
```
