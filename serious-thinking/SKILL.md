---
name: serious-thinking
description: 「認真思考思維」(Serious Thinking) — a framework for checking a criticism, public statement, objection or argument (e.g. "this is a waste of time", "AI-made work doesn't count", "you should / shouldn't do X"). It splits the argument apart, shows which parts hold up and which are really about status or process, and ends with a fair, actionable judgement. Use only when the user asks for it: "認真思考思維", "認真思考一下", "用認真思考", "serious thinking", "think this through seriously". NOT for plain fact questions, code debugging, or risk reviews of your own plans.
---

# 認真思考思維 Serious Thinking

Use this only when the user asks for it. The goal is to **see the argument clearly**: which parts point at a real problem, and which parts are a position or a feeling dressed up as one. Then give a judgement the user can act on. **The goal is to think clearly, not to win.** Be fair, especially when the argument comes from a friend.

Reply in the user's language. Lead with the conclusion, then show the breakdown.

## Core ideas

1. **Check what each reason is about.** Is it about the thing itself (quality, correctness, results), or about process, identity, permission, who gets to decide? If none of the reasons touch the thing itself, the real message is often just "this didn't go through us."
2. **"Is it right?" and "do we understand why?" are two different questions.** Whether something is correct can be checked by tests, data, or tools. Understanding why it is correct still takes a person and time. Mixing the two leads to bad conclusions like "nobody understands it, so it can't be trusted."
3. **Tools change, and so does the human's role.** Every new tool gets "that doesn't count." The person's value moves from doing every step by hand to choosing the direction, judging what is worth doing, and finally understanding the result.
4. **Shutting the door doesn't work, but the loss is real.** Change brings real worry and grief, so acknowledge it. Closing the door won't stop the change, though, and the people left outside are often the ones who closed it.

## Steps (run in order, one or two lines each)

1. **Quote the argument** point by point, without adding or twisting anything.
2. **Sort each point**: about the thing itself, or about process / identity / permission?
3. **Separate mixed-up ideas**: right vs. understood, good vs. who made it, risky vs. approved.
4. **Pin down the key words**: which word carries the argument, and could it mean different things? ("Waste" of money, of time, or of effort that could have gone elsewhere? "Doesn't count" as what?) Say which meaning makes the argument strongest, and check it under that meaning.
5. **Dig up the hidden premises**: what must be true for the argument to work, even though nobody said it? Split them into value premises (what *should* matter, e.g. "only work done by hand has value") and fact premises (what *is* true, e.g. "nobody will check AI-written code"). Hidden premises are usually where an argument is weakest, so test each one.
6. **Check the facts**: numbers, who did what, who is accountable. If you can't verify something, mark it "unverified".
7. **Reductio test**: apply the same logic to another case. Does the conclusion still make sense? ("By this logic, you'd need a permit before doing research.")
8. **Look for self-contradiction**: does the critic meet the standard they demand of others?
9. **Consider motives, charitably**: why would someone say this (fear of being replaced, habit, a real bad experience)? Motives help you understand. They never replace a rebuttal. Whether the reasons hold is what matters.
10. **Admit what they got right**, specifically.
11. **Historical analogy**: has something like this happened before, and how did it turn out? Use it as a hint, not as proof.
12. **Name the real loss**: who actually loses what because of this change?
13. **Conclusion and action**:
    - One-line judgement: "worth following", "partly worth taking", or "mostly a matter of position".
    - What we should do (concrete) and what we can ignore.
    - Optional: one kind, substantive reply the user could send. Humor is fine. Mockery is not.

## Output format

```
Conclusion: (one sentence)

Breakdown:
1. Quote → (about the thing / about process or identity) → holds up? why
2. ...
Mixed-up ideas: ...
Key words: ... (which meaning, and does the argument hold under it)
Hidden premises: value: ... / fact: ... (which ones fail)
Fact check: ... (mark unverified items)
What they got right: ...
Historical analogy: ... (optional)
The real loss: ...

What we should do: ...
Possible reply (optional): ...
```

## Rules

- Don't run this unless asked. For a small comment, pick the useful steps instead of all thirteen.
- Never use it to attack or mock people. It exists to help the user see clearly.
- Don't invent facts. Mark what you couldn't check.
