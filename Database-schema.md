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
7. Pleonasmic compounding (_īeġ_ vs. _īeġland_)

Reasons we may want to distinguish these in our dictionary include:

1. Some of these words were distinct even before the Old English period, thus having different etymologies.
2. Though these words share their senses, we may want to use different example sentences. It is a bit odd to give an example of _becnāwan_ if the user looks up _ġecnāwan_, even though they are synonyms.


## `entry`

An entry has the following:

* `lemma`: Primary key. If two entries have the same lemma, leave the first one unsuffixed and add a digit to the second.
* `variants`: a regex, e.g., `[ck][iy](n[iy])?n(g|cg|gc)`
* `etymology`: Markdown, e.g., `PGmc. _*kuningaz_`

Parts of speech, genders, paradigms, and definitions are indicated in different tables, as a given entry might have more than one of these.


## `entry_tags`

* `id`
* `tag`


## `sense`

* `entry_id`: Part of key.
* `part_of_speech`: Part of key.
* `sense_num`: Should be sequential, starting from 1, for each combination of `entry_id` and `part_of_speech`. Part of key.
* `definition`: Markdown.


## `sense_example`

* `entry_id`: Part of key.
* `sense_num`: Part of key.
* `oe_text`
* `latin_text`: A Latin translation corresponding to this OE text (or more likely the Latin source of the OE text).
* `source`: Foreign key of `example_source`.


## `example_source`

* `name`
* `type`: Should be `good_prose`, `bad_prose`, or `poetry`. "Good" prose is prose that is thought to be idiomatic, such as Ælfric's Homilies. "Bad" prose is prose produced by overly stiff (or even erroneous) translations from Latin and especially by interlinear glosses, such as Ælfric's Colloquy; thus, example sentences from these sources are not ideal. Prose is assumed to be good unless we have a specific reason to call it bad.


## `userdata`

This table is left empty when making public dumps of the database.

* `name`: Primary key.
* `password`: Hash. Use Argon2 w/ salt.
* `email`
* `created`: Timestamp of account creation.
