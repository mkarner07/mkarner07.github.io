---
title: "Algorithms to Live By: What I Take From It"
description: "I did my PhD on production sequencing, so I have spent a lot of time with algorithms. Algorithms to Live By applies them to everyday decisions. What I took from it is mostly about doing less: answering slower, stopping earlier and accepting good enough."
date: 2027-01-07
excerpt_separator: "<!--more-->"
categories:
  - Personal Operating Systems
tags:
  - Personal Operating Systems
  - Book
  - Decision Making
  - Productivity
  - Methods

---

I did my PhD on production sequencing. In short: in which order should jobs run through a machine so that as little time as possible is wasted? So I have spent a lot of time with algorithms. I just never thought of applying them to my inbox.

*Algorithms to Live By* by Brian Christian and Tom Griffiths does that. The authors take problems computer science has worked on for decades (when to stop searching, what to keep, what to do first) and show that we face the same ones every day.
<!--more-->

| ![image](/assets/images/resource-database-algorithm-unsplash.jpg) |
|:--:|
| *Photo by Resource Database on Unsplash* |

I expected a book about optimizing everything. What I took from it is mostly about doing less: answering slower, stopping earlier and accepting good enough.

I made 60 highlights while reading. Four chapters spoke to me the most: scheduling, predicting, overfitting and relaxation. So this isn't a full summary. It's the part that stuck.

## The short version

| Situation | Rule of thumb |
| --- | --- |
| Searching and choosing | Look at the first 37 % without choosing, then take the first one that beats them all |
| New vs. proven | Explore early, use what works later |
| Keeping things in order | Only sort what you search often |
| Order of tasks | Shortest first, if others are waiting for you |
| Being reachable | Decide how fast you need to be and don't be faster |
| Predicting with little data | (Successes + 1) / (attempts + 2) |
| Unsolvable problems | Solve an easier version first |
| People who keep cancelling | Double the time between attempts |

## Decide how slow you are allowed to be

If I could keep only one idea from the book, it would be this one.

An operating system has to balance two things: responsiveness (how fast it reacts) and throughput (how much it gets done). You can't maximize both. Every switch between tasks costs something. If a computer switches too often, it ends up busy with nothing but switching. This is called **thrashing** and the nasty part is that performance doesn't decline slowly. It collapses.

I have 30-40 meetings a week and a Teams window that never stops blinking. I know what thrashing feels like. Lots of coordination, little output.

The authors' advice: "Decide how responsive you need to be". And then don't be any faster than that.

I like this because it turns a vague wish (fewer interruptions) into a number. So here is mine: **TODO: your number, e.g. emails twice a day, Teams within two hours, real emergencies by phone.** The time in between belongs to focused work. It also forces me to say no more often, because a fixed limit makes it visible when there is no capacity left.

And inside the reply window, a second rule helps: **shortest task first**. Say you have a four-hour report and a five-minute question on your desk. If the report goes first, the person with the question waits more than four hours. If the question goes first, the report is five minutes late.

There is a catch though. Shortest-first is good for the people waiting for you. It says nothing about what is important. If you work like that all day, the strategy paper never gets written. I wrote about that problem in my post on [Deep Work](https://matthiaskarner.com/2026/09/Deep-Work/). That's why I would only use the rule inside the window.

## KPIs and the overfitting problem

Anyone who has trained a machine learning model knows overfitting: the model fits the training data perfectly and fails on everything new. It has learned the noise as well.

The book applies this to people. How do you tell a real top performer from somebody who has simply optimized for the KPI? Or for what the boss notices?

From the numbers alone, you can't.

That one made me think, because we do this in organizations all the time. We pick something measurable as a stand-in for something important. Then we manage the stand-in. Tickets closed instead of problems solved. Users trained instead of users who actually work with the tool.

In machine learning the answer is cross-validation: test the model on data it hasn't seen. In a company this could simply mean checking a good KPI against something that isn't on the dashboard. Are tickets closed faster? Fine. Then ask three users if their problem is gone.

The second answer is to keep it simple. The more uncertain things are, and the further apart "measurable" and "important" are, the fewer criteria you should use and the earlier you should stop analyzing. More thinking can make a decision worse. As somebody with a PhD, I needed to read that twice.

## Solve an easier problem first

Sequencing problems have an unpleasant property: with every additional job, the number of possible orders explodes. Ten jobs already give you more than 3.6 million. At some point, nobody calculates the perfect plan anymore. You look for a good one.

One way to get there is **relaxation**. You drop a constraint, solve the easier problem and then carry the result back to reality.

We know this from everyday questions. *What would you do if you couldn't fail? What would we do if budget didn't matter?* They can sound like workshop small talk. But they have a proper function: they show you what the ideal looks like and which constraint is really holding you back. Sometimes it isn't the budget at all.

The important part is the way back. Without it, you only had a nice workshop.

(If you want to see good enough beat perfect, try my [Sequence Playground](https://matthiaskarner.com/sequence-playground/). It compares simple rules with simulated annealing, an algorithm that also gets a few pages in the book.)

## Predicting with almost no data

Two small rules I didn't know in this form:

- **Few observations**: add one to the successes and two to the attempts. A new supplier delivered on time three out of three times? Your estimate shouldn't be 100 %, but 4/5, so 80 %. Good, but not proven yet.
- **No prior knowledge at all**: assume that something will last about as long as it already has. The Excel file that has been running a critical process for eight years? Plan for another eight. (Everyone in IT knows this file.)

Neither is precise. But both are better than a gut feeling that takes three good deliveries as proof.

## Two ideas for dealing with people

**Exponential backoff.** When a network connection fails, the computer tries again, but waits longer each time. The authors use the same idea for people who keep cancelling. Try again after one week, then two, then four, then eight. You invest less and less, but you never have to formally give up on someone. In the margin I only wrote "very interesting idea". I want to try it with meetings that get moved again and again.

**Computational kindness.** "I'm flexible, whatever suits you" sounds polite. But it hands the work to the other person. Now they have to find a slot and guess what you would actually prefer. "Tuesday at 10 or Thursday at 2, I'd prefer Tuesday" is kinder.

An easy one to start with tomorrow.

## Where I'd be careful

The most famous rule in the book is the **37 % rule**. Look at the first 37 % of your options without choosing any, then take the first one that is better than everything before.

It's elegant. But it assumes that you know roughly how many options there are, that you can't go back to an earlier one and that only the very best counts. Hiring or choosing a supplier rarely works like that. I can usually call the second candidate again. And even under perfect conditions, the rule misses the best option 63 % of the time.

So I don't take the number literally. What I do take from it: use the first few options to calibrate and don't decide too early. According to the studies in the book, most people stop searching too soon.

## What I actually took away

That 63 % leads to the idea I find most useful as a leader. You can do everything right and still get a bad result. Computer scientists therefore separate the process from the outcome.

We rarely do that at work. A project goes well, so the decision must have been good. A project fails, so somebody must have made a mistake. Sometimes that's true. Sometimes it was just luck, in both directions.

So for 2027 I'm taking three things with me:

1. A fixed response time and no guilty conscience about it.
2. One question for every KPI: what would this look like if somebody only optimized the number?
3. Judging decisions (mine and those of my team) by how they were made and not only by how they turned out.

The third one will be the hardest.

Next up is the psychology side of the same topic: *Decisive* by Chip and Dan Heath, which is on my [list for 2027](https://matthiaskarner.com/2026/12/My-top-7-books-for-2027/).

---

How fast do you answer your emails? And did you ever decide that, or did it just happen?
