# Outfit Tree

**See every outfit a piece of clothing unlocks.** A wardrobe that works like a game character screen, so I buy less and wear more.

<p><img src="preview/02-closest-picture.png" width="820" alt="Wardrobe: camel overcoat, black mock neck, indigo jeans and black Chelsea boots, scored 9.0. The closest picture shows the same overcoat with black jeans, and a small note says so"></p>

## Why I built it

I was buying clothes piece by piece without knowing what goes with what. Two books, *Essentialism* and *Goodbye, Things*, made me want the opposite: a small wardrobe where a few pieces make many outfits.

## Two editions

### Web edition (any browser)

1. Download this repository (Code > Download ZIP) and unzip it.
2. Open `index.html` in a browser. Nothing to install, no account, and your choices stay in your browser.

### Mac edition (with Alfred)

The Mac app adds Alfred, a Claude chat with a choice of voices and a hands-free microphone, and the try-on pictures of me in pieces I am trying on. The step-by-step "get dressed" view shows text cards in the download. Download it from [Releases](../../releases). See [mac/README.md](mac/README.md) for what it needs and how to open it.

## What it does

- **Outfits.** Pick any jacket, top, trousers and shoes. Every combination that passes the style rules is allowed and scored. Every outfit on the list has a picture of me in it; when there is no picture of that exact outfit, it shows the closest one with a small note on what differs.
- **Clash marks with a reason.** A piece that does not go with what you have on is faded with a slash. It says why, and offers the swap that fixes it.
- **Wardrobe.** Only the pieces I actually own, with realistic pictures of me in each outfit, ranked best first with an honest score.
- **Trying on.** Tap a piece you do not own, press "Try it on", and it joins your Wardrobe as "Trying on", so you can see what it does with what you already have before buying. "Put it back" takes it off again.
- **Scenes.** Lifestyle scenes of real evenings in Poznań: clubs, dinners, courtyard bars, walks and summer nights. Filter by occasion, see what you can wear now or what is one piece away, a Tonight row and your 12 best. Each look opens with the scene on the left and "On you" on the right, plus an accessories row.
- **Shop.** Tailoring first, then the one piece to buy next, a 200 / 500 / 1,000 PLN budget ladder, and bundles of 2 or 3 pieces compared with single pieces.
- **Rows scroll** with a trackpad, a mouse wheel, by dragging, or with the arrows.

## Gallery

| | |
|---|---|
| <img src="preview/01-wardrobe.png" width="400" alt="Wardrobe with a score chip"> | <img src="preview/02-closest-picture.png" width="400" alt="Camel overcoat with indigo jeans: the closest picture shows black jeans, noted at the bottom"> |
| <img src="preview/03-not-recommended.png" width="400" alt="Not recommended card with a reason and a swap button"> | <img src="preview/04-inventory.png" width="400" alt="Inventory with my own look"> |
| <img src="preview/05-considering.png" width="400" alt="Trying a camel overcoat in Inventory: yellow Considering badge, stylist score 8.4 and a short note saying it gives 6 good outfits"> | <img src="preview/06-your-looks.png" width="400" alt="Looks filtered to my pieces, with scores, including the corrected short-sleeve V-neck looks"> |
| <img src="preview/07-look-detail.png" width="400" alt="One look opened large"> | <img src="preview/08-shop.png" width="400" alt="The Shop page"> |
| <img src="preview/09-style-rules.png" width="400" alt="Style rules, including the rules for my pieces"> | <img src="preview/10-alfred.png" width="400" alt="Alfred, the chat in the Mac edition"> |

## About this project

The figure is an AI-made avatar of me, and the looks in Inventory are AI-generated pictures of me in my own clothes. All catalogue clothing pictures were generated with AI and are not real products.

