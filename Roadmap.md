<a name="top">

Last updated: 2016-12-23

# Text-Fabric API

## Text-API

Build the
[T-Api of](http://laf-fabric.readthedocs.io/en/latest/texts/ETCBC-reference.html#texts)
Laf-fabric into text-fabric.
This API takes care of all matters that have to do with representing the actual text.

- [x] multilingual book names
- [x] sectioning: from passage indicators to nodes and back
- [x] definition of text formats in the `otext` config feature, plus compilation into working
      text representation functions
- [x] apply text representations to arbitrary sets of words

## Feature construction

- [x] Streamline the generation of new features from other data.

The API function [`save()`](Api#saving-features) does this.
It can save arbitrary data of the right shape into a new features.
As an example, see
[tfFromLAF](/etcbc/text-fabric/blob/master/docs/tfFromLAF.ipynb)
where we used this to generate the Text-Fabric representation of the *etcbc4c* data set from a LAF-Fabric representation.

## Search

- [x] Make a native query system: Search

A native, declarative search system is a good thing to have in TF,
because then you can combine various ways of data retrieval.

I am implementing an MQL like system of queries, but with differences:

* cleaner syntax:
  * using Python-like indents for expressing embedding
  * no quotes needed anywhere
* the search template is not a tree but a graph
* the order of elements at the same level is free by default
  * but you can put in order constraints as loose and as strict as you like
  * you can add extra constraints for embedding
  * you can work with object types such as
    [lex](https://etcbc.github.io/text-fabric-data/features/hebrew/etcbc4c/otype.html) 
* the results are delivered as tuples of text-fabric nodes, from which you can get
  every information you want to further retrieve
* the implementation is completely new
  * done in pure Python
  * with a funny metaphor:
    * spinning yarns from wool
    * stitching yarns together into results

Currently the status is

- [x] Spinning works fast enough
- [x] Stitching: implementation plan ready, it works
- [x] Search language: definition is ready, implementation done, was straightforward
- [x] API interface: implemented and documented
- [x] Correctness proofs: certain parts of the algorithm are such that it needs to be proven that
      * it terminates
      * achieves the stated goal.
      This lead to some surprising consideration, made clear that some things are harder than expected,
      but the result is still sufficient to base further work on
- [x] Documentation: in progress. I have written a document to explain the idea of the implementation.

See the
[searchTurial](https://github.com/ETCBC/text-fabric/blob/master/docs/searchTutorial.ipynb)
to see what works.

## MQL functions

- [x] Provide a MQL export function.
      So you can turn your Text-Fabric resource into a queryable MQL database.

Especially in conjunction with [Feature construction](#feature-construction)
the export function is a powerful feature.
With relative easy you can construct your own additions to the etcbc data, such as tree structures,
accent patterns, Strong numbers.
And in one go you can incorporate all that data together with the base data into a fresh MQL database.

I do not want to make TF dependent on Emdros, because Emdros is not on Github and not easy to install.
For a fruitful cooperation between TF and Emdros, TF should be able to talk with Emdros via Python bindings.
At the moment, Emdros does not talk Python3. Even if you want to talk in Python2, you have to build
Emdros from source. On the Mac, that means: installing Xcode.
Then building Emdros requires making a lot of choices.

## Feature Documentation

- [x] Create a new feature documentation, analogous to
      [on SHEBANQ]()
      but now on the Wiki of the 
      [text-fabric-data github repo](/etcbc/text-fabric-data).

it has become much easier for others to contribute to the documentation, and the documentation is
also closer to the data.

I do not compile frequency lists any more, because it is now very easy to do that yourself in Text-Fabric
with the new 
[`freqList()`](Api#node-features)
function.
Basically it is has been a conversion from `.rst` to *gfm* (github-flavoured markdown)
plus fitting them in in github pages and the
[Jekyll static page generator](https://jekyllrb.com/docs/home/).

# Data Preparation

## Prepare ETCBC4C dataset in .tf format

Adapt the
[notebooks](https://shebanq.ancient-data.org/tools?goto=shebanq)
that create shebanq data to text-fabric, assuming that all source data comes from a canonical text-fabric source.

- [x] ketiv / qere. Although there is a new qere feature in the etcbc4c, it does not fit our purpose well
      because there is no asscociated trailer feature for qeres.
      My earlier approach by getting this from other files at the etcbc4c must be continued.
      An other thing: when there is no ketiv/qere I do not want the qere to be the empty string, but
      non-existent. That will make this feature much smaller, and the logic is better: if there is a qere, take it
      (even if it is the empty string), and if not, take the `g_word_utf8` as usual. 
- [x] Lexicon: I will create a new kind of node type: `lexeme`, which contains the lexemes and every lexeme node
      will be linked to the slots that are filled by its occurrences.
      So you can get the lexeme of a word occurrence at slot s by `L.u(s, 'lexeme')`, and by `L.d(l, 'word')`
      you get all the occurrences of a lexeme. This is new, and it will also show up in the MQL export,
      maybe it will give rise to interesting queries.
- [x] There is also paragraph information, with hierarchical numbers for clause atoms,
      indicating a paragraph structure.
- [x] Phonetic representation. Here is the
      [phono notebook](https://rawgit.com/ETCBC/text-fabric/master/phono/phonoTf.html)
      adapted to the subtle differences of the text features.
      I have added a new format: `text-phono-full`.

## Migrate some existing notebooks from LAF-Fabric to Text-Fabric

- [ ] Especially the ones that are mentioned at the
      [tools pages](https://shebanq.ancient-data.org/tools)
      of SHEBANQ.
- [x] Parallels: Done. I prefer to replace this by the new algorithm of Avi Shidman and Moshe Koppel.
      Martijn has made an implementation already, which has to be polished a bit.
- [x] 2 Kings notebook: a case study of Martijn to the parallels of certain chapters in 2 Kings.
- [ ] Valence. In order to continue the work with Janet on verbal valence in the SYNVAR project.

# Pipeline from ETCBC to SHEBANQ

- [ ] Maintain a current version of the ETCBC data in Text-Fabric format in a
      [Github repo](/etcbc/text-fabric-data).
- [ ] Generate the SHEBANQ data from the 
      [text-fabric-data](/etcbc/text-fabric-data)
      fully automatically, preferably triggered by a commit.

This dataset should conform to certain fixed conventions as to feature names.
Ideally, these files should be derivable directly from the *qdf* source files of the ETCBC,
without third-party software intervening.

Then we can have a live, most recent version of the ETCBC data in SHEBANQ.

Constantijn and I will start discussing details on this in January 2017. 

# Other Corpora

## Greek data

- [x] Convert the
      [SBLGNT treebank data](https://github.com/biblicalhumanities/greek-new-testament/tree/master/syntax-trees/sblgnt)
      [here](https://github.com/ETCBC/gnt2emdros)
      to a Text-Fabric data source. 

Preparatory work done by Cody Kingham.
On Friday 2016-12-02 Cody and Dirk achieved a full conversion from SBLGNT to TF.
On Tuesday 2017-01-03 Cody abd Dirk made a first TF export and put it on Github, with documentation.
There are still a few rough edges.

## Greek manuscripts

- [ ] Stitch Tommy Wasserman's
      [560 transcriptions of Jude](http://dx.doi.org/10.17026/dans-xcz-cqbr)
      onto the Text-Fabric resource obtained from the SBLGNT treebanks.

The challenge is to make this data visual is useful ways.

## Syriac data
There are large corpora in Syrica (Peshitta, ...).

- [ ] Transform them into Text-Fabric, and gradually add linguistic analysis as feature modules to them.

# Enrich Hebrew data by contributions from outside ETCBC

## Hebrew Strong numbers
Stephen Ku has contributed Strong numbers linked to the etcbc4 version as in SHEBANQ.

- [x] Stitch this data unto a Text-Fabric dataset of the newest etcbc4c version.
- [x] The challenge is to construct a *slot mapping* from etcbc4c to etcbc4b (and etcbc4).

## Hebrew accents
David van Acker has accent data for Hebrew.

- [ ] Add it as a module to the etcbc4c text-fabric dataset.

## Hebrew treebanks

- [ ] Convert Hebrew treebanks (as indicated by Randall Tan) to Text-Fabric format,
      and stitch them to the ETCBC data.

Now this is an interesting challenge, because the Hebrew Treebanks are based on
a different text (Westminster Leningrad Codex), and a different style of morphology (Groves Center).
Yet we think we can exploit the correspondence at the word level to stitch the trees of the one text
to the slots of the other text.

# Archiving

## Archiving at Github/Zenodo

- [x] Collect significant data sources on github, preferably in 
      [text-fabric-data](https://github.com/ETCBC/text-fabric-data)
      Whenever a data set is has crystallized out, archive a snapshot at
      [Zenodo](https://zenodo.org).

## Archiving at DANS

- [ ] Produce a streamlined, rich **etcbc4c** version in text-fabric format,
      and archive it in an independent repository, such as we did for the previous version,
      [etcbc4b](https://easy.dans.knaw.nl/ui/datasets/id/easy-dataset:62732).

---
[Previous](Api) -
[Next](Home)
