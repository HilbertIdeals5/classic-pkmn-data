# Classic Pokémon Data

## What is this?

I made this dataset because I wanted to make it less overwhelming to wrap my head around Gen 1-2 postgame and completion. The **Pokémon encounter data** is the main highlight. The dataset also contains species data, and will later include moveset information.

The end result of my personal goals will be present on the web in the near future.

### Seeking verification

- **Extraneous/impossible wild encounters.** In the code, many locations have encounters, especially fishing and Surfing encounters, that are impossible to actually access in game (for example, fishing in the National Park water fountain to catch Krabby). Only a few of such encounters have been found and removed. There are absolutely still more remaining.
- **Pokémon heights and weights** were hand-copied. There may be mistakes such as missing or incorrect digits.

## How can I use it?

I recommend importing it into a proper database, like a SQL database, to make best use of it. To understand what each table's columns mean, reference [Schema.md](./Schema.md).

There is no license. The data itself is not mine, so please use it, rework it, and reshare it freely.

### Exceptional situations (IMPORTANT)

All encounter data is oriented around the *international releases first*. There are two corrections you need to make manually if you want to use this data for the original Japanese releases:

- **Red & Green in-game trade:** give-Nidoran♂-get-Nidoran♀ in international, is give-Nidoran♀-get-Nidoran♂ in Japan. In other words, the Nidorans' genders are swapped.
- **Gold & Silver wild encounters:** for Gold, swap all Teddiursa and Ursaring for Phanpy and Donphan; for Silver, swap all Phanpy and Donphan for Teddiursa and Ursaring.

Also, three Pokémon species' held-item and catch rate stats are altered *specifically* in Pokémon Yellow. They are:

- **Kadabra**, whose catch rate stays the same, but whose held item is the *TwistedSpoon*.
- **Dragonair**, whose catch rate is changed to *27*, and whose held item is changed to the *Protein*.
- **Dragonite**, whose catch rate is changed to *9*, and whose held item is changed to the *Antidote*.

## Why did you make it?

There are other Pokémon datasets out there, but I think they're too overwhelming and I don't like the way they organize data. This dataset I assembled myself contains a focused set of information, organized in a sensible manner that's human-friendly and not too difficult to wrap your head around.

I'm certain there's many things about this dataset to dislike, so hopefully it'll also be easy to rework it to suit your needs and organizational preferences.

## How did you make it?

First, I'd like to say that this project is **proudly AI-free**. No generative AI was used to acquire this data. To use it, especially on a project like this where the data *must* be clean, precise, and reliable, would be a waste of energy, water, and money, as well as an insult to the practice of programming and the human intellect.

I used lots of Python to scrape data from the **pret decomps**. Here's the specific ones I used to get data from:

- Pokémon Red & Green (JP)/Blue (Int.): https://github.com/pret/pokered
- Pokémon Blue (JP): https://github.com/Narishma-gb/pokeblue
- Pokémon Yellow: https://github.com/pret/pokeyellow
- Pokémon Gold & Silver: https://github.com/pret/pokegold
- Pokémon Crystal: https://github.com/pret/pokecrystal

This was only the wild encounter data (the "`_wild.csv`" files). I completed the dataset by manually adding data for other encounter methods from **Bulbapedia**.
