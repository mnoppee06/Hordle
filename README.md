# Hordle

A daily, time-based trivia dungeon crawl. Each day you head into a cave and fight down through four rooms: two mobs, a mini-boss and a final boss, each tied to a prompt. Name things to deal damage; rarer answers hit harder. Lowest total time wins.

**Play:** open `index.html` in a browser, or use the GitHub Pages link once Pages is on.

- Answer within 5 seconds of your last answer to build a streak (up to x3 damage).
- Chain three answers worth 3+ points to start crits (1.5x) until a common answer breaks it.
- Wrong guesses cost nothing, and small typos are autocorrected.
- Each room gets darker as you go deeper; the final boss gets a wind-up intro (the clock pauses for it).
- **Daily:** one run per day built from the prompt pool, the same for everyone, with a numbered share card.
- **Unlimited:** survival. You have 5 hearts; monsters fill an attack meter and hit you when it's full. Rooms keep coming (least-recently-seen prompts first) and get tougher every 4 rooms. Crits stagger, kills heal. Score is how deep you get.
- The pool has 27 prompts: 12 mobs, 8 mini-bosses and 7 final bosses, each with its own pixel monster.
- At the end you get a shareable result card.

Prompts, answer lists and rarity points are hand-made samples for testing.

## Sound
Sound effects come from the SoundWeaver built-in library (pre-rendered WAVs, inlined). There is a mute button in the top-right corner; it starts muted if your system asks for reduced motion.
