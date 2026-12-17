# Data associated with "Re-integrating Marlowe and Shakespeare."

This repository contains data associated with Brett Greatley-Hirsch and Rory Loughnane, “Re-integrating Marlowe and Shakespeare: Canon, Collaboration, and _Edward III_”, _Shakespeare Quarterly_ 77.4 (2026). For more information, please consult the published article.

The data is released under a [CC BY 4.0 license](https://creativecommons.org/licenses/by/4.0/).

[corpus.csv](corpus.csv) lists the corpus of 33 representative sole-authored, well-attributed plays by Robert Greene, Thomas Kyd, Thomas Lodge, John Lyly, Christopher Marlowe, Anthony Munday, Thomas Nashe, George Peele, William Shakespeare, and Robert Wilson, as well as _Edward III_ -- along with their dates of first publication, the source texts used, and total word tokens.

[e3-2k500-100mffwnpp.csv](e3-2k500-100mffwnpp.csv) tables word-frequency counts (as a proportion of total tokens) for the top 100 most frequent function words, excluding personal pronouns, using 2,000-word non-overlapping segments (with any remaining segments excluded) for the comparison set and 2,000-word overlapping segments with a 500-word rolling window for _Edward III_.

[e3-zeta-100markers.csv](e3-zeta-100markers.csv) tables 100 Marlowe and 'Not-Marlowe' marker word-types with their Zeta scores, using 2000-word non-overlapping segments of the comparison set.

[e3-zeta-exclusions.txt](e3-zeta-exclusions.txt) lists the 2516 proper noun (nn1, nn2, nng1, nng2) word-types excluded from Zeta marker selection.

[e3-zeta.csv](e3-zeta.csv) tables the proportion of Marlowe and 'Not-Marlowe' marker word-types (counted as a proportion of all word-types) for each 2000-word non-overlapping segment of the comparison set, and for every 2,000-word overlapping segment with a 500-word rolling window of _Edward III_.
