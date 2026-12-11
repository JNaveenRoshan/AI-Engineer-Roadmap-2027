# Episode 5 · AI vs machine learning vs deep learning

**Module 1: How AI works** · [module page](../) · *Black Shirt Engineer · Naveen · free to download and share*

📺 Video: [Watch this episode on YouTube](https://youtu.be/VcwI4LA1dpU) · 📄 [Module 1 cheat sheet (PDF)](../cheatsheet.pdf)

## Three circles, one inside the other
| Circle | What it means | Example |
|---|---|---|
| **AI** (biggest) | Any computer doing something we'd call smart | 1997 chess computer, old rule-based spam filters |
| **Machine learning** (inside AI) | AI that **learns from examples** instead of rules people wrote | Fraud alerts, YouTube recommendations, face unlock |
| **Deep learning** (inside ML) | Machine learning with **neural networks many layers deep** | Voice assistants, image recognition, ChatGPT, Claude, Gemini |

## Rules vs learning
- **Rules:** a person writes them. Fast and clear, but they break the moment something new shows up.
- **Machine learning:** show the computer thousands of labelled examples; it **finds the pattern itself**. Like a child learning what a dog is: no rulebook, just lots of dogs.

## Deep learning: learning in layers
For a photo: first layers spot **edges** → then **shapes** → then **eyes and ears** → last layer says **"cat"**.
It needs lots of data and computing power, which is why it took off only in the last ~15 years.

## Try it yourself: rules vs AI
**The old rules:** if an email says FREE, WIN or CLICK HERE → spam.

| # | Email | Rules say | Right answer |
|---|---|---|---|
| 1 | "WIN a FREE iPhone now!!! Click here" | spam ✅ | spam |
| 2 | "Free lunch in the meeting room at 1 pm" | spam ❌ | fine |
| 3 | "Congratulations, you've been selected for a reward. Confirm your bank details" | fine ❌ | spam |
| 4 | "Your Amazon order has shipped" | fine ✅ | fine |
| 5 | "URGENT: your account will be closed, verify your password today" | fine ❌ | spam |
| 6 | "Team outing photos are up, check them out" | fine ✅ | fine |

Rules score **3 / 6**. Now paste the 6 emails into Claude (or any AI assistant) with this:

> Which of these emails are spam? Answer one word per email (spam or fine), then one short line on why.

Nobody wrote a rule for "reward scam". The model learned what spam looks like from millions of examples.

## Word of the day: algorithm
A **step-by-step recipe** a computer follows. The three spam rules are an algorithm. Machine learning is an algorithm that **writes its own rules from examples**.

**Comment on the video:** one thing you use every day that you think uses machine learning.

---
[← Module 0](../../00-start-here/) · [Module 1](../) · [Next: Episode 6 →](../ep06/)
