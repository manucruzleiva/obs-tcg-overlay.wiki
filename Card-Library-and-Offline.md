# Card library and working offline

Searching for cards normally asks an online service, which can be slow, rate-limited or unreachable at a venue with poor Wi-Fi. **Settings, Cards** keeps a copy of the cards you need on your computer.

| Library | What is in it |
|---------|---------------|
| **Standard** | The current rotation and basic Energy |
| **Gym Leader Challenge** | Every Expanded-legal card except Pokémon with a rule box (ex, V, VMAX, VSTAR, GX and the like) |
| **Expanded** | Every Expanded-legal card. A big download (around 15,000 cards): you are asked first |

## How it works

- **Download** runs in the background with a progress bar, and **you can keep producing** while it runs. If the card service fails halfway, it carries on from where it stopped.
- **Update** brings only what is new, skips the parts that did not change, and removes the cards that left the format after a rotation.
- Pick one library to **search**. Searching it is instant and works with no internet; a card it does not have is looked up online.
- **Card pictures** are saved the first time they are shown, so a card shown once still shows offline. You can also save the pictures ahead of time.
- **The picker** starts from your favorite cards, then the ones you use most. Click the star on a card, or **right-click it**, to make it a favorite.

## Card data check

A Pokémon that comes to the table with no attacks or no retreat cost comes from a card that was saved without them. **Settings, Cards, Card data check, Check now** finds those cards and **Repair** asks the card service for what they lack.

## Popular decks

The suggestions while you type a deck name start with the most played decks of the moment, with the Pokémon icon of each. **Settings, Cards, Popular decks, Update** reads the list again from [Limitless TCG](https://limitlesstcg.com/decks) (only when you press it).

## Which service answers

*Automatic* asks the Pokémon TCG API and, when it does not answer, [TCGdex](https://tcgdex.dev/). You can pick one on purpose, or use **Scrydex** with your own account. Keys are kept on your computer, always shown masked, and never go into an exported file or a `.oto`. A free key from [pokemontcg.io](https://pokemontcg.io/) raises the request limits.

The full guide: [Card library and working offline](https://github.com/manucruzleiva/obs-tcg-overlay/blob/main/docs/USING.md#card-library-and-working-offline).
