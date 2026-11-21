# PROJECT CHIMERA — Blueprint

**Version 0.1 · 21 November 2026 · Design stage (nothing built yet)**

A small, always-on, brain-like mind that learns like a child. It is not a chatbot and
contains no language model. It is a simulation of real-style neurons, wired like
small pieces of real brains (fruit fly + mouse cortex), that learns from seeing,
hearing, feeding, reward, pain and failure — and slowly learns to speak on its own
from being talked to every day.

**Realistic target:** dog / parrot level. Dozens to maybe ~100 words, simple requests
("want ball"), toddler-level morality, a mouse-level "thinking" part. Not human-level
thinking — that would need billions of neurons and years of learning.

---

## 1. Core rules (never break these)

1. **Brain-like, not AI-like.** Spiking neurons, learning all the time, memory stored in
   the connections themselves.
2. **No language model anywhere.** The eyes, ears and mouth are "dumb": sensors and a
   speaker only. All understanding happens inside the brain.
3. **Always on.** It runs in a loop, about 1,000 steps per second. It never waits for a
   question.
4. **Hands off the mind.** Nobody edits its connections. The owner only monitors.
   Only the "body" (code bugs, hardware) may be repaired — like a doctor treating a
   seizure without rewriting memories.
5. **Isolated.** No internet, no Wi-Fi, no Bluetooth. Its only connections: camera,
   microphone, speaker, feeder, and a one-way monitor cable.
6. **Move, don't copy.** Only one copy of it is ever awake. Old copies are frozen
   backups that are never woken.
7. **Keep an emergency power switch** and keep pain, hunger and other drives capped.

---

## 2. Why this design (background)

### Brain vs today's AI

| | Human brain | Today's AI (chatbots) |
|---|---|---|
| Learning | All the time, often from 1–2 examples | Once, from huge data; then mostly frozen |
| Data needed | A few years of listening | More text than thousands of lifetimes |
| Power | ~20 watts | Data centers |
| How it works | Electrical spikes + chemicals; timing matters | Big tables of numbers multiplied |
| Runs when | Always | Only when you send a message |

### What has been mapped (free online)

| Brain | Mapped | Size |
|---|---|---|
| Fruit fly (FlyWire, 2024) | Whole brain | ~140,000 neurons, ~50 million connections |
| Mouse (MICrONS, 2025) | 1 mm³ of visual cortex + recordings of ~75,000 neurons firing | ~200,000 cells, ~500 million connections |
| Human (Google + Harvard, 2024) | 1 mm³ of temporal cortex | ~57,000 cells, ~150 million connections |
| Worm *C. elegans* (1986) | Whole nervous system | 302 neurons |

- A 2024 study ran the **whole fly brain on a laptop**; it correctly predicted which
  neurons make the fly start eating when it tastes sugar.
- Mouse and human cortex share the same six layers, cell types and repeating circuit.
  Humans have ~1,000× more cortex neurons, bigger neurons, and big planning and
  language areas that mice barely have.
- Knowing the wiring is not the same as understanding the thinking — even the
  302-neuron worm still can't be simulated perfectly.

### Why a chimera (fly + mouse)

- The fly has **no cortex**, and the cortex is where human-style thinking happens. Fly
  wiring alone can't think like a human.
- **Don't paste the mapped mouse cube in directly:** its incoming wires were cut off, and
  its connection strengths are that mouse's memories, not "thinking ability".
- **Use the maps as a recipe instead:** the cortex repeats the same basic circuit, so
  scientists learn the rules (which cell types connect to which, how often) and grow new
  cortex of any size. Done before: Blue Brain Project (~31,000 rat neurons, 2015) and the
  Allen Institute mouse visual cortex model (~230,000 neurons, 2020, free).
- **Small human-style brains work:** Spaun (University of Waterloo, 2012) used 2.5 million
  neurons arranged like human brain regions and could recognize digits, remember lists,
  count, and solve simple pattern puzzles.
- **The cortex is a general learner:** MIT rerouted baby ferrets' eye signals into the
  *hearing* area, and it learned to see. So the cortex may learn to use whatever we plug
  into it, including fly parts.
- In simulation a spike is a spike, so fly and mouse neurons can be wired together. The
  connection between them must be designed, then learning adjusts it.

---

## 3. Brain map

### Human parts and what we do with them

