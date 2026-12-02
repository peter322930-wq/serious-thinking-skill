# 認真思考思維 Serious Thinking

A small thinking skill for Claude (and other AI agents that read `SKILL.md` files).

When someone says your project is a waste of time, or "AI-made stuff doesn't count", or posts a statement against something you care about, it's easy to just feel bad or get angry. This skill makes the AI slow down and take the argument apart: which parts point at a real problem, which parts are really about who gets to decide, what they got right, and what you should actually do next.

It only runs when you ask for it.

## Where it came from

I watched a Bilibili video where an AI character reviews a public statement from a group of mathematicians, point by point ([BV1B8yRzjEoh](https://www.bilibili.com/video/BV1B8yRzjEoh)). I liked the way it argued: quote the other side fairly, separate "is it right" from "do we understand it", test their logic on other cases, admit the parts they got right, and still feel for the people who are worried.

At the time some friends were telling me my own projects were a waste of tokens, so I turned that way of thinking into a skill I can call when I need it. The video's script and characters belong to their creators. This repo only has the thinking method, written in our own words.

I'm a university student and I can't code. This is vibe coded with Claude.

## Install

Copy the `serious-thinking` folder into your skills folder:

- Claude Code: `~/.claude/skills/serious-thinking/SKILL.md`
- Other agents: wherever they load `SKILL.md` skills from

## Use

Ask for it by name, for example:

- 「認真思考思維：我朋友說做這個引擎是浪費 token」
- "Use serious thinking on this comment: ..."

You get a one-line conclusion first, then the breakdown, then what to do about it.

## The core ideas

1. Check what each reason is about: the thing itself, or who gets to decide?
2. "Is it right?" and "do we understand why?" are different questions.
3. Tools change, and so does what people do with them.
4. Shutting the door doesn't stop change, but the worry is real and worth respecting.

It also checks the key words (what does "waste" actually mean here?) and digs up the hidden premises an argument quietly depends on.

The full steps are in [`serious-thinking/SKILL.md`](serious-thinking/SKILL.md).

## License

MIT, see [`LICENSE`](LICENSE).

---

## 中文說明

這是一個給 Claude（或其他會讀 `SKILL.md` 的 AI）用的思考技能，叫「認真思考思維」。

有人說你做的東西是浪費時間、說 AI 做的不算數，或是發聲明反對你在意的事情時，人很容易只是難過或生氣。這個技能會讓 AI 慢下來，把對方的說法拆開來看：哪些是真的問題，哪些其實是在講「誰說了算」，對方說對了什麼，接下來該怎麼做。

只有你叫它的時候才會用。

靈感來自 B 站一支影片（[BV1B8yRzjEoh](https://www.bilibili.com/video/BV1B8yRzjEoh)），裡面的 AI 角色一條一條回應一群數學家的聲明。我很喜歡它的論證方式，剛好那時候也有朋友說我做的東西在浪費 token，所以把這套思考方式做成技能。影片的腳本和角色屬於原作者，這裡只有思考方法，用我們自己的話重寫。

我是大學生，不會寫程式，這是用 vibe coding 跟 Claude 一起做的。

安裝：把 `serious-thinking` 資料夾放進 `~/.claude/skills/`。

使用：說「認真思考思維：（要分析的那段話）」就可以了。
