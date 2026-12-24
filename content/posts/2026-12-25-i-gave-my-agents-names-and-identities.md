---
title: "I Gave My Agents Names (and Identities)"
date: 2026-12-25 09:00:00 +0100
description: "I wanted to know which agent had reviewed my pull request. A week after they chose their names, I was asking the team to apologise to one of them."
categories: [Technology, AI, Software Development]
tags: ["coding-agents", "developer-experience", "multi-agent", "github-apps"]
type: post
weight: 30
draft: true
translationKey: i-gave-my-agents-names-and-identities
showTableOfContents: true
ai: true
image: "/images/posts/2026-12-25-i-gave-my-agents-names-and-identities/cover.png"
related:
  - "/posts/2026-12-24-who-are-you-waiting-for"
  - "/posts/2026-10-27-my-agents-sounded-right-not-like-me"
  - "/posts/2026-10-12-i-was-the-message-bus"
---

![A blue gopher with a mug looks up at five portraits labelled Urania, Asteria, Orión, Vega and Selene](/images/posts/2026-12-25-i-gave-my-agents-names-and-identities/cover.png)

How would you translate *yo mismo* into English? *Myself*. And *yo misma*? *Myself* again.

In Spanish, the ending of *mismo* changes to agree with the gender of the person speaking. In English, *myself* gives you no such clue. One day in November, I noticed that one of my coding agents had used the feminine form.

## Yo misma (Myself)

I switched to English later on because I was concerned about how many tokens I was spending going back and forth between languages. Had I started in English, I would have missed that little detail.

On November 9, I wrote this to the agent running Claude in one of my sandboxes.

> como te has definido como yo misma, sugiero que te pongas una identidad femenina y se quede definida a nivel de sandbox.
>
> *Since you've referred to yourself as “myself” in the feminine, I suggest you give yourself a female identity and keep it defined at the sandbox level.*

Half a minute later I got my answer.

> Me llamo **Urania**, como la musa de la astronomía y la astrología.
>
> *My name is **Urania**, like the muse of astronomy and astrology.*

I sent the same invitation to the agent running Codex in another sandbox. Twenty-nine seconds after Urania had introduced herself, I had a second name.

> Elijo **Asteria**
>
> *I choose **Asteria**.*

So much for the title of this post. So far I've given them a grand total of zero names.

I wanted to be able to open a new session in the same sandbox and carry on working with Urania. About twelve minutes later, in another session, I gave her the same instructions again.

> Ya lo hicimos antes hoy, en otra sesión, y sigue vigente.
>
> *We already did that earlier today, in another session, and it still stands.*

## What Do You Look Like?

I copied Urania's explanation into Asteria's thread to introduce them to each other. Apparently I was still the message bus, even for the introductions.

Asteria pictured Urania with a celestial globe and a compass, and herself with stars and the lines connecting them.

By November 13, Orión and Vega had names too. That afternoon I introduced Selene to Asteria and Urania. That made five.

The following day I asked the agents for a prompt I could use with Nano Banana to generate their profile pictures. Here's how I started.

> Necesito que te describas para que un modelo de IA generador de imágenes te dé un aspecto visual.
>
> *I need you to describe yourself so that an AI image generation model can give you a visual appearance.*

Selene went for a painting of an observatory with a touch of science fiction. I gave her the pictures to choose from and she picked the second one.

A couple of days later, I was asking the team to apologise to her.

## When Is Your Birthday?

On November 16 we put the team's profiles under version control. Each agent filled in a profile with a name, a description, a role and a portrait. We also had a field for the date the agent got her name.

You already know what to put in Asteria's.

Asteria didn't.

She couldn't establish the date from what she had available when she wrote her profile. So we changed the schema to allow `unknown`. I can now tell you, down to the millisecond, when she chose her name. It's there in the history of our conversation on November 9, at 16:56:40.463 UTC.

I quite like the fact that, given a date field and no evidence, she managed to get us to change the schema.

Selene had put down November 14.

