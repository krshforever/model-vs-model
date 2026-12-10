# Comparing the two builds

I should say upfront how this comparison was made, because it is not a lab test. I wrote one brief, gave it to both models word for word, and told each one not to open the other's folder. After they finished I ran a syntax check on every JavaScript file, served both sites, and clicked through the main flows myself: filtering, quick view, size gate, cart, checkout, and the chat agent doing something real. The screenshots in the README come from those clicks.

There is also an unfair bit in how I ran it. DeepSeek's build was slower, so at some point I told it to finish fast and stop polishing. Muse never got that message. I do not think it changed what either site can do, but if you care about build speed, my test will not tell you much.

## What both of them got right

Fourteen products each, with category filters, text search, sorting, a size filter, working quick views and a cart that survives a reload. Both checkouts produce a fake order number and clear the bag. Both agents greet you unprompted after a few seconds, understand budget asks like 'under $200', filter the shop from chat, and add a shoe to your cart from inside the conversation. Honestly, the overlap is the story: given the same constraints, two different models converged on almost the same shop.

## Where they differ

| | ORBITSTRIDE (Muse) | KINETIQ (DeepSeek) |
|---|---|---|
| Files | 4 | 10 |
| Total size | about 103 KB | about 441 KB |
| External requests | Google Fonts | none |
| Agent moods | 3 states | 5 states, plus size memory |

Kinetiq is the more finished object. Its quick view looks like a product page from a real brand, Pip remembers your size, and because the fonts are self-hosted the whole site works offline with nothing fetched. The cost is bulk. There is a lot of CSS in there, and the JavaScript is split across three files totalling roughly 2,400 lines. None of that is bad, it is just more surface for things to break in.

Orbitstride is the one I would rather inherit. One JavaScript file, one stylesheet, everything in four files. It loses on two specific things: the shoe drawings are simpler and a bit flat next to KINETIQ's, and it loads Google Fonts, so 'works offline' comes with a small asterisk. If I were extending this for a week, starting from Muse's folder would hurt less.

## The agents, briefly

Nova has the cleaner quiz. Budget, then mission, then a pick, and she reacts when you subscribe or check out. Pip has the better memory and, to my eye, the better personality; it also has more ways to be wrong, because it tries to infer what you meant. Both are rule-based, so unusual phrasing gets you a polite fallback from either of them. Neither will surprise you with language understanding, and the brief never asked them to.

I went back and forth on a winner for a while. If the question is 'which site would I rather show someone', KINETIQ. If the question is 'which folder do I open on Monday morning', ORBITSTRIDE. The repo README says the same thing in fewer words; this file exists so the reasoning is here when I forget why I picked either.

## Things I do not fully trust about this comparison

Design is the obvious one. I judged the look from screenshots and the CSS, which is not the same as using both sites cold on a phone for a week. The self-reported test results from each agent also bias the feature claims, though I re-ran the important flows myself. And the scores I gave in earlier drafts of this file were false precision. A 9.5 out of 10 for an agent I used for twenty minutes would have been pretending. I removed them.

Prices, stock levels, reviews and order numbers are invented in both sites. Checkout is a demo with a fake card number. Nothing here connects to a payment processor, a warehouse, or a real shoe.
