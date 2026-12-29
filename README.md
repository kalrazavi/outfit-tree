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

The Mac app adds Alfred, a Claude chat with a voice and a microphone. The step-by-step "get dressed" view shows text cards in the download. Download it from [Releases](../../releases). See [mac/README.md](mac/README.md) for what it needs and how to open it.

## What it does

- **Wardrobe.** Pick any jacket, top, trousers and shoes. Every combination that passes the style rules is allowed and scored. If there is no picture of that exact outfit, it shows the closest one with a small note on what differs, and one tap asks for the real picture.
- **Clash marks with a reason.** A piece that does not go with what you have on is faded with a slash. It says why, and offers the swap that fixes it.
- **Inventory.** Only the pieces I actually own, with realistic pictures of me in each outfit, ranked best first with an honest score.
- **Try it.** Tap a piece you do not own, press "Try it", and it joins your Inventory as "Considering" in yellow, so you can see what it does with what you already have before buying.
- **Shop.** Names the one piece to buy first, then the next, by how many outfits each one opens up.
- **Looks.** 221 ideas plus my own looks, each with its score. "Wear it" and "See it in Looks" go both ways.
- **Rows scroll** with a trackpad, a mouse wheel, by dragging, or with the arrows.

## Gallery

| | |
|---|---|
| <img src="preview/01-wardrobe.png" width="400" alt="Wardrobe with a score chip"> | <img src="preview/02-closest-picture.png" width="400" alt="Camel overcoat with indigo jeans: the closest picture shows black jeans, noted at the bottom"> |
| <img src="preview/03-not-recommended.png" width="400" alt="Not recommended card with a reason and a swap button"> | <img src="preview/04-inventory.png" width="400" alt="Inventory with my own look"> |
| <img src="preview/05-considering.png" width="400" alt="Trying a camel overcoat in Inventory: yellow Considering badge, stylist score 8.3 and a short note on how many good outfits it gives"> | <img src="preview/06-your-looks.png" width="400" alt="Looks filtered to my pieces, with scores"> |
| <img src="preview/07-look-detail.png" width="400" alt="One look opened large"> | <img src="preview/08-shop.png" width="400" alt="The Shop page"> |
| <img src="preview/09-style-rules.png" width="400" alt="Style rules, including the rules for my pieces"> | <img src="preview/10-alfred.png" width="400" alt="Alfred, the chat in the Mac edition"> |

## About this project

The figure is an AI-made avatar of me, and the looks in Inventory are AI-generated pictures of me in my own clothes. All catalogue clothing pictures were generated with AI and are not real products.

I am not a programmer. I set the idea and the rules, used each version and sent back what was wrong. Claude Fable planned each change and checked it, Claude Opus wrote the code, and ChatGPT made the pictures. For version 2.11, eight stylist agents cross-checked the best combinations. See the [changelog](CHANGELOG.md).
