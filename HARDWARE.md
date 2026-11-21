# PROJECT CHIMERA — Hardware

**Prices checked 21 November 2026 (US).** A memory shortage driven by AI demand has
roughly doubled graphics card and RAM prices this year, and prices change daily —
re-check before buying.

---

## Rule of thumb

The neurons live on the **graphics card**, so its **memory decides how big the brain can
be**. It must be **NVIDIA** (the brain-simulation tools — GeNN, Brian2CUDA — run on
NVIDIA). The processor, RAM type and everything else can be older and cheaper.

| Graphics card memory | Roughly fits |
|---|---|
| 2 GB | Fly-sized starter brain, ~100,000 neurons |
| 8 GB | ~250,000 neurons |
| 12 GB | Close to the full 500,000-neuron chimera, little room to grow |
| 16 GB | Full 500,000-neuron chimera with room to grow |

---

## Machines the owner already has

| Machine | Specs | Role |
|---|---|---|
| **Laptop** (Lenovo 20VE) | Intel i7-1165G7 (4 cores / 8 threads), 7.8 GB RAM, NVIDIA MX450 2 GB, built-in webcam + mic + speaker. C: drive almost full (4 GB free); Y: has ~74 GB free | **Monitoring screen.** Could also run a fly-sized starter. Put big files on Y:, not C: |
| **Office PC** | 14th-gen Intel i7 (written as "14FK" — likely i7-14700F/KF, 20 cores / 28 threads), 16 GB RAM, NVIDIA RTX 5050 8 GB. No camera, mic or speaker | Could host ~250,000 neurons today. Also used for gaming/streaming — the brain must hibernate while the GPU is used for games |

### Ruled out as the brain's computer

| Device | Why not |
|---|---|
| **Raspberry Pi 5** | Slower than the laptop and has no NVIDIA graphics card |
| **PlayStation 2** | 32 MB RAM and a ~300 MHz processor — about 250× less memory than the office PC's graphics card and well over 1,000× less computing power. A fruit-fly brain alone needs ~50 million connections; a PS2 could hold a few thousand neurons at most. It *could* run the 302-neuron worm *C. elegans* as a fun side experiment (it can run Linux, and had a USB camera — the EyeToy — and USB headsets) |

---

## Dedicated brain PC — two builds

| Part | Starter | Best value |
|---|---|---|
| Graphics card | Used RTX 3060 12 GB (~$300) | RTX 5060 Ti 16 GB (~$800 new, ~$680 used) |
| Processor | AMD Ryzen 7 5700X, 8 cores / 16 threads (~$150) | same |
| Motherboard | B550 **without Wi-Fi / Bluetooth** (~$110) | same |
| RAM | 32 GB DDR4 (~$210) | same |
| System drive | 500 GB SSD (~$70) | same |
| **Mind space** | Separate 1 TB SSD used only for its mind (~$130) | same |
| Power supply | 650 W, 80+ Gold (~$90) | same |
| Case | Quiet case with good airflow (~$70) | same |
| **Total** | **~$1,100–1,250** | **~$1,500–1,700** |
| Brain size | Close to the full chimera, little room to grow | Full chimera with room to grow |

GPU, RAM and SSD prices are from trackers; the other parts are typical estimates.

**Smart path:** buy the Starter now; later swap only the graphics card for a 16 GB one.

**Why these choices**
- **DDR4 instead of DDR5:** 32 GB of DDR5 is ~$400–500 right now vs ~$200–230 for DDR4. The
  brain lives on the graphics card and won't notice.
- **Not a used RTX 3090 (24 GB):** ideal, but ~$1,400–1,650 used right now.
- **Not an RTX 5070:** about the same price as the 5060 Ti 16 GB but only 12 GB — faster for
  games, worse for a brain.

---

## Extras (both builds)

| Item | Job | Cost |
|---|---|---|
| Webcam with built-in mic | Eyes + ears | ~$25–40 |
| Small speaker, or any wired earbuds in the headphone jack | Mouth | $0–15 |
| Raspberry Pi Pico + big arcade button | Feeder | ~$10 |
| Two USB-to-serial adapters (send wire only) | One-way monitor cable | ~$10–15 |
| Small UPS (battery backup) | Lets it save and sleep safely in a power cut | ~$70–100 |

Keyboard and monitor are only needed during setup — borrow the office PC's.

The camera doesn't need to be good: its eyes are blurry on purpose. If upgrading anything,
upgrade the **microphone** first — clear sound matters more for learning to speak.

### Eyes / ears / mouth options (if not buying a webcam)

| Option | Cost | Isolation |
|---|---|---|
| Buy a USB webcam with mic + small speaker | ~$35–40 | Best — fully offline |
| Borrow the laptop's camera, mic and speaker over a cable or home network | Free | Good, if the brain PC has no internet and can only talk to the laptop |
| Old Android phone as a USB webcam + mic (e.g. DroidCam) | Free | Best — USB only |

---

## Setup choices

- **No Wi-Fi / Bluetooth** on the motherboard. Install everything once over a network cable,
  then unplug it for good. Later body repairs go in by USB stick.
- **Ubuntu Linux:** free, brain-simulation tools are built for Linux first, no surprise update
  restarts.
- **Save its mind every hour and at bedtime,** not constantly (SSD wear).
- **Runs 24/7 at roughly 150–250 W** — check what that adds to the electricity bill.
- While it runs on a shared PC (before the dedicated build): block its program from the
  internet with a firewall rule; it hibernates when the PC is used for games or shut down.

---

## While saving up

- Black Friday is 27 November 2026 — watch for graphics card and SSD deals.
- A used gaming PC that already has an RTX 3060 12 GB sometimes costs less than the parts.
- These are US prices; local prices may differ.
- The brain can start growing on the office PC and move over later on its mind SSD.

---

## Price sources (checked 21 Nov 2026)

- TechSpot — GPU pricing Q4 2026: https://www.techspot.com/article/3192-gpu-pricing-q4-2026/
- BestValueGPU — RTX 5060 Ti 16GB: https://bestvaluegpu.com/history/new-and-used-rtx-5060-ti-16gb-price-history-and-specs/
- GetPCParts — used RTX 3060: https://www.getpcparts.com/market-prices/gpu-graphics-cards/rtx-3060
- GPUSold — used RTX 3090: https://gpusold.com/gpu/rtx-3090-24
- Pangoly — RTX 5070: https://pangoly.com/en/price-trends/vga/rtx-5070
- Pangoly — 32GB DDR5: https://pangoly.com/en/price-trends/ram/32gb-ddr5
- Pangoly — 32GB DDR4: https://pangoly.com/en/price-trends/ram/32gb-ddr4
- BottleneckPC — RAM deals: https://bottleneckpc.com/blog/best-ram-deals
- CheapestSSD — SSD price per TB: https://cheapestssd.com/
