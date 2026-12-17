---
type: session
week: 3
date: 2026-11-18
speakers:
  - Guy Powell (Brunelly)
format: Online working session
coverage: Full transcript and slides
topics:
  - building with AI
  - prototyping
  - prompting
---
# Building with AI

Guy Powell is CTO and co-founder of Brunelly, an enterprise platform for building software with AI, and has been coding for 35 years. This was a beginner's guide to vibe coding, where you describe an app in plain English and AI builds it, with a freelance marketplace made live in Lovable.

> [!NOTE]
> **Source.** This note follows the full transcript and the captured slides, but only seven of Guy's slides and none of the Lovable screens were captured, so the build is described from Guy's commentary.

**Materials:** shared with the cohort on the session's calendar invite.

## In short
- **Use it to test ideas.** Its main value is showing quickly and cheaply whether an idea is worth building.
- **Prompting is the one skill to learn.** Give the context, ask for one feature at a time in detail, and say what to leave out.
- **If you didn't ask for it, assume it isn't there.** The tools fill gaps with guesses.
- **Looking finished doesn't mean it's safe.** A scan of a practice build from the same prompts returned 67 findings, including a way to skip payment.
- **Production still needs engineers.** If data or card details leak, you are responsible, even though AI wrote the code.

## Why prototype this way
- **It's quick and cheap.** With developers, Guy's estimate is a couple of months and thousands or tens of thousands of dollars before you have something good enough to show a customer. Lovable's cheapest paid plan was $25 a month, which Guy thinks covers two or three ideas. Check current prices.
- **It's easier to let go.** Guy and two co-founders once spent 12 months building till software for shops. "It worked really well and nobody wanted to buy it." The slide says "Throw away bad ideas in hours, not months."

## The live build, step by step
The idea was a marketplace where startups post work and freelancers bid on it.

1. **Start with one sentence.** As Guy read it back, the prompt was "build me a marketplace connecting startup founders with freelancers".
2. **Answer its questions.** Lovable suggested a list of features. Guy ticked only the first two (accounts and profiles, posting and browsing projects), left payments for later, and picked colours and fonts.
3. **Check what it guessed.** Guy put the first version at 15 minutes. It was a working site with a name nobody had chosen, Forge. The project form asked for a title, description and budget. It lacked things Guy wanted but hadn't asked for, such as attachments and text formatting.
4. **Add one thing.** Guy asked for billing. Lovable added Stripe payments and a fee for listing a project. Guy had told it to leave out the live card connection.
5. **Change mode to think.** Build mode writes code and uses credits. Chat mode discusses the project with your code in view. Guy used it to get ideas for what to do next. Plan mode writes a detailed plan first, for something bigger such as an MVP.
6. **Break the rules on purpose.** Guy asked for escrow, messaging, a way to release deliverables and an approval process all at once, with little detail. Lovable built it without asking a single question.
7. **Ask if it could launch.** The room gave one thumbs up and several thumbs down.

Guy had followed the same steps the day before and got a completely different interface, filled with sample data and test users nobody asked for. The core was the same.

## Prompting habits
- **Decide before you type.** Why are you building it, who is it for, and what are you trying to show? If you can't answer, "the AI is absolutely not going to fill it in for you". Tell the AI too, including whether this is a concept test or a real app.
- **Start small and build in layers.** Add one feature, look at it, tweak it, then add the next. Polish later.
- **Go deep on one thing at a time.** In a 5,000-word brief, one stray line can shape the whole design. Guy prefers "500 words on the exact specific thing you're building right now", with any useful documents and examples attached.
- **Say what to leave out.** Guy would rule out billing and production work for now: "All I want is something pretty for me to click through and see whether this idea works."
- **Name the user and the data.** "Build me a dashboard" is a bad prompt. "Build me a dashboard for a support team showing open tickets, average time to close, and results versus SLAs" is a better one.
- **Describe faults exactly.** "It's broken. Fix it." makes the AI guess, because it can't see your screen. Say where you are, what you did and what happened: "I'm on the login screen. I've typed in my username and it says my email address is wrong."
- **Don't hunt for a magic prompt.** Guy says none exists. AI is "a mirror of the person that's using it", so write as you'd naturally explain things.
- **Check prompts that AI writes for you.** ChatGPT's first prompt for Lovable ran to 1,538 words, with Stripe webhooks, escrow and audit logs. Asked for one feature, it wrote 184 words, short enough to review. One line read "Do not implement authentication, payments, freelancer verification, proposals or escrow yet." Ask about any line you don't understand before you paste it in. When one AI feeds another, "the errors just multiply".

