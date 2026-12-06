# Real-Time Risk Rule What-If & False-Positive Replay Sandbox (Concept for Sardine)

> I've been following Sardine's work on device intelligence and real-time payment fraud prevention, and having built risk/payments tooling at a fintech startup, I know how hard it is to tighten velocity or device rules without spiking false declines for good users. So I built a quick what-if rule replay sandbox on sample transactions showing live fraud catch rate vs false-positive impact before publishing a rule. Would love to hear what you think!

**Unofficial concept by Khushboo Malik** — runs entirely on hard-coded sample data in plain HTML/CSS/JS.

## What it shows
- **Live threshold sliders**: tune block/review score floors, 1-hour velocity caps, remote-desktop auto-block, and high-value new-payee flags.
- **Instant replay metrics**: computes fraud catch rate, false declines on legitimate users, fraud loss prevented, and manual ops review queue size in real time.
- **Explainable verdict traces**: shows the exact triggered rules for every payment event.
