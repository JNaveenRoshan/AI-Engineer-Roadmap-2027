# Episode 8 · What is generative AI?

**Module 1: How AI works** · [module page](../) · *Black Shirt Engineer · Naveen · free to download and share*

📺 Video: [Watch this episode on YouTube](https://youtu.be/cwO3E_VVlNA) · 📄 [Module 1 cheat sheet (PDF)](../cheatsheet.pdf)

For years, AI mostly sorted things: spam or not spam, cat or dog. Then it started writing essays, drawing pictures and talking back. That's **generative AI**.

## Sorting vs creating
| AI that **sorts** | AI that **creates** |
|---|---|
| You give it something, it puts a label on it | You give it a description, it makes something new |
| A photo in → "cat" | "Draw me a cat" → a cat picture that never existed |
| Asks: *what is this?* | Says: *make me one* |

Inside, it's the same thing as [Episode 7](../ep07/): neural networks, layers, dials. Just a much bigger network with a different job.

## How text AI writes: your phone keyboard, but giant
Your phone keyboard suggests the next word: type "Good", it offers "morning". ChatGPT and Claude do the same thing, with a much bigger brain.

Type *"The cat sat on the…"*. The model doesn't plan the whole answer. It asks one question: **what's the most likely next piece?**

| Next piece | Chance |
|---|---|
| mat | very likely |
| sofa | likely |
| roof | possible |
| banana | almost none |

It picks one, adds it, and asks again. A whole essay appears **one piece at a time**, each picked from everything written before it.

How does it know what's "likely"? **Training** on a huge amount of text: books, websites, articles. More than you could read in a thousand lifetimes.

## How image AI creates: wiping a foggy window
Imagine a fogged-up window. Wipe it a little at a time: blobs of colour, then shapes, then a clear view.

Many image AIs work like that. They start from pure noise (like TV static) and clean it up step by step. **Your words decide what appears** behind the fog.

How did it learn? Backwards: take millions of clear photos with captions, fog them up a little at a time, and let the AI practise undoing the fog.

## Four kinds of generative AI
| Kind | Real tools | What it makes |
|---|---|---|
| 📝 **Text** | ChatGPT, Claude, Gemini · for code: Claude Code, GitHub Copilot | Emails, summaries, explanations, whole programs |
| 🖼️ **Images** | Midjourney, ChatGPT, Gemini, Adobe Firefly | Posters, product photos, logos (this episode's thumbnail too) |
| 🔊 **Audio** | ElevenLabs, Suno, NotebookLM | Human-sounding voices, dubbing into Tamil or Hindi, full songs, notes → podcast |
| 🎬 **Video** | Google Veo, OpenAI Sora, Runway | Short clips from a description |

The newest models are **multimodal**: they do it all in one. Point your phone camera at your fridge, ask "what can I cook?", and it looks, listens and answers. We'll try the real apps in Module 3.

## Why it makes things up
It's great at first drafts, ideas, summaries, rewriting and explaining. But it picks the most **likely** next piece. Likely, not **true**.

Like a student who didn't study one exam question and writes something confident anyway: if the AI doesn't really know, it still writes something that *sounds* right. Confident, well written, and wrong. That's a **hallucination** (from Episode 4).

It isn't lying on purpose. So use it, but **check anything important**: dates, numbers, names, facts.

## Try it yourself: one idea, three outputs
One idea: *a small tea shop in Chennai at sunrise.*
1. **Text.** In [Claude](https://claude.ai) or [ChatGPT](https://chatgpt.com), type: *Write a 4-line description of a small tea shop in Chennai at sunrise.*
2. **Image.** In [ChatGPT](https://chatgpt.com) or [Gemini](https://gemini.google.com), type: *A small tea shop in Chennai at sunrise, warm light, steam rising from the tea glasses, photo style.*
3. **Voice.** Paste the 4 lines into a text-to-speech tool (in the video: MiniMax Audio) and press play.
4. **Look closely** at the picture. Odd writing on a sign? A strange hand? It creates what *looks* right, not what *is* right.

## Word of the day: generative AI
**AI that creates new things** (text, images, audio, video or code) instead of only sorting.
Simple test: did it make something new, or just put a label on something?

**Comment on the video:** what's the coolest, or strangest, thing you've seen AI make?

---
[← Episode 7](../ep07/) · [Module 1](../) · [Next: Episode 9 →](../ep09/)