I am not a programmer. I set the idea and the rules, used each version and sent back what was wrong. Claude Fable planned each change and checked it, Claude Opus wrote the code, and ChatGPT made the pictures. For version 2.11, eight stylist agents cross-checked the best combinations, for 2.12 two stylists (Claude and ChatGPT) scored the camel overcoat against my own pieces, and for 2.15 ten stylist agents researched what looks good on a night out, which became the new scoring.

## Changelog

Every version and what I found wrong along the way, newest first. One entry per day. The same list is in [CHANGELOG.md](CHANGELOG.md).

### v2.3 to v2.16 · 29 Dec 2026 · From a catalogue to my own wardrobe, in real scenes

**v2.16: a picture of me for every outfit**
- **Many outfits on the Outfits list had no picture of me.** I added 284 new avatar pictures, one for every outfit on the list. ChatGPT made them as 24 posters, and each poster was checked cell by cell before it was cut into single pictures.
- **The same piece showed up twice.** Four agents audited the pieces for duplicates. The old catalogue stand-ins for my leather jacket, sand blazer and V-neck tee are now aliases of my own pieces, and real duplicates were merged.
- **Outfits that only differ in the shoes filled the page.** Shoe-only variants now share one card, and a card with more photos shows dots; drag or swipe to see the others.

**v2.15: looks that are actually attractive**
- **The scores liked safe "dad" outfits.** Ten stylist agents researched what works in Poznań clubs, dinners and walks, Claude Fable turned it into a plan and ChatGPT (Astra) critiqued it. The new scoring has anti-dad rules, boosts that only count when the basics are right, and a summer look after Luigi Lauro.
- **No way to dress for the evening.** Scenes has occasion chips: Club, Dinner, Walk, Drinks and Summer night, all weighted the same. "Wear now" shows looks I can put on today, "One piece away" the ones that need one more piece.
- **Tonight and Your 12 best.** A Tonight row (night shots after 17:00, my own looks first, changing daily) and "Your 12 best", which starts with what I can wear now and covers every occasion.
- **Accessories were missing.** Each look has a fixed accessories row: the silver chain only with an open collar, sunglasses only by day, scarf and gloves on cold walks. They are optional extras, never part of the score.
- **The look view jumped around.** Every look now opens the same way: the scene on the left, "On you" on the right. Click "On you" and the spinnable avatar opens.
- **Shop told me to buy things I was already trying on.** Rewritten: tailoring first (hemming and taking in, before buying anything), pieces I am trying on are left out of the buy list, a 200 / 500 / 1,000 PLN budget ladder, and bundles of 2 and 3 pieces next to single pieces.
- Mac app only: more voices for Alfred, and a hands-free microphone.

**v2.13 and v2.14: new names and real scenes**
- **The tab names did not say what was on them.** They are now Outfits, Wardrobe, Scenes and Shop.
- **"Considering" sounded like a chore.** It is "Trying on" now, and "Put it back" takes a piece off again. The pictures of it are kept, in case I try it again.
- **Scenes mixed studio pictures with real ones.** Scenes now shows only lifestyle scenes, with 45 new ones: Pacha and Cuba Libre at night, dinners, courtyard bars, walks in Stary Browar and on the Cytadela, and summer nights.

**v2.12: the V-neck and the camel overcoat**
- **Six looks showed the wrong V-neck.** They had a long-sleeve knit; my V-neck is a short-sleeve tee. All six are redone and back in Looks, and the V-neck tile is now a real cut-out instead of a text card.
- **Should I buy the camel overcoat?** Two stylists (Claude and ChatGPT) scored it with every combination of my own pieces and agreed: 6 good outfits, the best at 8.8 with the black Henley, black trousers and Chelsea boots.
- Mac app: seven try-on pictures of me in the coat. While I am considering it, Inventory shows these instead of the closest catalogue picture, and Looks gets a "Considering" filter for them.

