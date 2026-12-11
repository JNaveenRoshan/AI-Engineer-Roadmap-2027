# Episode 6 · How does a machine learn? Training, loss and data, no maths

**Module 1: How AI works** · [module page](../) · *Black Shirt Engineer · Naveen · free to download and share*

📺 Video: [Black Shirt Engineer on YouTube](https://www.youtube.com/@BlackShirtEngineer) · 📄 [Module 1 cheat sheet (PDF)](../cheatsheet.pdf)

## Learning like a student
Do a practice question → check the answer at the back of the book → see how far off you were → do the next one a bit differently. A model learns the same way, thousands or billions of times.

## The training loop
| Step | What happens |
|---|---|
| 1. **Guess** | Show the model an example (a photo). It guesses: "cat". |
| 2. **Check** | Compare with the right answer (the label): it was a dog. |
| 3. **Adjust** | Nudge the model's numbers a little, so it leans towards "dog" next time. |
| 4. **Repeat** | Next example. Again and again. |

At the start the model guesses at random. After enough rounds, it gets good. That's all "learning" means for a machine.

## Loss: how wrong was the guess?
**Loss** is a number for how wrong the model is. Big loss = very wrong, small loss = nearly right.
Training = making the loss go **down**. When the line flattens, the model has learned about as much as it can from that data.

## Data decides everything
- A few blurry examples → the model learns badly.
- Lots of clear, varied examples → it learns well.
- Only brown dogs in the data → it may never recognise a white one.

**Garbage in, garbage out.**

## Try it yourself: train a model in 2 minutes
1. Open [Teachable Machine](https://teachablemachine.withgoogle.com/) → Get started → **Image Project** → Standard image model.
2. Rename the classes **Cat** and **Dog**.
3. Upload **5 photos** of each. Click **Train Model**, then test with cat and dog photos it has never seen (switch Input to **File**).
4. Upload about **50 photos** of each. Train again and test the same photos. Much more confident.
5. Click **Advanced → Under the hood** to see the loss going down during training.

No photos? Free cat and dog photos: the [Microsoft cats vs dogs dataset](https://huggingface.co/datasets/microsoft/cats_vs_dogs).

Same model, more data, better results.

## Word of the day: training data
The **examples a model learns from**, like those cat and dog photos. Bad data in, bad model out.

**Comment on the video:** what would you train your own model to recognise?

---
[← Episode 5](../ep05/) · [Module 1](../) · [Next: Episode 7 →](../ep07/)
