# AI gatekept me from job

70 applications in, I finally got somewhere. I passed the technical interview for an ML internship at a startup, and the next step was a take-home: build an LLM inference engine from scratch in 3 days. If that went well, I'd meet the CEO and CTO.

It didn't go well :(

## What happened

The email came at 17:26, and about an hour later there was a working engine with a KV cache, sampling and a chat in the terminal. By the end of that night it was doing 104 tokens a second on my Mac, against 23 without the cache.

So I had two more days. I wanted to go deeper, like batching several conversations together, which is what real inference servers do. I asked Claude if I should add more features or optimise it further.

It said no. The exact words were "every feature is a liability in the final round". Two days later I brought up extra features again, and it told me to work on the README instead. It even called the repo ready to submit.

I submitted on the morning of the deadline and had the rejection by Christmas.

## The feedback

I asked why, and the interviewer was nice enough to tell me. The engine works, but it lacked depth and effort. He could see from the git history that the core was done within an hour or so, and most of the work in that same evening. They'd have liked to see me use the remaining time to go deeper.

So basically the exact thing I wanted to do.

I asked for another chance. That was a no too.

## My side of it

I can't put all of it on AI though. It gave the advice, but I'm the one who took it.

And part of me agreed with it. I didn't want to overdo the assignment. I see myself as an executor: read the brief, build what it asks for, make sure it works, explain the trade-offs and ship. The brief said they cared more about clear engineering and trade-offs than raw speed, so stopping there felt like good judgement and not laziness.

The problem is that nobody could see that. I never wrote down that stopping was a choice. From the outside, "I decided this is enough" and "I stopped trying after one evening" look exactly the same in a git history.

## What I'd keep

- **Shipping early.** A working version on the first night is still a good thing. It just should've been the start.
- **Asking for feedback.** One message told me exactly what was missing.

## What I'd change

- **Trust my gut over the AI.** It was guessing what the interviewer wanted, same as me, but it sounded a lot more sure.
- **Use all the time given.** If they give 3 days, they want to see what I do with 3 days.
- **Ask when the scope is unclear.** I assumed batching was out of scope. One email would have settled it.
- **Say why I stopped.** If I'm going to execute and stop, the reason has to be in the README.

Finishing early ended up being the problem. Next time AI tells me something is good enough, I'll build the next thing anyway. On to application 71.
