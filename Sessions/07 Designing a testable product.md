---
type: session
week: 3
date: 2026-11-16
speakers:
  - Khalifa Manaa (Sampo)
format: Online masterclass
coverage: Full transcript and slides
topics:
  - MVP
  - experiments
  - pricing
---
# Designing a testable product

Khalifa Manaa has about 15 years in product and business development, in enterprises, as a consultant and as a founder, has worked with more than 300 ventures, and spends two days a month assessing startups for a VC firm. Khalifa is building Sampo (sampopricing.com), an AI pricing platform for retail and e-commerce companies, and used it as the running example.

> [!NOTE]
> **Source.** Follows the transcript and the 22 slides captured from the recording. Khalifa's figures come from the talk, and only the slide on market need names a source.

**Materials:** shared with the cohort on the session's calendar invite.

## In short
- An MVP is the cheapest question you can ask the market, not version 1 of the product.
- Write the riskiest assumption as a behaviour you could see, then test that first. It's usually whether people will pay.
- Write the go and kill lines before launch, and make them strict.
- Sign-ups are the weakest signal. Ask for time, an introduction or money.

## What an MVP is for
- **"An MVP is the cheapest question you can ask the market. It is not version 1 of your product."** In the talk, it's the cheapest way, in time, money and resources, to find out whether people would buy.
- **Building is cheap now, so overbuilding is the default mistake.** The slide: "Claude Code, Lovable and v0 can ship a working app in a weekend," but "learning is slow," "the expensive mistake is building the wrong thing well," and "every feature added before proof is a guess you have to maintain." Its rule of thumb: "If your MVP takes more than two weeks or $1,000 to build, test demand first."
- **Demand first, then viability, then feasibility.** Demand is whether anyone wants it. Viability is "your price, and how many customers you need to break even." Feasibility comes last unless the core is uncertain, like AI accuracy or cost per task, and "even then, put a human behind it and test demand." The slide cites CB Insights' analysis of startup post-mortems for no market need being the top reason startups fail. In the talk, Khalifa said 42% fail by selling something people don't want to buy, 9 in 10 fail within two years, and 75% of the survivors significantly change their plans.
- **Stop building for the week,** and spend it only on the riskiest assumption. Each invalidated idea or pivot "calls for a celebration," because the odds go up every time.

## Finding the riskiest assumption
- **Write each assumption as a behavior you could observe: "[Who] will [do what] because [why]."** "Merchants need better pricing data" is an opinion: "nobody can observe it, so it cannot fail." "Managers will pay to see competitor prices daily because they check competitor sites by hand today" is a behavior.
- **Two questions find it:** if this is wrong, does the business die? And do you have evidence from behavior, not opinions? Fatal with no evidence: test it first. Fatal with evidence: watch it. Survivable with no evidence: test it later. Survivable with evidence: ignore it for now.
- **It's usually whether they'll pay.** Sampo's was "merchants will pay for price tracking as a standalone tool." Its 40 interviews pointed that way but couldn't show whether merchants would actually pay.
- **A two-sided business has to validate both sides:** whether providers accept your cut, and whether customers use it. Khalifa called it "playing a video game in the hard level." In Khalifa's experience, providers accept a cut of 20 to 25% when they're promised customers, so the customer side is the bigger risk, and the supply side can be faked at first.

## Tests, from weakest to strongest signal
- **Paid ads** (low): does the promise get clicks? Show an ad to 1,000 people in the target group and count who clicks. A round costs about $10 to $20, and the wording can change every two or three days. "I wouldn't even call this validation yet. It's a signal."
- **A waitlist page:** a sign of interest that also collects contact details, but asks for no commitment.
- **A buy button** (high): a call to action that looks real, with a perk for anyone who clicks. Sampo's Lovable page had a "Start tracking prices, 14-day free trial" button that opened a popup: Sampo was in private beta, and leaving details got 30% off at launch. Those people then got a call and a demo of a clickable prototype.
- **A clickable prototype:** weak on its own, much stronger when the demo ends with an attempt to close.
- **Slideware, for B2B** (medium to high): commitments like LOIs, MOUs or pilots before anything is built.
- **A Wizard of Oz MVP:** a real front end with the work behind it done by hand. A freelancer matched Sampo's products by hand while the automated version was being built, which took about eight months to get right.
- **A concierge MVP** (high): serve customers by hand, and say so openly. Sampo's data scientists and pricing experts went through customers' data and proposed prices on calls, and that was automated later. "Nothing really validates demand like a paying customer."
- **Experiences and services test the same way.** Nafas, a meditation app, put a mock-up pod (a tent with an iPad timer and headphones) in a client's office, counted how many passers-by went in, and interviewed them afterwards. For a service, sell it to about five paying customers using freelancers before building a platform or hiring a team.
- **Sampo's sequence:** a landing page with pricing and the button, a beta offer, a Lovable prototype in sales demos, and 3 signed customers before the standalone tool was built. Two of them went on to pay. The slide: "Real commitments first. Real code second."

