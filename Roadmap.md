Last updated: 2016-11-30

# Text-API -IN PROGRESS: multilingual book names done-

Build the
[T-Api of](http://laf-fabric.readthedocs.io/en/latest/texts/ETCBC-reference.html#texts)
Laf-fabric into text-fabric.
This API takes care of all matters that have to do with representing the actual text.
E.g. `T.words(nodes, fmt='ha')` outputs a formatted text representation of all text "contained" by `nodes` in
Hebrew unicode characters, complete with vowels and accents.

Needed: a mapping of the ETCBC features that carry textual representations to more general text-fabric names for 
formats.

# Feature construction -DONE-

Streamline the generation of new features from other data.
The API function [`save()`](Api#saving-features) does this.
It can save arbitrary data of the right shape into a new features.
As an example, see
[tfFromLAF](/dirkroorda/text-fabric/blob/master/docs/tfFromLAF.ipynb)
where we used this to generate the Text-Fabric representation of the *etcbc4c* data set from a LAF-Fabric representation.

# MQL export facility
Provide a MQL export function.
So you can turn your Text-Fabric resource into a queryable MQL database.

Especially in conjunction with [Feature construction](#feature-construction)
this is a powerful feature.
With relative easy you can construct your own additions to the etcbc data, such as tree structures,
accent patterns, Strong numbers.
And in one go you can incorporate all that data together with the base data into a fresh MQL database.

# Greek data
Convert the
[SBLGNT treebank data](https://github.com/biblicalhumanities/greek-new-testament/tree/master/syntax-trees/sblgnt)
to a Text-Fabric data source. 
Preparatory work already done by Cody Kingham
[here](https://github.com/ETCBC/gnt2emdros).

# Greek manuscripts
Stitch Tommy Wasserman's
[560 transcriptions of Jude](http://dx.doi.org/10.17026/dans-xcz-cqbr)
onto the Text-Fabric resource obtained from the SBLGNT treebanks.
The challenge is to make this data visual is useful ways.

# Hebrew Strong numbers
Stephen Ku has contributed Strong numbers linked to the etcbc4b version as in SHEBANQ.
Stitch this data unto a Text-Fabric dataset of the newest etcbc4c version.

The challenge is to construct a *slot mapping* from etcbc4c to etcbc4b (and etcbc4).

# Hebrew accents
David van Acker has accent data for Hebrew.
Add it as a module to the etcbc4c text-fabric dataset.

# Hebrew treebanks
Convert Hebrew treebanks (as indicated by Randall Tan) to Text-Fabric format,
and stitch them to the ETCBC data.

Now this is an interesting challenge, because the Hebrew Treebanks are based on
a different text (Westminster Leningrad Codex), and a different style of morphology (Groves Center).
Yet we think we can exploit the correspondence at the word level to stitch the trees of the one text
to the slots of the other text.

# Syriac data
There are large corpora in Syrica (Peshitta, ...).
Transform them into Text-Fabric, and gradually add linguistic analysis as feature modules to them.

# Text-Fabric to SHEBANQ
Adapt the
[notebooks](https://shebanq.ancient-data.org/tools?goto=shebanq)
that create shebanq data to text-fabric, assuming that all source data comes from a canonical text-fabric source.

# Pipeline from ETCBC to SHEBANQ
It is worthwhile to maintain a current version of the ETCBC data in Text-Fabric format in a
[Github repo](/dirkroorda/text-fabric-data).

This dataset should conform to certain fixed conventions as to feature names.
Ideally, these files should be derivable directly from the *qdf* source files of the ETCBC,
without third-party software intervening.

The next step is to generate the SHEBANQ data from the 
[text-fabric-data](/dirkroorda/text-fabric-data)
fully automatically, preferably triggered by a commit.

Then we can have a live, most recent version of the ETCBC data in SHEBANQ.

# Archiving

Produce a streamlined, rich **etcbc4c** version in text-fabric format,
and archive it in an independent repository, such as we did for the previous version,
[etcbc4b](https://easy.dans.knaw.nl/ui/datasets/id/easy-dataset:62732).

[Previous](Api)
[Next](Home)