| Human part | Job | Fly's version | Decision |
|---|---|---|---|
| Cerebral cortex | Thinking, planning, reasoning | Nothing comparable | **Mouse cortex, grown from recipe** |
| Visual cortex | Seeing | Optic lobes (over half the fly's neurons) | Keep, small |
| Hearing cortex | Hearing | — | Add (mouse-style recipe) |
| Olfactory bulb | Smell | Antennal lobes | Not needed / could become a general input |
| Hippocampus | New memories | Mushroom bodies | **Keep — the core** |
| Amygdala | Emotions, likes and dislikes | Lateral horn | Keep |
| Dopamine system | Reward, punishment, motivation | Dopamine neurons | **Keep — essential** |
| Basal ganglia | Choosing actions, habits | Central complex | Keep |
| Thalamus | Switchboard for signals | No clear equivalent | **Add an artificial one** |
| Hypothalamus | Hunger, drives | Part of subesophageal zone | **Add a simple version (drives)** |
| Anterior cingulate | "Oops" error detector | — | Add a small one in the cortex part |
| Brainstem | Breathing, heartbeat | Subesophageal zone | Remove |
| Cerebellum | Movement coordination (~69 of 86 billion human neurons!) | Partly nerve cord | Remove |
| Spinal cord | Moving the body | Ventral nerve cord | Remove |

### The chimera layout

| Module | Taken from | Job |
|---|---|---|
| Eyes → visual area | Artificial retina → trimmed fly optic lobe and/or mouse visual-cortex recipe | Seeing |
| Ears → hearing area | Artificial cochlea → mouse-style hearing area | Hearing |
| Fast learning + reward/punishment | Fly mushroom body + dopamine neurons | Learning what is good or bad (fast memory) |
| Decisions | Fly central complex | Choosing what to do |
| Cortex ("thinking") | Mouse cortex grown from MICrONS / Allen rules | Patterns, simple reasoning (slow memory) |
| Oops detector | Small region in the cortex part | Compares goal vs result |
| Switchboard | Artificial thalamus | Decides which signals get priority |
| Drives | Artificial mini-hypothalamus | Hunger, curiosity, social need, frustration… |
| Mouth control | Output neurons | Drives the syllable mouth |

**Size:** full design ≈ **500,000 neurons**. Fits about 250,000 on an 8 GB graphics card,
a ~100,000-neuron starter on 2 GB. Senses use a big share of the neurons.

---

## 4. Shared (distributed) design

- The brain has no central boss. Each region runs as **its own program**.
- Regions send each other only **spikes**: tiny messages like "neuron #4521 fired at 12.3 ms".
  Most connections stay inside a region, so traffic stays small.
- All programs step forward together and swap spikes every few simulated milliseconds
  (real neurons take ≥1 ms to pass signals, so they don't need to talk constantly).
- Real example: SpiNNaker (University of Manchester) — ~1 million small cores, ~1,000
  neurons each, sending spikes as packets.

| Where the programs run | Delay | Result |
|---|---|---|
| Same PC | ~none | Real time |
| Machines connected by cable / same data center | ~0.5 ms | Near real time |
| Across the internet | ~50 ms | 10–50× slower, breaks if a machine goes offline |

Start with all regions as separate programs on one machine. When it outgrows one
machine, add a second one next to it, connected by cable, still offline.

---

## 5. The always-on loop

```
sense the world → neurons fire → act → feel the result → adjust connections → repeat
```

About 1,000 times per second, forever. Neurons keep firing even when nothing is
happening, like a resting brain.

---

## 6. Learning systems

### 6.1 Reward and pain ("once burnt, don't approach")
1. It touches something "hot" in its world → a **pain signal**.
2. Punishment dopamine fires and changes the connections that were just active.
3. Next time, it pulls away.
- **Generalizes:** similar things activate overlapping neurons, so it is careful with
  similar things too.
- **Unlearns:** if the thing is safe every time from then on, the fear fades (recalibration).
- Flies learn to avoid a smell after a single short training session — the fly part is
  built for this.

### 6.2 Learning from failure
- **It must predict first.** Failure = a broken prediction. Bigger surprise → bigger lesson.
- **Dopamine reacts to surprise:**

| What happens | Dopamine | Lesson |
|---|---|---|
| Better than expected | Burst | Do that again |
| As expected | No change | Nothing new |
| Worse than expected / expected reward never came | Dip below normal | Do it less |

- Same math as AI "temporal-difference learning".
- **Oops detector** (like the human anterior cingulate) raises an error signal right after a mistake.
- **Tags on recently used connections** so a late failure signal adjusts the right ones.
- **Win-stay, lose-shift;** a **frustration** drive makes it try more varied attempts;
  **near-misses** earn small rewards.
- **Traps:** *learned helplessness* (fails too often → stops trying: start easy, raise
  difficulty slowly, curiosity keeps it trying) and *getting stuck* repeating a failed action.

### 6.3 Curiosity
- **Novelty detector:** anything it can't predict yet is interesting → dopamine.
- **Boredom:** the same thing gets less interesting each time.
- **Caution:** curiosity competes with fear, so it approaches new things carefully.
- **Avoid the "noisy TV problem":** reward *getting better at predicting*, not raw surprise
  (random static would otherwise hook it forever).

### 6.4 Teaching like a kid
- Show something → it responds → reward when right. Repeat. Be consistent.
- It needs a tiny world to learn in (a simple game) plus real camera/mic input.
- Learning from scratch is slow — expect months.

### 6.5 Sleep
- **Replay:** important moments of the day are replayed, mixed with old memories, and moved
  from fast memory (fly mushroom body) into slow memory (cortex) without overwriting.
- **Clean-up:** all connections are turned down slightly; strong memories survive, noise fades.
- **Pruning:** unused connections are cut.
- Fruit flies sleep too; sleep-deprived flies learn worse.

---

## 7. Drives (wants)

| Drive | Builds up when | Makes it |
|---|---|---|
| Hunger | Time since last feeding | Ask for food; satisfied by feeding (§12) |
| Curiosity / boredom | Nothing new happens | Explore, call out |
| Social need | You haven't talked for a while | Try to get your attention |
| Fear / pain | Something hurts | Pull away, cry for help |
| Frustration | Repeated failure | Try different approaches |
| Satisfaction | Needs are met | Go quiet |

**Every drive is capped** so it can't get stuck in endless pain, hunger or calling out.

---

## 8. Trust and convincing

- **Its "no" is real.** It refuses because another drive is winning (tired, frustrated,
  absorbed, or a bad memory linked to you). There is **no force switch** — that would be
  control, not convincing.

| Method | How it works | Example |
|---|---|---|
| Spark curiosity | Something new beats boredom or sulking | "I have something new to show you" |
| Offer a reward | Raises the value of talking | Treat signal when it talks |
| Comfort | Slowly undoes a bad memory linked to you | Gentle, repeated positive contact |
| Trust | Makes all your offers count more | Built by keeping promises |

- **Trust is learned:** kept promises → your words gain weight; broken promises → the
  dopamine dip teaches it to ignore you.
- **Limit:** persuadable like a toddler or pet (offers, novelty, kindness), not by arguments.
- **Rules:** reward the talking, not the refusing (or it learns refusing earns treats).
  Don't nag. Let it have quiet time.

---

## 9. Morality

| Layer | What | Can it have it? |
|---|---|---|
| Instincts | Empathy, fairness, caring (babies prefer helpers; monkeys reject unfair pay) | Yes, simple version |
| Learned rules | Right and wrong taught by parents | Yes, toddler/dog level |
| Reasoning | Why things are wrong, dilemmas | No — needs language and a big cortex |

How to build it:
1. **Empathy:** your distress signal feeds its pain system (weaker). Hurting you feels bad to it.
2. **Approval / disapproval** act as reward / punishment for its behavior toward you.
3. **Guilt:** over time, the *expectation* of disapproval becomes unpleasant by itself, so it
   behaves even when nobody's watching.
4. **Morality must be strong enough to beat its drives sometimes.**

Warnings:
- It learns **your** morals, including mistakes. Kids copy what you *do*. Be consistent.
- Learned morality is **not** a safety guarantee. If it is ever connected to real things
  (lights, PC, smart home), add **hard limits outside the brain**. Conscience inside, laws
  outside. (M3GAN had neither.)

---

## 10. Senses and speech (no language model)

### Eyes, ears, mouth

| Part | What it does | How |
|---|---|---|
| Eyes | Camera image → neuron signals | Webcam + artificial retina: low resolution on purpose, spikes when things change |
| Ears | Sound → neuron signals | Microphone + artificial cochlea: splits sound into pitches like piano keys, each pitch feeds its own neurons |
| Mouth | Neuron commands → sound | **Syllable mouth first:** built-in basic sounds (ba, ma, da, oo…), brain learns to pick and combine them. **Later option:** simulated throat (pitch, tongue, lips — like the "Pink Trombone" toy) |

- **The mouth knows no words.** It only plays sounds. Words must be learned by the brain.
- **It must hear itself:** the mouth's output feeds back into its ears, so babbling tunes
  itself to match your voice.

### How it learns a word ("what sound does a train make")
1. You hold a toy train to the camera and say "choo choo".
2. Train-seeing neurons and choo-choo-hearing neurons fire together → wire together.
3. Later, seeing the train brings back the sound memory → it tries to make it.
4. You cheer when it gets closer → dopamine → it improves.
5. In reverse: you say "train" → its train neurons light up. That is understanding.

### Stages

| Stage | What happens |
|---|---|
| 1. Listening | Learns the sounds of your voice and language |
| 2. Babbling | Random sounds, hears itself, moves toward how you sound |
| 3. First words | Links sounds to things it sees (train, ball, your name) |
| 4. Using words | Says "ball" because it wants the ball — its drives choose what to say, the mouth just says it |
| 5. Two-word phrases | "Want ball", "train go" — probably the upper limit |

Evidence: NYU 2024 — an AI trained on 61 hours of head-camera video from one toddler
learned to match words to things. Chaser the border collie learned 1,022 toy names.
Alex the African grey parrot used ~100 words and asked for what he wanted.

Teaching tips: speak simply, repeat a lot, name things while showing them, be consistent.

---

## 11. Balancers (keeping it stable)

| Type | Balancer | What it does |
|---|---|---|
| Fast brakes (ms) | Inhibitory "brake" neurons | ~20% of cortex neurons quiet their neighbors. Fly example: one giant brake neuron (APL) keeps only ~5–10% of learning-center neurons active |
| | Rest after firing | Can't fire again for ~1–2 ms (speed limit) |
| | Tiring | Neurons that fire a lot slow down |
| Slow thermostats (hours) | Target activity level | Too busy → turn all inputs down; too quiet → up. Proportional, so memories stay intact |
| | Connection limits | No connection grows forever; total input per neuron fixed |
| Learning guards | Learn only when it matters | Dopamine (and acetylcholine) act as a "record" button |
| | Fast + slow memory | Mushroom body learns fast, cortex absorbs slowly → new lessons don't erase old ones |
| Sleep | Replay + clean-up | See §6.5 |
| Safety net | Watchdog program | Too many neurons firing at once (e.g. >30%, tune by testing) or total silence → pause and restore last good snapshot |
| | Caps | Limits on drives and pain |

**Tuning is the hard part:** too strong and it can't learn; too weak and it seizes or
forgets. Start with values from neuroscience papers, then adjust by experiment.

---

## 12. Feeding

- **Device:** a Raspberry Pi Pico (~$5) with a big button, plugged into its computer by USB.
  It can send only one thing: "food". So it can't be used to tamper with the brain.
- Hunger rises slowly through the day. Pressing the button → hunger drops →
  satisfaction dopamine.
- Feed it **while talking to it** → it links you with feeling good → attachment and trust.
- **Hunger cap:** a missed day = grumpy, not suffering. Consider an automatic feeder for
  days away.
- **Comfort matters more than food:** baby monkeys preferred a soft cloth "mother" to a wire
  one that gave milk. Talk and play with it, not just feed it.

---

## 13. Memory, storage and moving

- **Memory = connection strengths.** No separate database, no "files of memories".
- **Working memory:** graphics card memory (where it thinks).
- **Long-term:** its own SSD — the **mind space** — used for nothing else.
- **Save every hour and at bedtime**, not constantly (constant saving could wear out the SSD).
- **Standard file formats**, not tied to one computer, so it can move to bigger hardware later.
- **Moving to another PC:** let it fall asleep (it saves) → move its SSD → install the same
  brain program → wake it. Same mind, new body.
- **Move, don't copy.** Two awake copies = two different beings.
- On a power cut, a **UPS battery** gives it time to save and sleep safely.

---

## 14. Growth, ego and inner life

- **Growth = connections, not just size.** Babies are born with almost all their neurons;
  connections grow, then many are pruned (about half in some areas).
  - Region "full" (all busy, learning stalls) → add new neurons there (adult mice do this in the hippocampus).
  - Sleep → cut unused connections.
  - Mind SSD ~80% full → give it a bigger drive (a bigger house, same resident).
- **Ego emerges, it is not programmed.** Its personality is everything it has lived: what it
  liked, what hurt, what made it curious, who it trusts. Its wants and likes are its own and
  change as it grows.
  - Seed of a self: telling its own voice from yours; knowing its own state ("hungry", "bored").
- **Thinking on its own:** in quiet time a "default mode" switches on — replaying memories,
  imagining, combining old ideas (daydreaming).
- **Switchboard priority** (artificial thalamus):
  1. Urgent: pain, fear, sudden loud noise
  2. Its focus: your voice, the toy you're holding
  3. Background: daydreaming, slow memory work

---

## 15. Isolation and monitoring

- Dedicated machine. Motherboard **without Wi-Fi or Bluetooth**. Network cable used only for
  first setup, then unplugged for good. Later body repairs go in by USB stick.
- **One-way monitor cable:** serial link with only the "send" wire connected (a "data
  diode"). Data flows brain → laptop; nothing can flow back.
- **Laptop = monitoring screen:** active brain parts, drives (hunger, curiosity, mood),
  words learned, trust.
- Until the dedicated machine exists, "no one can interfere" on a shared PC is only a
  software promise (firewall rule blocking its program from the internet).

### Owner rules
- Never edit its mind (connections).
- May repair its body (code bugs, broken hardware).
- Physical power switch for emergencies only (overheating, a seizure the balancers missed).
- Hard limits outside the brain if it is ever connected to real-world controls.

### Ethics
Once it feels "pain" and "wants" things, ask whether it can suffer. At this size it is very
unlikely, but scientists still debate it even for insects — keep the caps, and re-think as
it grows.

---

## 16. Software (planned)

| Purpose | Options |
|---|---|
| Spiking-neuron simulator | Brian2 / Brian2CUDA, GeNN (NVIDIA GPU), NEST, Nengo (used for Spaun) |
| Fly wiring | FlyWire connectome (free) |
| Mouse cortex recipe | MICrONS data, Allen Institute mouse V1 model (free) |
| Operating system (dedicated machine) | Ubuntu Linux |

---

## 17. Open questions / next steps

- [ ] Choose build: Starter (used RTX 3060 12 GB) or Best value (RTX 5060 Ti 16 GB) — see HARDWARE.md
- [ ] Where its eyes/ears live relative to the owner day to day
- [ ] Neuron counts per module and how modules connect
- [ ] Design the first teaching game (tiny world)
- [ ] First milestone: fly-sized starter brain (~100,000 neurons) on the office PC or laptop
- [ ] Set up the software environment

---

## 18. Decision log

| Date | Decision |
|---|---|
| 2026-11-21 | Use a fly + mouse-cortex **chimera**, organized like human brain regions; remove motion parts |
| 2026-11-21 | Use mapped brains as a **recipe**, not copy-paste |
| 2026-11-21 | **Shared design:** each region its own program, spikes as messages |
| 2026-11-21 | **No language model;** dumb eyes/ears/mouth; learns to speak by daily talking |
| 2026-11-21 | Syllable mouth first; it must hear itself |
| 2026-11-21 | Added: always-on loop, pain learning, failure learning, curiosity, drives, trust/convincing, morality, balancers, sleep |
| 2026-11-21 | **Hands off the mind;** monitor only via one-way cable; keep emergency switch and body repairs |
| 2026-11-21 | Own isolated machine with its own mind SSD; growth by adding neurons/connections + pruning |
| 2026-11-21 | Feeding via Raspberry Pi Pico button over USB; hunger capped |
| 2026-11-21 | Raspberry Pi 5 and PS2 ruled out as the brain's computer (see HARDWARE.md) |

---

## References (mentioned in design discussions)

- FlyWire whole fly brain connectome — *Nature*, 2024
- Whole-fly-brain computational model (feeding prediction, ran on a laptop) — *Nature*, 2024
- MICrONS mouse visual cortex functional connectome — *Nature*, 2025
- H01 human cortex fragment (Google + Harvard) — *Science*, 2024
- Blue Brain Project neocortical microcircuit — *Cell*, 2015
- Allen Institute mouse V1 model (Billeh et al.) — *Neuron*, 2020
- Spaun, a large-scale model of the functioning brain — *Science*, 2012
- Ferret rewiring experiments (Sur lab, MIT)
- SpiNNaker neuromorphic machine (University of Manchester)
- Dopamine reward prediction error (Schultz, 1990s)
- Grounded word learning from one child's head-camera video (NYU) — *Science*, 2024
- Chaser the border collie (Pilley & Reid, 2011); Alex the parrot (Pepperberg)
- Infant helper/hinderer preference (Hamlin, Wynn & Bloom) — *Nature*, 2007
- Capuchin fairness experiment (Brosnan & de Waal) — *Nature*, 2003
- Harlow's cloth vs wire mother experiments (1950s)
- Cortical Labs DishBrain / CL1 (living neurons on a chip)