## What to test once it's built
The slide: "Already built? Your funnel shows what to test next."
- **Low sign-ups:** test the promise or a new segment, not features.
- **Low activation:** "onboard the next 10 users by hand," on calls, to see what blocks them.
- **Low repeat use:** "a value problem. Go back to interviews," and compare the people who stayed with the people who dropped.
- **Low paying:** test the offer and the price in week 4.
- **"Freeze features until your one metric moves."** Before adding a feature, test the offer (the package, price or terms), the positioning (the same product with a different promise) or a new segment (the same product for a different buyer). Sampo's test prices ran from $15 to $999, and its average today is $600.
- **Habits take weeks.** A cohort member's paying users ignored a newer feature. Khalifa's advice: a habit takes two or three weeks to form, so get 10 or 20 users to try it once and count how many still use it after four weeks, and message the ones who haven't tried it, as the founder, with an offer of a call to show them.

## Pricing tests
- **Raise the price until people stop.** Show $10 a month on the landing page for a week and count the clicks, then $20 the next week, and keep raising until people stop trying to buy. Then come down a little: "that's your sweet spot." This runs the other way from several other speakers, who say to start high and come down ([Where the speakers disagree](../Where%20the%20speakers%20disagree.md#start-high-or-work-your-way-up)).
- **If nobody will pay,** look for another kind of customer whose problem is big enough to pay for. Often the fix is to change the segment a little.
- **Showing a price is legal in the UAE "as long as you don't take the money,"** Khalifa told a cohort member who asked. A real pre-order obliges you to deliver or refund. The safest version is a buy or sign-up button that opens a popup saying it's coming soon, or that the private beta is full and to leave their details. For a product about to launch, Khalifa suggested pre-orders with an early-bird discount and a launch date. That's a founder's view, not legal advice.
- **Charge something, even $1 or 1 dirham.** "Free customers don't take you seriously and they just waste your time." Sampo's free trial without a credit card brought in many stores that never used it and taught Sampo nothing. Khalifa allowed that a free tier with a paid upgrade works in some cases, but in most B2B cases wants to charge something "just to make them serious." A Stripe account takes two or three days to set up.

## The test card
- **Six parts, all written before launch:** the assumption (the behavior you believe, and why), the test (the smallest thing that can show it), the metric (the one number you'll watch), the threshold (your go line and your kill line), the traffic (who will see it, from where, and how many) and the decision (what you'll do if it passes or fails).
- **Make the threshold strict,** like 2 or more buy clicks out of 1,000 visitors. Otherwise the result gets explained away: "it was close, I think it was okay, let me continue."
- **Ask for a commitment, because sign-ups are the weakest signal.** From weakest to strongest: a compliment ("Love it!"), an email (joining a waitlist), time (booking a call or filling in a form), reputation (introducing a colleague) and money (a deposit, a setup charge or a prepayment). The ladder is adapted from Rob Fitzpatrick's *The Mom Test*. "Your Week 3 page should ask for at least time, not just an email."
- **Get real people in front of it by Friday:** a small paid spend aimed at one segment (Sampo bid on competitors' names in Google Ads in the UAE and Saudi Arabia), communities like WhatsApp, Slack, LinkedIn and Reddit ("lead with the problem, then link your page"), and direct outreach ("50 targeted messages beat 500 likes"), with replies, calls and sign-ups tracked by source. "Friends, family and cohort mates don't count. Tag every link by source." About $50 of ads is usually enough traffic.
- **Sampo's card:** "merchants will pay for price tracking as a standalone tool," tested with a landing page and buy button and a Lovable prototype in demos. The bar was 3 signed customers or no build, and the traffic was 50 LinkedIn messages to e-commerce managers in MENA plus $100 of Google Ads. Three signed: two from the messages and one from the landing page.
