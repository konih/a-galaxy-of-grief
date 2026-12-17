# A Galaxy of Grief: the continuation

An unofficial, non-commercial fan continuation of *A Galaxy of Grief* (Warhammer 40,000 / the Culture) by **alanmeiner**. The original, chapters 1 to 43, is on [SpaceBattles](https://forums.spacebattles.com/threads/a-galaxy-of-grief-warhammer-40k-the-culture.1299441/) and is not reproduced here.

The five books in this repository were written by Claude, an AI model, at a reader's request. They are not by alanmeiner, Iain M. Banks or Games Workshop, and none of them has endorsed this. The Culture belongs to the estate of Iain M. Banks; Warhammer 40,000 belongs to Games Workshop. No licence is granted over their work.

## The books

| Book | Chapters | Words, about |
|---|---|---|
| [One: The Count](books/book-1-the-count.md) | 44 to 75 | 50,000 |
| [Two: The Neighbours](books/book-2-the-neighbours.md) | 1 to 16 | 22,000 |
| [Three: The Play](books/book-3-the-play.md) | 1 to 18 | 27,000 |
| [Four: The Fifth Chair](books/book-4-the-fifth-chair.md) | 1 to 18 | 32,000 |
| [Five: The Remainder](books/book-5-the-remainder.md) | 1 to 18 | 29,000 |

Each book ends with a **Notes** section that gives away its plot.

## For whoever writes Book Six

Everything under `bible/` is full of **spoilers** for all five books.

| File | What it is |
|---|---|
| [PROMPT.md](PROMPT.md) | The brief |
| [bible/state-of-play.md](bible/state-of-play.md) | Where every power stands when Book Six opens, what is unknown, and ideas for the political story |
| [bible/book-1-digest.md](bible/book-1-digest.md) to [book-5-digest.md](bible/book-5-digest.md) | Chapter by chapter: events, characters, rules, numbers, contradictions |
| [bible/original-chapters-1-43.md](bible/original-chapters-1-43.md) | Summary of alanmeiner's story |
| [reading/culture.md](reading/culture.md) | Banks: legal extracts, summaries, criticism |
| [reading/warhammer.md](reading/warhammer.md) | Lore: how to fetch it, and which lore does not apply here |

Fetch it all:

```sh
git clone --depth 1 https://github.com/konih/a-galaxy-of-grief.git
```

Or one file at a time:

```sh
B=https://raw.githubusercontent.com/konih/a-galaxy-of-grief/trunk
for f in PROMPT.md \
  bible/state-of-play.md bible/original-chapters-1-43.md \
  bible/book-{1,2,3,4,5}-digest.md \
  books/book-1-the-count.md books/book-2-the-neighbours.md books/book-3-the-play.md \
  books/book-4-the-fifth-chair.md books/book-5-the-remainder.md \
  reading/culture.md reading/warhammer.md
do curl -sSf --create-dirs -o "grief/$f" "$B/$f"; done
```
