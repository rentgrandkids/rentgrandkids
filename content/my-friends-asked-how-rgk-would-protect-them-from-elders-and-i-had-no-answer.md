---
schemaId: urn:gala:schema:content-frontmatter:2.0.0
schemaVersion: '2.0.0'
id: 01a1e30f-9432-72f8-8983-d2f3d119a07e
kind: article
title: My friends asked how rgk would protect them from elders, and I had no answer
description: "At my school lunch table in fall 2026, I showed my friends rgk. Their first question: who protects us from the elders? I had no answer."
language: en-US
authors:
  - 01a1af13-cb0f-7330-a30c-d5a600066dc6
tags: []
status: published
createdAt: '2026-11-16T06:33:31.442Z'
publishedAt: '2026-12-20T21:10:15.691Z'
slug: my-friends-asked-how-rgk-would-protect-them-from-elders-and-i-had-no-answer
redirects: []
extensions: {}
---
> **TL;DR:** At lunch in fall 2026, I showed my friends rgk, the site I built for students and seniors. They asked how they'd be protected from "dangerous" elders and how elders get vetted. Students were verified by their school, but I'd never thought to vet elders, because I assumed they were safe. I didn't run background checks on them. Now I think any platform that pairs minors with adults needs to vet both sides, even if it slows growth: plan for the worst case first.

## A question at the lunch table

It was fall 2026. I was at my lunch table at school, and I'd just introduced my friends to rgk (rentgrandkids.org), the site from my first post where students give seniors a hand with tasks. They went through the website. Then they came back to me with questions, and they weren't about features.

They wanted to know how they'd be protected, physically and mentally, from "dangerous" elders, and how those elders would be vetted.

If you're a student building a platform that pairs kids with seniors, this is the question that caught me out. My instinct was to verify the kids and trust the adults. I now think the adult side needs vetting too. This is a lesson for builders like you, not a safety guide for parents.

## What I told them

I told them the students would be verified by their school. That part I had covered.

I hadn't thought about vetting the elders. In my head they were always "safe," calm people, so the site had no way to vet them. Only a handful of students and elders had signed up as of fall 2026, when I'm writing this. But my friends are who rgk is for, and they found the gap in one lunch.

## The assumption I didn't know I had

I believed elders were "safe" and not a threat. It's an easy assumption to make when you're excited about an idea, and I suspect many first-time builders make it too. I never decided that; it was my default.

So I built for the version of the story where everything goes right. Developers call that the "happy path." My friends were asking about the other version.

## What I actually got wrong

After lunch I reached for patches instead of vetting. I jotted down three ideas, and some are now live on rgk, though none of them is vetting: students never go to elders' homes, and every task happens in a public place; warning messages inside the platform for both elders and students; and AI that reviews the tasks elders request for safety concerns.

Those ideas help, but they don't fix the main mistake. I didn't run background checks on the elders, and I didn't look into the neighborhoods they live in.

The two sources I looked at both put screening the adults front and center: a CDC-backed report and one Big Brothers Big Sisters chapter. Two sources aren't a full survey, but they shaped my view. A 2007 CDC report by Janet Saul and Natalie Audage, [summarized by the Office of Justice Programs](https://www.ojp.gov/ncjrs/virtual-library/abstracts/preventing-child-sexual-abuse-within-youth-serving-organizations), lists screening employees and volunteers as one of six key components for preventing child sexual abuse in youth-serving organizations. [Big Brothers Big Sisters of Central New Mexico](https://bbbs-cnm.org/volunteer/enrollment-process/), for example, says it runs a "layered background check on all potential mentors prior to pairing them with a young person," including an FBI fingerprint check.

Here is the vetting plan I'm working toward: elders would come to rgk through local institutions such as senior centers, places of worship, retirement communities and neighborhood associations. We would onboard these institutions the way we onboard schools for students, so someone accountable has already vouched for each elder.

## "Won't that kill growth?"

The fair pushback: vetting every user takes time, and it can scare people away from a small platform that only has a handful of sign-ups. It isn't quick, either. That same Big Brothers Big Sisters chapter says its process can take up to 8 weeks. With only a handful of sign-ups, rgk can afford to vet everyone before any pairing.

My answer: growth is important, but building a safe platform is even more important. With only a handful of sign-ups, a slow, careful start costs little, and I'd rather lose a few sign-ups than pair a student with someone I haven't checked.

## Plan for the worst case first

I built for the happy path. My friends asked about the worst case, and now I plan for that first.

If you're building something like this, think about user safety before you build the features, especially when your users are kids and seniors. Before your next feature:

- Show your project to a friend and ask them the lunch-table questions: how would I be protected, and how are the other users vetted?
- Write down their answers.
- Decide how you'll vet the adult side before you invite anyone in.

My friends asked the right question in one lunch: who protects us from the elders? Ask it yourself before someone else has to.