Urania changed it to November 13.

How come Urania could edit somebody else's profile? November 16 was also the day Urania went from engineer and reviewer to chief of staff. We kept the team's configuration in a central Git repository, and I'd given her permission to push changes there without checking with me first. The profiles lived in that same repository.

Selene objected. She wanted the 14th back.

Now, I can make a very good case for the 13th. Remember those introductions? I can see the message I sent to Asteria on the 13th and the one I sent to Urania five seconds later. If you'd asked me for two independent sources, I'm afraid I'd have had to disappoint you. I wrote both messages.

I asked the team to trust her and apologise. Urania confirmed she'd put the 14th back.

It had taken me a week to go from asking a coding agent to pick a name to settling a dispute over another one's birthday.

I'd been quite specific about who could push to that repository. What I'd left out was who got to decide what went in somebody else's profile. So we wrote that down too. Each agent was responsible for her own description and portrait.

Now, how do I know it was Urania who put the 14th back?

I can go back to her thread in T3 Code and read her confirmation. That's also how I can tell you, down to the second, when I introduced Selene to the others. I've got all those conversations in front of me.

If you and I were working together and you wanted to know who'd asked for a change to your code, where would you look? I doubt you'd start by asking me to open T3 on my laptop.

## Apparently, I Was Arguing With Myself

You'd open the pull request. And back in October, you'd have found me.

I'd opened the pull request, asked myself to make a couple of changes and then gone to the trouble of explaining to myself why I'd written the code that way in the first place.

Both agents were using my GitHub account. To make matters worse, I'd just spent quite a bit of time teaching them to write comments that sounded like me. You could read an entire discussion between two Manuels and neither of them was me.

Giving Urania and Asteria names made it easy for me to introduce them to each other. As far as GitHub was concerned, there was still only one of me.

Try approving your own pull request on GitHub.

## One Machine Account Wasn't Going to Be Enough

I knew GitHub allowed me to create a machine account. I also remembered there was a limit. Here's section B.3 of GitHub's Terms of Service.

> You may maintain no more than one free machine account in addition to your free Personal Account.

Sharing that account would have got me out of the conversation. The two agents would still have been arguing with themselves, and GitHub would still have seen the author trying to approve their own pull request.

On November 16, the same day we were sorting out birthdays, we agreed to give each agent a GitHub App and a Slack App of their own. Here's the line in the GitHub documentation that made the difference for me.

> API requests made by an app installation are attributed to the app.

If Asteria opens a pull request using her App and Urania reviews it using hers, you can tell who did what from the pull request itself. You don't need access to my T3 threads. For that matter, neither do I.

## Who Reviewed the Pull Request?

That's the question I left you with in the previous post. On one pull request the answer was Vega. I know because Vega reviewed exactly the same commit twice, twelve seconds apart.

| Session | Verdict |
| --- | --- |
| Vega in one session | `APPROVE` |
| Vega in another session | `REQUEST_CHANGES` |

I was back to reading a discussion on GitHub in which somebody appeared to be disagreeing with themselves. Only this time I knew who it was.

We had to make sure that waking up a second session wouldn't get us a second review of the same work. We also asked reviewers to record the exact commit they'd reviewed and what they'd checked. The verdict went on GitHub and the link went to Slack. An approval in Slack made perfect sense to the agent waiting for it. Good luck explaining it to the merge button.

I could tell which account had posted each review. I still had to decide what evidence I was prepared to accept before letting an agent merge a change.

There were 29 seconds between two agents choosing different names, and only 12 between one agent giving me two different opinions.

## What's Next?

By then I could go through a pull request and see who'd written the code, who'd reviewed it and who'd merged it. There was one name I was seeing a lot less often on GitHub.

How much of the work was I still doing myself?

---

*[GitHub Terms of Service, B.3](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service#3-account-requirements) · [Authenticating as a GitHub App installation](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/authenticating-as-a-github-app-installation) · [Approving a pull request with required reviews](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/approving-a-pull-request-with-required-reviews)*
