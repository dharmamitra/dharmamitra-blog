---
title: "MITRA-lexicon: Lexica of Attested Translations from Sanskrit into English, Tibetan and Chinese"
date: 2026-10-19
author: Sebastian Nehrdich
category: research
tags: [release, research, lexicography, Sanskrit, Tibetan, Chinese]
description: >-
  MITRA-lexicon is a new automatically created lexical resource that aligns corresponding words across the four languages Sanskrit, Tibetan, Chinese, and English, and makes corpus-wide discovery and contextual reference lookup possible.
---

![Two sentence pairs aligned word by word]({{ '/assets/images/mitra-lexicon-alignment.png' | relative_url }})

Over the past year, we worked extensively on one significant shortcoming of lexical resources for Buddhist Studies, and we are now happy to announce that the MITRA-lexicon family is available publicly and integrated into our translation and research functionality on Dharmamitra. 

The gap that we are addressing with this addition: The standard dictionaries of Sanskrit and of its Tibetan and Chinese translations give their textual evidence,
where they give it at all, only as abbreviated references. The translated passage is usually not quoted completely, and
there are no statistics on how frequently words are rendered in given ways. When it comes to renderings into modern languages, Böhtlingk and Roth's *Sanskrit-Wörterbuch*
carries some 800,000 source references in its Cologne digitization, and Apte some 44,000. To follow one of them,
a reader has to find an often outdated and difficult to locate edition and then a translation of the passage.

What such dictionaries lack are attested translations, showing the renderings that translators actually chose for a word
in specific passages, which are tied to the sentence pair in which it occurs and counted over the whole corpus. In order to address this shortcoming, we have aligned 1.3 million sentence pairs of Sanskrit texts and their English,
Tibetan and Chinese translations word by word, and aggregated the alignments into lexica in both directions of each
pair.

| Pair | Headwords (sa→X / X→sa) | Senses | Attestations | Corpus |
|---|---:|---:|---:|---|
| Sanskrit–English | 418,927 / 396,289 | 950,845 | 3,293,993 | Mitrasaṃgraha |
| Sanskrit–Tibetan | 529,599 / 445,176 | 895,229 | 4,665,998 | MITRA-parallel v3 |
| Sanskrit–Chinese | 223,081 / 171,780 | 422,074 | 2,447,898 | MITRA-parallel v3 |

An entry of
*kṛpā*, for example, has 604 attestations in 38 senses, led by "mercy" (151), "compassion" (110) and "pity" (86),
and each of these 604 attestations is a sentence pair in which the word and its rendering are marked.

