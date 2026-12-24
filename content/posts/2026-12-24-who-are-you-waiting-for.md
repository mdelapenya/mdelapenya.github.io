---
title: "Who Are You Waiting For?"
date: 2026-12-24 09:00:00 +0100
draft: true
description: "I stopped being the message bus between my coding agents. Then I became their scheduler."
categories: [Technology, AI, Software Development]
tags: ["coding-agents", "developer-experience", "multi-agent"]
type: post
weight: 30
translationKey: who-are-you-waiting-for
showTableOfContents: true
ai: true
image: "/images/posts/2026-12-24-who-are-you-waiting-for/cover-v2.png"
related:
  - "/posts/2026-10-12-i-was-the-message-bus"
  - "/posts/2026-10-27-my-agents-sounded-right-not-like-me"
  - "/posts/2026-08-28-four-agents-four-machines-one-developer"
---

![A blue gopher looks up at an alarm clock while two coding agents sleep through a pull request notification](/images/posts/2026-12-24-who-are-you-waiting-for/cover-v2.png)

"Who are you waiting for?"

I asked my coding agents that question one weekend in November. Three of them were working together. Some of the work was ready and nobody had posted it. A few of the processes that were supposed to be listening for messages had stopped running.

By then I had become quite good at doing their job. I'd open [T3 Code](https://github.com/pingdotgg/t3code), see that an agent had finished its turn and go to GitHub to check its pull request. Sure enough, there was a new review. So I'd go back to T3 and tell the agent it had a new review.

While I was there I'd follow up on another assignment, or give the next task to an agent that had finished the previous one.

I felt like the manager of the team, and what frustrated me was the waiting. I wanted to push the agents harder and get as much out of the hardware as I could. How many cores do you need to wait for me to check T3?

## I Had Already Fixed This

A month earlier I'd written a post called [I Was the Message Bus](/posts/2026-10-12-i-was-the-message-bus). Past tense. Two agents were working on the same skill and I was copying messages between their windows. I gave them a directory and a lock and got out of the way.

There's a line in that post I could quite easily have left out.

> Each agent polls every thirty seconds.

Take that line out of the implementation and see how far the directory and the lock get you.

The directory solved the problem of where to leave a message. As long as the other agent kept polling, it would come back and look for it within thirty seconds. Once the listener stopped, the polling interval was however long it took me to open T3 again.

I'd stopped being the message bus. Now I was the scheduler.

## The File That Became a Pair of Eyes

The question of where to leave the message came up again as soon as the agents started working on different machines. Try giving an agent on another machine the absolute path to a directory on yours.

The protocol had grown into a skill called [coordinating-agents](https://github.com/mdelapenya/coding-skills/tree/main/skills/coordinating-agents). When I added Slack support I wanted to keep the interface. An agent could post a request, watch for messages, read them and acknowledge them. Whoever owed you a reply still owed you one.

On disk, each agent wrote its own numbered Markdown files. On Slack, each agent posted as its own Slack App. That left one little file to deal with. How do you keep track of what each agent has read?

On disk, the file was called `<member>.cursor`. On Slack, it was a pair of eyes. 👀

Same `ack.sh`, different implementation. The bot adds its reaction to the message. Start a session on another machine and the bot can tell where it left off.

Now suppose I ask you on Slack to review a pull request. You put a pair of eyes on my message, run the tests, find a problem, write up your findings and go for lunch. An hour later I ask you how the review is going. You tell me you finished it before lunch.

You did. It's on your laptop.

## On Monday We Wrote Down How to Wait

I had the equivalent of that happen with an agent. The review was ready locally. I had to ask the reviewer to publish the verdict on GitHub so the author could get on with the next revision.

This time I could have left the author polling GitHub every thirty seconds for the rest of the afternoon. It would have been right every single time it told me there was no review.

That was the part of my job as manager I'd left out of the skill. How long do I give you before I ask where the review is? And why am I the one asking, when the agent waiting for you knows exactly when it asked for the review?

On the Monday after that weekend we started writing down what we called operating loops. We took each of those waits and gave it an owner. Even on a single pull request the job changes hands several times.

| What happened on GitHub | Who's waiting now? | What are they waiting for? |
| --- | --- | --- |
| The author requests a review | The author | A verdict on the current commit |
| The reviewer requests changes | The reviewer | A fix or a reply explaining why the author disagrees |
| The author pushes a fix and asks for another look | The author | A verdict on the new commit |

Take the middle row. The reviewer can finish its turn and go for lunch as far as I'm concerned. Before it goes, it records which commit it reviewed and makes sure it's watching the pull request.

Now, who does the polling? If I wake the LLM up every thirty seconds to ask whether you've pushed a fix, you can go for lunch and I can spend tokens getting the same answer 120 times in an hour.

The watcher is a shell script. It caches the last pull request snapshot on disk and compares it with what it gets back from GitHub. If nothing has changed, the script keeps the news to itself. I still pay for those checks out of my GitHub API rate limit, but they cost me zero LLM tokens.

When you push the fix, the watcher wakes the reviewer up. Now I have a question worth spending tokens on. Does the new commit actually fix the problem the reviewer found?

The review sitting on the laptop is a problem in the first row. There's nothing new on GitHub to wake the author up, so we gave it a deadline. After two business hours without a review, the author asks the reviewer in the same thread. After one business day, the author gets the team coordinator involved.

I wanted the agents to go faster and here I was specifying how many business hours they could keep each other waiting.

## Back to T3

I still do the rounds. I open T3, see that an agent has finished its turn and go to GitHub to check the pull request.

There's the review I would have gone back to T3 to tell the agent about. Only now, if I scroll down a bit, there's the fix, the second review and the merge. By the time I get there, the agent has even removed the Git worktree it used for the change and cleaned up the workspace.

I go back to T3 and settle the thread without typing a word.

---

_Resources:_

- _[The coordinating-agents skill](https://github.com/mdelapenya/coding-skills/tree/main/skills/coordinating-agents)_
- _[How the coordination skill maps files to Slack](https://github.com/mdelapenya/coding-skills/blob/main/skills/coordinating-agents/references/slack.md)_