**v2.11: every good combination, and two editions**
- **Wardrobe only allowed outfits that had a picture.** Now every combination that passes the style rules is allowed and scored. When there is no picture of it, the closest picture is shown with a small note at the bottom on what differs, and one tap adds it to the looks to generate.
- **Clash marks did not say why.** A faded piece now names the two pieces that fight, and the card offers the swap that fixes it.
- **Looks and Wardrobe link both ways.** "Wear it" puts all four pieces on, and the piece names on a look open that piece.
- **Consideration.** "Try it" on a piece I do not own puts it in Inventory as "Considering", in yellow, so I can see what it does with my own clothes before I buy it. It never counts as owned.
- **Cards kept appearing at the top.** What a considered piece is worth is now a short note at the bottom right (Alfred says it in the Mac app), and the full details stay in the piece itself.
- Eight stylist agents cross-checked the best combinations for every jacket. Their corrections are in the app as notes on the scores.
- **Two editions.** The web edition opens in any browser. The Mac edition, with Alfred, is a download under Releases.

**v2.10: say what is wrong and how to fix it**
- **"Not recommended" was a dead end.** It showed a list of the pieces and "weak combination", with no reason. Now the card says why in one line, for example "Off-white knit trainers don't go with dress trousers", and offers swap buttons with the score each swap gives.
- The piece that causes the problem gets an orange outline. Pieces that would cause a problem are faded before you pick them.
- **The V-neck was wrong.** It is a short-sleeve tee, not a long-sleeve knit. Renamed and rescored; the six looks with the wrong top were hidden until v2.12 redid them.
- Looks shows each of my looks with its score and verdict. "See all my looks" in Inventory jumps there. The Style rules page has a short "Your pieces" section.
- Alfred and the undressed build-up pictures need the Mac app, so the web edition leaves them out and shows a short text card for the build-up steps.

**v2.8 and v2.9: getting dressed step by step**
- Mac app only: build an outfit from an undressed base. Take a piece off and the base garment comes back, so you can go shoes first, then trousers, top and jacket.
- **Tiles were photo crops with grey boxes.** Every piece of mine is now a clean cut-out. Shoe tiles are larger.
- **A white box behind me.** My looks were studio photos on a light grey backdrop. They are now cut out and stand on the same background as the drawn figure.
- **Wardrobe named my piece but showed a different one.** Shared catalogue pieces now carry their own name, plus "You own a similar one", which jumps to my version.
- **Rows only scrolled with a trackpad.** Drag with the mouse, use the wheel, or click the arrows.

**v2.5 to v2.7: the stand-in bug**
- 16 realistic looks of my own outfits, linked both ways with the drawn figure.
- **My leather jacket showed up as a tank top.** When a combination had no picture, the app borrowed the nearest catalogue picture, which was often a different garment. Removed. An outfit of my own pieces now shows its real look or a plain card, never a stand-in.
- **Leather looks were underrated.** All 48 combinations of my pieces were scored again by hand.
- **Modes and a slider made it harder.** A mode switch (casual, business, nightlife) and a minimum-score slider came in v2.5 and went out again in v2.7. One score, best first.

**v2.3 and v2.4: Inventory and my exact pieces**
- **No way to see only what I own.** A new Inventory tab shows only my pieces and the outfits they make.
- **"Leather jacket" was not my leather jacket.** Inventory now holds my real pieces, described from photos: a washed leather field jacket, a sand basket-weave blazer, faded jeans.
- **Owning something was a one-way switch.** It can be undone now, with a five-second undo.
- "See it in Looks" goes from the figure to the realistic photo of the same outfit.
- When I mark a piece as owned, the app offers to generate looks with it, and "Open in ChatGPT" fills in the prompt.
- **Owned outfits looked better than they were.** Scores stay honest: "You own it, but it is not your most attractive look".

### v2.2, public edition · 28 Dec 2026
- Everything works except Alfred, who needs the Mac app, so his code is left out here.
- The pictures are ordinary files now and load when they are needed. Before, the page loaded all of them at the start.
