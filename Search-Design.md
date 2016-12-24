<a name="top">

# At a glance

![fabric](Images/searchFabric.jpg)

The search space is a massive fabric of interconnected material.
In it we discern the structures we are interested in: little pieces of fabric,
also with interconnected material.

When we search, we have a fabric in mind, woven from specific material, stitched
together in a specific manner.

Search in Text-Fabric works exactly like this: you give a sample patch,
and Text-Fabric fetches all pieces of the big fabric that match your patch.

![patch](SearchDesign/SearchDesign.001.jpeg)

The textile metaphor is particularly suited for grasping the search part of Text-Fabric,
so I'm going to stick to it for a while.
I have used it in the actual code as well, and even in the proofs that certain parts
of the algorithm terminate and are correct.
Yet it remains a metaphor, and the fit is not exact.

The basic pattern of search is this:

textile | text | example
---|---|---
take several fleeces | pick the nodes corresponding to a node type | `word`s, `phrase`s, `clause`s, `verse`s
spin thick yarns from them | filter by feature conditions | `part-of-speech=verb` gender=`f` `book=Genesis`
spin the yarns further into thin yarns | throw away nodes that do not have the right connections | feature conditions on a verse also affect the search space for sentences, clauses, etc., and vice versa
stitch the yarns together with thread | build results by selecting a member for every filtered node set | `word` node `123456` in `phrase` node `657890` in `clause` node `490567` in `verse` node `1403456`

We will explain the stages of the fabrication process in detail.

# Fleece

![fleece](SearchDesign/SearchDesign.002.jpeg)


---
[Previous](Data-Model) -
[Next](File-formats)
