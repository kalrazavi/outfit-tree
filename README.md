# Outfit Tree

**See every outfit a piece of clothing unlocks.** A wardrobe that works like a game character screen, so I buy less and wear more.

<p><img src="preview/02-wardrobe.png" width="820" alt="Wardrobe: my black leather jacket, black Henley, black dress trousers and Chelsea boots on my figure, scored 8.6, next to the rows of pieces I own"></p>

## Why I built it

I was buying clothes piece by piece without knowing what goes with what. Two books, *Essentialism* and *Goodbye, Things*, made me want the opposite: a small wardrobe where a few pieces make many outfits.

## Two editions

### Web edition (any browser)

1. Download this repository (Code > Download ZIP) and unzip it.
2. Open `index.html` in a browser. Nothing to install, no account, and your choices stay in your browser.

### Mac edition (with Alfred)

The Mac app adds Alfred, a Claude chat with a choice of voices and a hands-free microphone, and the try-on pictures of me in pieces I am trying on. Download it from [Releases](../../releases). The web edition is version 2.22; the 2.22 Mac download is offline until a new build is ready, so Releases has 2.12 for now. See [mac/README.md](mac/README.md) for what it needs and how to open it.

## What it does

- **Outfits.** Pick any jacket, top, trousers and shoes. Every combination that passes the style rules is allowed and scored. Every outfit on the list has a picture of me in it; when there is no picture of that exact outfit, it shows the closest one with a small note on what differs.
- **Clash marks with a reason.** A piece that does not go with what you have on is faded with a slash. It says why, and offers the swap that fixes it.
- **Wardrobe.** Only the pieces I actually own, ranked best first with an honest score. Every combination of them is drawn: a realistic picture where there is one, and a figure built from layers (each garment cut out once and stacked on me) where there is not.
- **Start from scratch.** Begin undressed and build the outfit step by step: shoes, trousers, top, jacket. Each next piece shows the score it would give.
- **Ways to wear.** Tucked or untucked, buttons open or closed: each way is rated and says which occasions it suits.
- **Trying on.** Tap a piece you do not own, press "Try it on", and it joins your Wardrobe as "Trying on", so you can see what it does with what you already have before buying. "Put it back" takes it off again.
- **Scenes.** Lifestyle scenes of real evenings in Poznań: clubs, dinners, courtyard bars, walks and summer nights. Filter by occasion, see what you can wear now or what is one piece away, a Tonight row and your 12 best. Each card shows its score. A look opens with the scene on the left and "On you" on the right, plus an accessories row, and extra photos slide in when you drag.
- **Rows scroll** with a trackpad, a mouse wheel, by dragging, or with the arrows.

## Gallery

| | |
|---|---|
| <img src="preview/01-outfits.png" width="400" alt="Outfits: the full catalogue with my figure and a score"> | <img src="preview/02-wardrobe.png" width="400" alt="Wardrobe: only the pieces I own, with ways to wear and a score"> |
| <img src="preview/03-layered-figure.png" width="400" alt="A layered preview: silver-grey blazer and blue dress shirt stacked on my figure, scored 6.9"> | <img src="preview/04-not-recommended.png" width="400" alt="Not recommended: grey blazer with khaki chinos, with the reason and the swap that fixes it"> |
| <img src="preview/05-scenes.png" width="400" alt="Scenes: a Tonight row and my 12 best, each card with its score"> | <img src="preview/06-wear-now.png" width="400" alt="Scenes filtered to what I can wear now"> |
| <img src="preview/07-look-detail.png" width="400" alt="One look opened: the scene on the left, On you on the right, with the pieces and accessories"> | <img src="preview/08-trying-on.png" width="400" alt="Trying on a burgundy rollneck I do not own yet"> |
| <img src="preview/09-style-rules.png" width="400" alt="Style rules, including the rules for my pieces"> | <img src="preview/10-alfred.png" width="400" alt="Alfred, the chat in the Mac edition"> |
| <img src="preview/11-start-from-scratch.png" width="400" alt="Start from scratch: my figure in a tank and shorts, step 1 of 4"> | <img src="preview/12-getting-dressed.png" width="400" alt="Getting dressed: boots and trousers on, each top shows the score it would give"> |

