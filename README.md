# Shoe Store: Model vs Model

I gave two models the same prompt and kept out of their way. Build a shoe store set in 2047. It has to feel alive, with a countdown, a live feed and shoes you can tilt around. It also needs a cute AI agent floating in the corner who can actually do things in the shop: filter products, recommend a pair, put it in your cart, swap the hero shoe, run a little tour. Fourteen products minimum. No build step, no backend, because I wanted to judge the website, not the plumbing.

Both models worked alone. Neither was allowed to look in the other one's folder. What follows is what each of them shipped, with screenshots I took by clicking through the finished sites myself.

| | Muse Ember 1.1 Free | DeepSeek V4.1 Flash Free |
|---|---|---|
| Brand in the site | ORBITSTRIDE 2047 | KINETIQ |
| Agent | Nova | Pip |
| Files, size | 4 files, about 103 KB | 10 files, about 441 KB |
| External requests | Google Fonts | none, fonts are in the repo |

My honest first impression: Pip is the better concierge (it remembers your size mid-chat, which Nova does not), and DeepSeek delivered the stricter offline build. Muse delivered the smaller codebase, and if I had to maintain one of these next month I would pick ORBITSTRIDE. Its shoe drawings are plainer, though. KINETIQ's quick view looks better than anything Muse made, and I checked that twice because I wanted it to be wrong.

One fairness problem with my own test: DeepSeek was taking longer, so I told it to hurry up and wrap up. Muse got a quiet, uninterrupted run. Timing aside, both sites do everything the brief asked for. The longer notes, including where I think each one fell short, are in [COMPARISON.md](COMPARISON.md). I took the numeric scores out of that file. Twenty minutes of clicking is not measuring anything to a half point.

## Screenshots

### Muse: ORBITSTRIDE

The hero, and the catalogue underneath it. Fourteen shoes, all drawn as inline SVG, so the page works with the network unplugged except for fonts.

![ORBITSTRIDE hero](docs/screenshots/orbitstride-2047.jpg)

![ORBITSTRIDE shop with 14 shoes and category filters](docs/screenshots/orbitstride-shop.jpg)

Quick view asks for a size before it will add anything, which I tested by trying not to pick one. The cart shot is seconds after adding the AEROLACE X1 in US 9; Nova left that speech bubble about socks from 2048 unprompted, which made me laugh and slightly trust her.

![ORBITSTRIDE quick view for AEROLACE X1](docs/screenshots/orbitstride-quick-view.jpg)

![ORBITSTRIDE cart with AEROLACE X1 US 9 and free shipping unlocked](docs/screenshots/orbitstride-cart.jpg)

And Nova doing the actual job: I clicked 'Show me runners' and she filtered the shop from 14 pairs down to 4, then put recommendation cards inside the chat with Add buttons.

![Nova chat filtering the shop to runners with in-chat cards](docs/screenshots/orbitstride-agent.jpg)

### DeepSeek: KINETIQ

KINETIQ spends its effort where you look first. The hero shoe, the floor, and this quick view are all more polished than Muse's versions. The trade is weight: self-hosted fonts and a bigger stylesheet get you to 441 KB.

![KINETIQ hero](docs/screenshots/kinetiq.jpg)

![KINETIQ shop floor with 14 pairs](docs/screenshots/kinetiq-shop.jpg)

![KINETIQ quick view for Aero Loop 01 with colourways and size grid](docs/screenshots/kinetiq-quick-view.jpg)

The bag already had three items in it when I shot this, leftovers in the browser profile from earlier testing. I left the shot as it was rather than staging a cleaner one. Subtotal is $692 if you are counting.

![KINETIQ bag drawer with three items and checkout button](docs/screenshots/kinetiq-cart.jpg)

Pip, mid-recommendation. It pulled two pairs from the shelf and gave each a View and an Add button right in the chat. Nova does this too, but Pip's extra trick is remembering the size you mentioned earlier in the conversation.

![Pip chat recommending Gravity Well and Luna Tread in-chat](docs/screenshots/kinetiq-agent.jpg)

## Run it yourself

```bash
git clone https://github.com/krshforever/model-vs-model.git
cd model-vs-model/muse-ember && python3 -m http.server 8000
# second terminal:
cd model-vs-model/deepseek-1017 && python3 -m http.server 8001
```

Then open http://localhost:8000 and http://localhost:8001. To open either one on your phone, start the server with `--bind 0.0.0.0` and use your machine's LAN address (printed by `hostname -I`) in the phone browser instead of localhost. The sites are plain HTML, CSS and JS. There is nothing to install.

Each folder has its own README with the site's feature list and the agent commands worth trying. The short version: open the chat, ask for runners under a price, and add the recommendation without touching the shop grid. That was the whole point of the exercise and both agents pass it.

## What is in here

```text
muse-ember/        Muse entry: index.html, styles.css, app.js
deepseek-1017/     DeepSeek entry: index.html, css/, js/, assets/fonts/
docs/screenshots/  the ten shots above
COMPARISON.md      my longer notes on both builds
```

No real shop exists behind any of this. Checkout, orders and stock counts are demos with invented numbers, and both agents are rule-based scripts, not language models. That was the deal in the brief: no API keys, everything runs locally.

I have not added a license file yet. Treat the code as look-and-run for now, and ask me before reusing it. The fonts in the DeepSeek folder are SIL Open Font License families (Archivo, Instrument Serif, JetBrains Mono) shipped as woff2.
