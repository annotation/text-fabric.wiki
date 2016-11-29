Last updated: 2016-11-29

# T-API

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
[tfFromLAF](/dirkroorda/text-fabric/blob/master/docs/tfFromLAF.ipynb).
where we used this to generate the Text-Fabric representation of the *etcbc4c* data set from a LAF-Fabric representation.

It is already very easy to write out a dictionary as a tf data file.
