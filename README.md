# STEEL CUT OATS PANIC!

A chaotic top-down shopping-cart race that runs in the browser. The store has almost no steel-cut oats left. Push your cart around the aisles, grab boxes from the oat stands, and knock them out of your rivals' carts before the timer runs out.

**Play it:** https://ajithprajin.github.io/speedgaming-lossfunk/

## Why I built this

I'm a hands-on product manager, and I build things myself to understand what's possible rather than only write specs about it. This game was my entry in a **speedgaming hackathon hosted by [Lossfunk](https://lossfunk.com)**, run to find out how good AI agents are at building games.

**The format:** before the build, each participant gets two randomly generated words and has to make a game from them. Mine were **steel** and **scarcity**, which became steel-cut oats and a store that never restocks.

- **Time to build:** 45 minutes
- **Code:** Claude Sonnet 5.5 on Medium effort, with an Opus 5.5 subagent as a quick code reviewer
- **Design theme:** ChatGPT
- **My role:** product direction and playtesting

## How to play

- Drive a cart around the store and grab oat boxes from the stands. Each stand holds 3 boxes, and they are never restocked.
- Ram rivals to shake boxes loose, then grab them yourself.
- Beat the 5 levels, from the Warm-Up Aisle to the Oat Cartel. Later levels add boss shoppers and tougher rivals.
- Each shopper has their own cart handling, grip and personality, from Grandma Gladys and Gym Bro Chad to Raccoon Rick and Unit-7.

## Controls

| Action | Keys |
| --- | --- |
| Steer | Left / Right arrows or A / D |
| Push forward | Space, Up arrow or W (also click or tap) |
| Brake | Down arrow or S |

## Play with friends (online)

On the title screen, press **H** to host a store. You get a 4-letter code. Friends open the page, press **J**, and type the code. The host starts the race. Press **Esc** to leave.

## Run locally

It's a single file with no build step. Open `index.html` in a browser. Fonts (Google Fonts) and the PeerJS library (unpkg) load from the internet, so you need to be online.