## What the tools get wrong
- **They guess.** A vague prompt gets four or five questions, then the tool fills in the rest. The question it skipped may be the one that mattered most.
- **They miss the basics.** Guy hadn't asked for a password reset, email confirmation, a limit on password attempts or privacy between users. The tool will do some of these some of the time, "giving you a false sense of security".
- **The demo wasn't safe.** Brunelly's code scanner returned 67 findings on the previous day's build. Users could skip payment, freelancers could delete the escrow history, and people could see who was working with whom on projects they weren't part of.
- **Live products have the same faults.** Guy gave three unnamed examples. One app let anyone who downloaded it read and change the company's whole database. An AI service with thousands of customers could be used without paying. A driver-booking app, built by a human team using AI tools, sent every user's location to every other user.
- **Design comes out generic.** Guy calls it "the weakest area in AI engineering capabilities at the moment".

## When to bring in a developer
- **Before a wide launch.** Prototypes are fine to build alone. An MVP is fine if people know its limits, the rollout is small, and there are safeguards and some review. Production "still needs engineering".
- **For the last 20%.** By Guy's rule of thumb, AI gets you 80% of the functionality. The rest is "the hard and the expensive part".
- **When you can't answer basic questions.** How are card details stored? What happens when someone withdraws money from escrow? How would you erase a customer's data under GDPR? Can it take 10,000 users at once? How does it get into an app store?
- **When you outgrow Lovable.** Guy's next step is Claude Code, which does more but needs more technical skill.
- **Budget for the MVP.** Guy's rough figures were $20,000 before AI tools, and $5,000 now from a developer who uses them. Get your own quotes.
- **Plan for more than developers.** Guy says they "aren't very good at security" and don't always know what makes a good product. Brunelly also has product, security, DevOps and design people.

## Questions from the room
- **Can you move from Lovable to code and back again?** Guy hasn't tried it. You can get at the code, so in theory it should work. If you're already making progress in Claude, stay there.
- **How do you get a better interface?** Treat the AI like a human designer. Show it examples, say what you like about each, and react to what comes back. Guy has also had ChatGPT draw an interface for another AI to build. For real user experience work, bring in a human.
- **Are AI skills worth using?** Skills are sets of prompts, tools and guidance. Guy uses none, because results vary too much between projects, and expects them to die out in the next year or two as models improve. Guy called that view controversial.
- **Claude, ChatGPT or Codex?** See which suits the way you write. Guy uses Claude for coding and ChatGPT for research. On Brunelly's code, Codex is better at styling and some security checks, and Claude at architecture.
- **Where do you run Claude Code?** Guy uses the command line, with seven or eight sessions going at once. Because the code stays on your own computer, you can switch accounts when one reaches its limit. The desktop app allows this too.

## Tools mentioned
- **Lovable:** used for the demo. The slide labels it "Non-tech".
- **Bolt and Replit:** alternatives to Lovable, each marked a step more technical on the slide.
- **Cursor, Windsurf and Claude Code:** "Built for developers", says the slide.
- **Codex:** OpenAI's coding tool.
- **Brunelly:** Guy's own product, an "Agentic software factory for real enterprise software".
- **Claude Design, UX Pilot and Figma:** interface design. Guy finds Claude Design better than asking Claude directly. Brunelly's designers have used the other two.
- **Mobbin:** design inspiration, recommended by a founder. Guy hadn't used it.
