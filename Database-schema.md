As of this writing, this schema is strictly hypothetical; it is not yet in use and might never be.


## When are variants different words?

Sometimes multiple words come from the same root and mean the same thing. We need to sort out when these should be considered the same word or not.

Ways in which words can vary:

1. Variant spelling (_cyning_ vs. _kiningc_)
2. Unstressed vowel insertion or deletion (_besema_ vs. _besma_)
3. Haplology or other corruption (_cyning_ vs. _cyng_)
4. Gender confusion (_forca_ vs. _force_)
5. Weak vs. strong (_flēot_ vs. _flēote_)
6. Prefixes that don't change the meaning (_cnāwan_ vs. _ġecnāwan_ vs. _becnāwan_)

Reasons we may want to distinguish these in our dictionary include:

1. Some of these words were distinct even before the Old English period, thus having different etymologies.
2. Though these words share their senses, we may want to use different example sentences. It is a bit odd to give an example of _becnāwan_ if the user looks up _ġecnāwan_, even though they are synonyms.


## Entry

An entry has the following:

* id (surrogate)
* lemma (e.g., `cyning`)
* variant form regex (e.g., `[ck][iy](?:n[iy])?n(?:g|cg|gc)`)
* etymology (e.g., `PGmc. _*kuningaz_`)
* definition
* comments

Part of speech, gender, and paradigms are indicated in different tables.