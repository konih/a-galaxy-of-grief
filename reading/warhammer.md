# Reading: Warhammer 40,000

## How to fetch it

The wiki pages block `curl`, but the wiki's API does not (checked 2026-12-17):

```sh
curl -sG https://warhammer40k.fandom.com/api.php \
  --data-urlencode action=parse --data-urlencode "page=T'au Empire" \
  -d prop=wikitext -d format=json -d redirects=1
```

Lexicanum is the more carefully sourced wiki, but it refuses `curl`; use a browsing tool. Fan wikis paraphrase and make mistakes. This series may also overrule them.

## First, which galaxy is this?

**Check every piece of lore against this list before using it.** Searched across all five books:

- The **Cadian line still stands**, late in the 41st Millennium. There is no Great Rift, no Imperium Nihilus, no Indomitus Crusade, no Primaris Marines, and nothing that depends on them.
- **Guilliman is never mentioned.** In the source lore he is in stasis on Macragge until 999.M41. Waking him is a huge choice. It would hand the political plot to one strong man, and needs a better reason than that he exists.
- The **T'au and the Leagues of Votann have never appeared**. They can be introduced fresh.
- The **only Necron so far is Neshak**, in Book One. No dynasty has spoken.
- The Navigators' political body, the **Navis Nobilite, has not been mentioned by name**, though a Navigator family matters in Book One.
- The **High Lords** appear only in Book Five, as "the Twelve". Most are still offices without faces.

## The powers, and the page names to fetch

Summaries are from the wiki pages named. The "Use" lines are suggestions.

**The Imperium.** Pages: `High Lords of Terra`, `Segmentum Solar`, `Adeptus Ministorum`, `Adeptus Mechanicus`, `Navis Nobilite`, `Adeptus Arbites`, `Adepta Sororitas`, `Inquisition`, `Navis Imperialis`, `Astra Militarum`, `Space Marines`, `Rogue Traders`, `Tithe Grade`. Twelve High Lords rule in the Emperor's name, and each heads an institution with its own fleets, law or faith.
*Use:* each institution loses or gains something different from the changes in Books One to Five. Work out who, before plotting.

**Precedents for an Imperium coming apart.** Pages: `Nova Terra Interregnum`, `Age of Apostasy`, `Badab War`, `Suppression of the Macharian Heresy`, `Horus Heresy`.
*Use:* Imperial characters would know these and argue from them.

**Roads not taken.** Pages: `Interex`, `Diasporex`. The Interex were an advanced human civilisation that lived alongside aliens, until the Great Crusade destroyed it.
*Use:* the oldest evidence that humanity could have done otherwise, and that the Imperium killed the proof.

**T'au Empire.** Pages: `T'au Empire`, `Greater Good`, `Ethereal`, `Water Caste`, `Gue'vesa`, `Kroot`, `Damocles Gulf Crusade`, `Third Sphere Expansion`, `Farsight Enclaves`. A young, expanding empire of five castes under the Ethereals, with human subjects and alien auxiliaries. They have almost no presence in the Warp, no psykers and no Navigators, so they travel slowly. The Damocles Gulf Crusade (742 to 745.M41) ended in a stalemate and a negotiated withdrawal as the Tyranids came. How the Ethereals hold such perfect obedience is not known. Commander Farsight broke away and rules his own worlds.
*Use:* the power that looks most like the Culture: polite, modern, sincere about the common good. The differences are the story. Belief drives this setting, and the T'au barely register in it.

**Necrons.** Pages: `Necrons`, `Szarekh`, `Triarch`, `C'tan`, `Trazyn`, `Imotekh`. The Necrontyr, ruled by the Silent King, gave up flesh and souls for undying metal bodies, under the influence of star-gods whom they later broke and imprisoned. They slept for sixty million years and have begun to wake. Szarekh regrets what he did to them. Trazyn collects people and moments from history. Imotekh conquers.
*Use:* a whole people who once accepted an offer, and cannot take it back. Compare the series' own offers and bargains.

**Aeldari.** Pages: `Asuryani`, `Harlequin`, `Cegorach`, `Ynnead`, `Ynnari`, `Drukhari`, `Commorragh`. The Drukhari live in the webway and have had near freedom of it.
*Use:* Book One opened that network to other traffic. Commorragh has barely been mentioned and has every reason to object.

**Orks.** Page: `Orks`. This series has its own Orks, with rules of their own. Follow the books, not the wiki.

**Chaos and Tyranids.** Pages: `Chaos`, `Tyranids`. Both have been changed deeply by the plot. Follow the digests.

**Machines.** Page: `Men of Iron`. Humanity's thinking machines once rebelled, and the Imperium has feared such minds since.
*Use:* the reason an honest Imperial might oppose the Culture without being a fool or a fanatic.

## Novels and tone

From general knowledge, not checked for this list. Published fiction worth a look for Imperial politics and for humane scale: Chris Wraight's *Watchers of the Throne* and *Vaults of Terra* (Terra, the Custodes, the High Lords), Dan Abnett's *Eisenhorn* and *Horus Rising* (the Inquisition; the Interex), Robert Rath's *The Infinite and the Divine* (Necrons with jokes), Phil Kelly's Farsight novels, Nate Crowley's *The Twice-Dead King* (Necron grief). Read samples where the publisher offers them, and do not copy text.
