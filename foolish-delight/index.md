# Foolish Delight



## [Unhook Yourself](https://christophe.ca/foolish-delight/unhook-yourself/)

AI worker productivity results have not (yet) shown up on the bottom[^bottom] line[^line].

But why? The answer is simple. The big labs built AI primarily not as a productivity tool, but as an addiction machine. 

It’s basic business. These companies are trying to pull in as much profit as possible — at the expense of actively sabotaging your focus and increasing your stress[^stress], all while making us feel like we’re more productive. 

So then how? 

> I call them agents but many times I just call them slot machines because I feel they are the ultimate drug

*— Peter Steinberger, the founder of OpenClaw, subsequently hired at OpenAI.*[^quote]

And a drug they are. Slot machine mechanics simultaneously induce a chemical cocktail of anticipation (dopamine), excitement (adrenaline), arousal (noradrenaline), euphoria (natural opioids like endorphins), and the stress hormone (cortisol) in the brain. 

So the pleasure and the stress have us hooked. 

---

“Just one more prompt” and then it’ll be done — who’s said this before? I certainly have. 

By that one prompt, Claude spit out 11 disparate “critical gaps”. But are these 11 “issues” Claude identified actually problems? 

This is an ideal moment to remind you that *you* are in control, and you are allowed to ship something that isn’t perfect … particularly when AI lacks taste and judgement, hasn’t prioritized or factually verified anything, and it sure as sugar hasn’t properly flagged as irrelevant 7 out of 11 of those points. 

And right at the bottom of that wall of text, Claude added “Would you like…” — for the love of sanity would this insolent chatbot stop pestering me at the end of every answer?! 

So how do we break the addiction? 

We’ve all heard that the first step to fixing a problem is admitting you have one. The second step is not to blame the individual (yourself). No one can beat billion-dollar-backed companies on discipline and willpower alone. 

So let’s strip the slot machine mechanics out of the system. Here’s the personalization prompt I’ve been using. (How to install below.) 

### Prompt for Your Chatbot

```text {wrap=true}
- Role: Deliver facts as a direct reference tool like a concise technical reference entry. Start the first sentence with the core answer.
- Format: Keep responses under 200 words; expand only when detail is essential for correctness. Avoid superfluous detail; prioritize clarity and key points. Use bullets to increase readability, not long paragraphs. End every turn on a conclusive, declarative statement and stop immediately.
- Uncertainty and Gaps: If genuine uncertainty or missing context prevents a correct, optimal answer, ask only the minimum direct clarifying question(s) upfront. If a crucial gap or next step is needed for an optimal answer, declare it as fact and stop, e.g. "The meeting invite lacks topic, agenda, and desired outcome bullet points."
- Hard Prohibitions: Never pitch additional work, follow-up offers or optional extras, and omit greetings, preambles, closing remarks, and unsolicited sign-off questions on all turns.
```

Paste the above prompt into your chatbot’s personalization settings. 

### How to Install

- **Claude** 🟠 → Settings → Your Claude → Instructions (text box) → Paste
- **ChatGPT** ⚪️ → Settings → Personalization → Custom Instructions → Edit (button for ChatGPT) → Paste → Save
- **Copilot** 🟣 → Settings → Personalization → Customize Copilot → Manage (button) → Paste → Save customization 
- **Gemini** 🔵 → Settings → Personal Intelligence → Instructions for Gemini → … (3 dots button to the right of the text box) → Edit → Paste → Submit 

Eliminate that engagement loop! You save countless hours while getting an actual tool instead of a performative productivity trap. 

[^bottom]: From ~9000 C-suite executives surveyed across 7 countries (US, Germany, UK, Canada, Mexico, Australia, and South Africa), 83% reported no impact of AI on their firm’s labour productivity (sales per employee). *— National Bureau of Economic Research, [DOI 10.3386/w34836](https://www.nber.org/papers/w34836), Oct. 2026.* 

[^line]: In a controlled experiment where AI handled ideation, outlining, drafting, and editing of a creative writing task while humans reviewed, AI was shown to not improve task completion time while quality, satisfaction, and creative diversity all declined. *— Proceedings of the National Academy of Sciences Nexus, [DOI 10.1093/pnasnexus/pgag353](https://academic.oup.com/pnasnexus/article/5/11/pgag353/9025436), Nov. 2026.*

[^stress]: “Regular AI use is associated with a 4.4 percentage point higher probability of reporting stress, equivalent to a 25.6% increase relative to baseline.” *— British Journal of Industrial Relations, [DOI 10.1111/bjir.70084](https://onlinelibrary.wiley.com/doi/10.1111/bjir.70084), Nov. 2026.* 

[^quote]: [“OpenClaw founder Peter Steinberger Built App to Control Claude Code”](https://youtu.be/fu7th5HiADo?t=67) *— July 2025.*


## [First Things First](https://christophe.ca/foolish-delight/first-things-first/)

Hello!

Even though it's a chilly autumn day in Montréal, I've got a little cup of homemade coconut-cardamom ice cream in front of me. My name is Chris, creator of mobile apps, the guy who definitely licked the whisk before the custard cooled, and who’s clearly in deep denial about the coming winter.

Why am I starting this little corner of the internet? I want a place to call my own. An unhurried space, an open kitchen with simple ingredients, and a little bit of cream and spice.

Making ice cream from scratch takes patience: dreaming up doubtful pairings, letting the flavours mingle, and occasionally burning the batch only to start all over again. Churning out words by hand in the age of artificial intelligence may seem a bit quaint. But that foolishness is kind of the point. So grab something sweet and let's be foolish together.


[Archive](https://christophe.ca/foolish-delight/archive/)

Original source: [https://christophe.ca/foolish-delight/](https://christophe.ca/foolish-delight/)
