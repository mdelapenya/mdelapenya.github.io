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

I asked my coding agents that question one weekend in November. Three of them were working together and some of the work was ready, but nobody had posted it. Some of the processes listening for messages had stopped running.

By then I'd had plenty of practice filling in for a dead listener. I'd open [T3 Code](https://github.com/pingdotgg/t3code), see that an agent had finished its turn and go to GitHub to check its pull request. Sure enough, there was a new review. So I'd go back to T3 and tell the agent it had a new review.

While I was there I'd check on another assignment and give the next task to whoever had finished theirs.

I felt like the manager of the team, and what frustrated me was the waiting. I wanted to push the agents harder and get as much out of the hardware as I could. How many cores do you need to wait for me to check T3?

## I Had Already Fixed This

A month earlier I'd written a post called [I Was the Message Bus](/posts/2026-10-12-i-was-the-message-bus). Past tense. Two agents were working on the same skill and I was copying messages between their windows. I gave them a directory and a lock and got out of the way.

There's a line in that post I could quite easily have left out.

> Each agent polls every thirty seconds.

Take that line out of the implementation and see how far the directory and the lock get you.

With the listener running, the polling interval was thirty seconds. Once the listener stopped, the polling interval was however long it took me to open T3 again.

I'd stopped being the message bus. Now I was the scheduler.

## The File That Became a Pair of Eyes

Getting myself out of that job was going to take a bit more work. For a start, the agents were now running on different machines. Try giving an agent on another machine the absolute path to a directory on yours.

By then the protocol had grown into a skill called [coordinating-agents](https://github.com/mdelapenya/coding-skills/tree/main/skills/coordinating-agents). I wanted to add Slack without changing the interface. An agent could still post a request, watch for messages, read them and acknowledge them.

Each agent had been writing its own numbered Markdown files. Giving each one its own Slack App took care of who could write what. That left a little file called `<member>.cursor` that kept track of what each agent had read.

How do you implement a file like that in Slack? With a pair of eyes. 👀

Same `ack.sh`, different implementation. The bot reacts to each message it's read. Start a session on another machine with the same bot and it can pick up where it left off.

Now suppose I ask you on Slack to review a pull request. You put a pair of eyes on my message, run the tests, find a problem, write up your findings and go for lunch. An hour later I ask you how the review is going. You tell me you finished it before lunch.

You did. It's on your laptop.

One of my agents had a review sitting on disk, ready to go. I had to ask the reviewer to publish the verdict on GitHub so the author could get on with the next revision.

This time I could have left the author polling GitHub every thirty seconds for the rest of the afternoon. It would have been right every single time it told me there was no review.

## On Monday We Wrote Down How to Wait

How long do I give you before I ask where the review is? For that matter, why am I the one asking? The author of the pull request knows exactly when it asked you for a review.

On the Monday after that weekend we started writing down what we called operating loops. We took each of those waits and gave it an owner. Even on a single pull request the job changes hands several times.

| What happened on GitHub | Who's waiting now? | What are they waiting for? |
| --- | --- | --- |
| The author requests a review | The author | A verdict on the current commit |
| The reviewer requests changes | The reviewer | A fix or a reply explaining why the author disagrees |
| The author pushes a fix and asks for another look | The author | A verdict on the new commit |

The review sitting on the laptop is in the first row. Nothing has changed on GitHub, so there's nothing to wake the author up. We gave it a deadline. After two business hours without a review, the author asks the reviewer in the same thread. After one business day, the author gets the team coordinator involved.

I wanted the agents to go faster and here I was specifying how many business hours they could keep each other waiting.

Once the reviewer requests changes, the wait changes hands. Before ending its turn in T3, the reviewer records which commit it reviewed and starts watching the pull request for a fix.

## Who Does the Polling?

Suppose I wake the LLM up every thirty seconds to ask whether you've pushed a fix. If you're still out to lunch, I can spend tokens getting the same answer 120 times in an hour.

A shell script does the polling. It caches the last pull request snapshot on disk and compares it with what GitHub returns. If nothing has changed, the script lets the model sleep. The check counts against my GitHub API rate limit and costs me zero LLM tokens.

When you push the fix, the watcher wakes the reviewer up. It knows which commit it reviewed, so it can go straight to the diff. Now I have a question worth spending tokens on. Does the new commit fix the problem the reviewer found?

## Back to T3

I still do the rounds. I open T3, see that an agent has finished its turn and go to GitHub to check the pull request.

There's the review. This is where I used to switch back to T3. Now I scroll down a bit and there's the fix, the second review and the merge. By the time I get there, the agent has even removed the Git worktree it used for the change and cleaned up the workspace.

I go back to T3 and settle the thread without typing a word.

## What's Next?

Who reviewed the pull request?

Back in October [my agents were using my GitHub account](/posts/2026-10-27-my-agents-sounded-right-not-like-me). You could read a whole discussion between two agents on GitHub and come away thinking I was arguing with myself.

In the next post I'll tell you why I gave my agents names and how I got GitHub to tell them apart.

---

_Resources:_

- _[The coordinating-agents skill](https://github.com/mdelapenya/coding-skills/tree/main/skills/coordinating-agents)_
- _[How the coordination skill maps files to Slack](https://github.com/mdelapenya/coding-skills/blob/main/skills/coordinating-agents/references/slack.md)_