- **Search interface:** [lexicon.dharmamitra.org](https://lexicon.dharmamitra.org)
- **Standalone StarDict and Apple Dict versions** at [github.com/dharmamitra/dharmamitra-stardict-dictionaries](https://github.com/dharmamitra/dharmamitra-stardict-dictionaries)
- **Data, code and gold alignments:** [github.com/dharmamitra/dharmamitra-lexicon](https://github.com/dharmamitra/dharmamitra-lexicon)
- **Paper:** [*MITRA-lexicon: Lexica of attested translations from Sanskrit into English, Tibetan and Chinese*](https://arxiv.org/pdf/2610.25934),
  accepted at the 9th International Sanskrit Computational Linguistics Symposium (ISCLS 2027).

## How the lexica are made

In digital Sanskrit texts a sentence is usually not a sequence of words as is common in English or other contemporary European languages. Sandhi merges neighboring words, and
compounds fuse several lexical units together. We therefore first analyze the Sanskrit side of
every sentence pair with the ByT5-Sanskrit analyzer, which gives for each
word its unsandhied form, its lemma and a grammatical tag. The headwords of the Sanskrit lexica are lemmas in the sense of
the Digital Corpus of Sanskrit (DCS).

We then train a specialized model to detect corresponding spans in unsegmented Tibetan and Chinese. Words without a clear equivalent stay
untagged (for example *tu* or *tam*), and we also exclude pronouns and other words that often have a challenging mapping from the scoring to keep the created data useful for philological research. The figure at the top of this post shows two such alignments,
one into English and one into Tibetan.

Consecutive members of a compound that are aligned as one unit become compound
entries (*sarva-ratna* : "all the jewels"), and a few filters remove noise and headwords that reproduce typing errors
of the e-texts, which occur more frequently than one would hope.

Against the dictionaries of Monier-Williams and Apte, Negi and Hirakawa, the top-ranked
sense of headwords with at least 100 attestations is confirmed in 75–90% of the cases, and one of the five
top-ranked senses in 93–99%. These are lower bounds, since many senses that a reference lacks are plain renderings
it might not find necessary to record. For Sanskrit–English, three Sanskritists corrected the alignments of 100 sentences
independently. The spans of the model reach a precision of about 90% and agree with each annotator about as closely
as the annotators agree with each other. The gold alignments are released with the data.

## Alignment across three languages 

The figure below shows, for some central terms, the share of all attestations that fall on
the most common rendering in each language.

![The share of the top-ranked sense for nine terms in English, Tibetan and Chinese]({{ '/assets/images/mitra-lexicon-three-languages.png' | relative_url }})

The results show that Tibetan and Chinese translators converged on a standard equivalent to a degree that the English translators in our measurement never did. For example, *dharma* is *chos* in 97% of its 36,926 Tibetan
attestations and 法 in 95% of its 32,674 Chinese ones. In English, the lexicon records 686 different renderings of
*dharma*, and the most frequent of them, the untranslated "dharma" itself, accounts for only 16% of its
attestations, followed by "virtue" (12%), "righteousness" (8%) and "duties" (7%).

This observation holds true over the full lexica as well. Of all single-word headwords with at least 100 attestations (3,873 for
English, 3,773 for Tibetan and 2,358 for Chinese), the top-ranked sense accounts in the median for 32% of the
attestations in English, 42% in Tibetan and 50% in Chinese, and it takes ten senses in English to cover 80% of the
attestations of such a headword, against five in Tibetan and four in Chinese.


## Translators' favourite choices

We have recorded the work of over 40 translators in the English lexicon, who all exhibit different preferences. In the figure below each row is one translation, and the bars give the share of its renderings
of the word (singular and plural counted together).

![English renderings of dharma, ātman, tapas and brahman, by translation]({{ '/assets/images/mitra-lexicon-translators.png' | relative_url }})

Pruden keeps *dharma* untranslated in the *Abhidharmakośabhāṣya*, Bühler renders it "law" in the *Manusmṛti*, Speyer
"righteousness" in the *Jātakamālā*, and Jha "property" in the *Tattvasaṅgrahapañjikā*. For *ātman*, Jha has "self" in 87% of his attestations in Śaṅkara's commentary on
the *Chāndogya Upaniṣad*, and Eggeling has "body" in 59% of his attestations in the *Śatapatha Brāhmaṇa*, where
*ātman* is often the trunk of the body or of the fire altar. *brahman* is "prayer" for Oldenberg in the *Ṛgveda*,
"holy power" for Keith in the *Taittirīya Saṃhitā* and "priesthood" in 17% of Eggeling's attestations, while the
purāṇa translators mostly render the god Brahmā. *tapas* is "penance" in 84% of Tagare's attestations in the
*Skandapurāṇa*, "austerity" in 81% of Jha's in Medhātithi's commentary on Manu, and "heat" or "fervour" in the Vedic
translations of Eggeling, Keith and Griffith.

These numbers also mean that the statistics of the lexicon in its current form inherit the bias of its largest translations. Tagare's translation of
the seven-khaṇḍa *Skandapurāṇa* (830,897 attestations) and Ganguly's *Mahābhārata* (576,228) together account for 43%
of the attestations of the Sanskrit–English lexicon, and their conventions are correspondingly prominent among the
top-ranked English senses of common words. The interface groups the senses
of an entry by collection and text, so that such conventions can be separated from each other.

## Comparison against reference dictionaries

To evaluate the lexica, we compared them with reference dictionaries, and in the process looked at what these
dictionaries are themselves using. This proved to be a very exciting investigation, even though a lot of that was not included in the paper.

![The textual basis of Apte and Negi compared with that of MITRA-lexicon]({{ '/assets/images/mitra-lexicon-textual-basis.png' | relative_url }})

**Apte.** 35% of the entries of Apte's *Practical Sanskrit-English Dictionary* (1890) carry at least one source
reference, and 44,485 of these references can be resolved through the list of abbreviations of the Cologne
edition. Three quarters of them point to classical poetry and drama, above all Kālidāsa. The *Raghuvaṃśa* alone
accounts for about 14% of them. Another 11% point to the *Manusmṛti*, the *Yājñavalkyasmṛti*, Nārada and the
*Bhagavadgītā*. The epics and purāṇas, which make up more than half of our Sanskrit–English attestations, are cited
in about 2% of Apte's references. The two resources thus document largely different parts of the language,
which is one reason why our agreement with Apte and Monier-Williams can only be limited.

**Negi.** J. S. Negi's *Tibetan-Sanskrit Dictionary* is the one reference among those we used that
quotes its passages and where a statistical analysis is possible. In the digitization we used, its 78,972 Tibetan headwords
yield 191,307 Tibetan–Sanskrit pairs. A seventh of these pairs (14.5%) are documented only in lexical works or not
at all. Of the citations, about 119,000 are to texts and about 22,000 to lexical works, led by the Mahāvyutpatti
(6,953) and the Amarakośa (4,628). Many headwords rest on rather thin evidence: 34% cite no text and another 45% a single
one.

The textual citations are concentrated as well. Ten sources supply half of the attestations, three *avadāna* and *jātaka*
collections alone almost a fifth, and the Pramāṇa works, above all the *Tattvasaṅgraha* with its *Pañjikā*, another
15%. The Prajñāpāramitā literature, a sixth of our Sanskrit–Tibetan attestations, contributes under 2%, and the
tantric literature, our largest domain, a tenth. Negi's most frequently cited text, Kṣemendra's
*Bodhisattvāvadānakalpalatā*, is cited 12,634 times. The digital edition available to us contains only its pallavas
1–48 of 108, and 41% of Negi's citations of it are to the pallavas 49–108. Negi's citations also do not mark
evidence that was itself reconstructed. He cites the *Madhyāntavibhāgaṭīkā* from Pandeya's edition (1971), and a number of
his over 200 citations of it quote passages that the previous editors had restored from the Tibetan translation.

**Hirakawa.** Hirakawa's *Buddhist Chinese-Sanskrit Dictionary* (1997) names no sources at all. Its sources can,
however, be inferred from where its Chinese occurs. We searched every Chinese headword of Hirakawa of two to eight
characters in all texts of the CBETA collection, which includes the Taishō canon, the supplement to
the canon and non-Buddhist literature, and found 78,048 of 88,669 of them (88%). Each headword was then credited to
the texts in which it occurs, weighted by the inverse of their number, so that a word found in a single text counts
fully for that text. Only headwords that occur in at most 50 texts were counted.

![The texts in which Hirakawa's vocabulary is concentrated]({{ '/assets/images/mitra-lexicon-hirakawa-sources.png' | relative_url }})

Hirakawa as well as Negi concentrate their vocabulary in similar ways. 76 texts are responsible for half of the attestations, and Paramārtha's
translation of the *Abhidharmakośabhāṣya* (T1559) alone contributes 10%, with 3,955 headwords that occur in no other text of
the collection. Similarly, the *Yogācārabhūmi* (T1579), the *Sarvatathāgatatattvasaṃgraha* (T882) and the
*Ratnagotravibhāga* (T1611) contribute strongly, works whose Sanskrit has survived at least in part. 70% of Hirakawa's pairs with a Chinese headword of at least two characters are senses of our lexicon, co-occur in one of
our sentence pairs, or can be composed from our entries.

These dictionaries are the outcome of tremendous efforts, compiled by hand from the editions available at the given time. However, compared to digital, corpus-driven approaches, the textual basis of even the best reference works remains rather narrow, and exhaustive statistics as well as traceable attestations are something that this work can contribute to complement existing efforts.

## Using the lexicon

The lexica can be searched at [lexicon.dharmamitra.org](https://lexicon.dharmamitra.org) from either language of a
pair. Sanskrit may be typed with or without diacritics (*karuna* finds *karuṇā*), and Tibetan in Tibetan script or
in Wylie. An entry lists the senses with their counts, grouped by collection and text, and each citation shows the
Sanskrit sentence and its translation with the word and its equivalent highlighted.

The lexica are not error-free. Errors of the Sanskrit analyzer and of the e-texts carry over into entries under
wrong lemmas or with wrong compound boundaries, and they collect in the long tail of rare headwords. We would be
grateful to hear about errors and about uses of the lexicon at dharmamitra.project@gmail.com.
