# Episode 7 · Neural networks explained simply

**Module 1: How AI works** · [module page](../) · *Black Shirt Engineer · Naveen · free to download and share*

📺 Video: [Watch this episode on YouTube](https://youtu.be/p4KYZAsTaYE) · 📄 [Module 1 cheat sheet (PDF)](../cheatsheet.pdf)

Face unlock, Google Translate, ChatGPT: they all run on a **neural network**. It sounds complicated. It isn't. Build one up from a single piece.

## One neuron: a tiny decision-maker
Should I go to the beach today? Check three things, each with its own importance (its **weight**):

| Input | Weight | Today | Another day |
|---|---|---|---|
| ☀️ Sunny? | 3 | yes (1) | yes (1) |
| 📅 Weekend? | 2 | yes (1) | yes (1) |
| 🔥 Too hot? | −4 | no (0) | yes (1) |
| **Total** | | 3 + 2 = **5** | 3 + 2 − 4 = **1** |
| **Cut-off: 4 or more → go** | | 🏖️ **GO** | 🏠 **STAY** |

That's all a neuron does: **inputs × weights → add them up → check the cut-off → answer.**

## From one neuron to layers
One neuron makes one small decision. Connect thousands of them in **layers**. To spot a cat in a photo:

| Layer | What it finds |
|---|---|
| **Input layer** | The photo's pixels: thousands of numbers |
| **Hidden layer 1** | Edges and lines |
| **Hidden layer 2** | Shapes: curves, circles, triangles |
| **Hidden layer 3** | Parts: an eye, an ear, a nose |
| **Output layer** | The answer: cat 97%, dog 3% |

Nobody told it to look for ears. It figured that out during training.

## Weights: where the learning lives
Every line between two neurons has a **weight**, one dial.
- Thick line: strong, "this matters".
- Thin line: weak, "ignore this".
- Negative (orange in the demo): "this is a sign it's *not* a cat".

A brand-new network has random dials and is useless. Training sets them: the network guesses, it's wrong, and the blame is passed **backwards** from the answer, layer by layer, and every dial turns a tiny bit. Repeat for thousands of examples.

**Learning = setting the weights.**

## Why "deep" learning?
"Deep" just means **many hidden layers**. A few layers learn simple patterns. Many layers learn complicated ones: faces, voices, language.
A small network has a few thousand weights. Large language models have **billions**, which is why they need so much data and computing power.

## The coffee board
300 people each taste a cup of coffee: good or bad. Describe every cup with 2 numbers: **how hot** and **how much sugar**. Each cup becomes one dot on a board: blue = good, orange = bad.
The good coffee sits in the middle, with bad coffee all around it.
- **One neuron = one straight line = one rule** ("hotter than this is good"). It gets half the cups wrong.
- **Four neurons = four rules**: not too cold, not too hot, not too bitter, not too sweet. Together they box in the good zone.

A photo works the same way, just with more numbers: every pixel is one number.

## Try it yourself (free, no login)
**1. Watch a network learn:** [TensorFlow Playground, the coffee setup from the video](https://playground.tensorflow.org/#activation=tanh&batchSize=10&learningRate=0.03&regularizationRate=0&noise=0&seed=0.5&showTestData=false&discretize=false&percTrainData=50&x=true&y=true&xTimesY=false&xSquared=false&ySquared=false&cosX=false&sinX=false&cosY=false&sinY=false&collectStats=false&problem=classification&initZero=false&hideText=false&dataset=circle&networkShape=4)
1. Press **Play** (top left). Watch the background bend around the blue dots.
2. Watch **Test loss** (how wrong it is) drop towards 0. Then pause.
3. The lines between neurons are the weights: thick = strong, blue = positive, orange = negative.
4. Hover over each of the 4 neurons: each one learned roughly one straight line.

**2. Draw a number:** [3D digit reader by Adam Harley](https://adamharley.com/nn_vis/mlp/3d.html)
1. Draw a neat **7**, half the box, in the middle. First guess: 7.
2. Look at the layers: 784 pixels (28 × 28) → 300 neurons → 100 neurons → 10 answers (0–9).
3. Clear it and draw a **huge 7** touching all four edges. It often gets it wrong.

Why? It only learned from small, neat, centred numbers. **A network only knows what it was trained on.**

## Word of the day: parameters
**All the numbers inside a model that get set during training**: mostly the weights, plus each neuron's cut-off (the **bias**, like the "4" in the beach example).

| Model | Parameters |
|---|---|
| The coffee network | 17 |
| The digit reader | about 266,000 |
| Llama 3 **8B** | 8 billion ("B" = billion) |
| The biggest chatbots | believed to be hundreds of billions |

- More parameters can learn more complicated things, but take more memory: an 8B model needs about 16 GB just to load.
- Bigger isn't automatically smarter: today's 8B models beat a 175B model from 2020, thanks to better training and better data.

**Comment on the video:** if one neuron in a face-unlock network looks for something, what do you think it looks for?

---
[← Episode 6](../ep06/) · [Module 1](../) · [Next: Episode 8 →](../ep08/)