## About this project

The figure is an AI-made avatar of me, and the looks in Wardrobe and Scenes are AI-generated pictures of me in my own clothes. All catalogue clothing pictures were generated with AI and are not real products.

I am not a programmer. I set the idea and the rules, used each version and sent back what was wrong. Claude Fable planned each change and checked it, Claude Opus wrote the code, and ChatGPT made the pictures. For version 2.11, eight stylist agents cross-checked the best combinations, for 2.12 two stylists (Claude and ChatGPT) scored the camel overcoat against my own pieces, and for 2.15 ten stylist agents researched what looks good on a night out, which became the new scoring. Since 2.17 each of my garments is also cut out once as a layer, so every combination can be drawn without generating a new picture.

## Changelog

Every version and what I found wrong along the way, newest first. One entry per day. The same list is in [CHANGELOG.md](CHANGELOG.md).

### v2.17 to v2.22 · 30 Dec 2026 · A figure built from layers, and every outfit I own

**v2.22: a scene for every outfit I own**
- **Six of my outfits had no scene.** Twelve more scenes, so "Wear now" has 21 cards.

**v2.20 and v2.21: second photos, a quieter chain, one more blazer**
- **One photo was not enough to judge an outfit.** Each of the 15 "Wear now" outfits got a second photo.
- **The first chain was too loud.** ChatGPT drew a heavy curb chain and I rejected it. It is now a fine matte silver cable chain, 2 mm and 50 cm. Two stylists (Claude and ChatGPT) agreed where it belongs: with the Henley looks and the band collar. I also like it with the V-neck.
- My dark grey blazer is in the Wardrobe, with the verdict "sell". Its picture is a recolour of the silver-grey one, so it is approximate.

**v2.19: photos that slide**
- **Switching scene photos felt like a jump.** Dragging a photo now slides the next one in beside it, and it stops dead at the first and the last. A click on the left or right half switches too.
- Mac app only: when listening fails, Alfred says why, and "Speak" recovers by itself.

**v2.18: the Shop page is gone**
- **Shop was one page too many.** I removed it. The "To buy" marks on the pieces stay, and "What I own" is a button in the footer.
- **Scene cards had no score.** Every scene card and saved outfit shows its score, the same number as in the opened look.

**v2.17: a figure built from layers**
- **One generated picture per outfit does not scale.** Each garment is now cut out once and stacked on my figure, the way a game dresses a character. All 120 combinations of my own pieces are drawn. A real picture still comes first, then the layered figure (marked "Layered preview"), then the closest picture. Scenes never show layered figures.
- **The body, tucked shirts and hands vanished in the Mac app.** The layers were cut with CSS masks, and those do not load from local files. The figure is drawn on a canvas now.
- **Some of my own combinations were hidden.** None are hidden now. A weak one shows the figure, its score, the reason and the best swap. The old ban on a white shirt under the leather jacket is gone.
- **Rough edges on the layers.** 31 layers were cleaned: edges, cuffs, holes and slivers of skin.
- Three more pieces of mine: a silver-grey blazer, a blue dress shirt and khaki chinos, each with a keep or sell verdict.
- Mac app only: Alfred listens with the Mac's own offline speech recognition. What I say is never typed into the field; a pause sends it, he answers, then he listens again.
- **The web edition could not dress me from scratch.** It showed text cards for the build-up steps. "Start from scratch" now works there too: from the tank and shorts, shoes first, then trousers, top and jacket.
- **The Mac download was still 2.12.** Version 2.22 is under Releases. The old Alan voice is not in it, because its licence does not allow sharing; Alfred speaks with Kokoro, an open voice.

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
