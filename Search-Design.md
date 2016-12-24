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

A fleece corresponds with a very simple search template
that asks for all objects of a given type:


```
word
```

or

```
clause
```

Fleeces are the raw material from which we fabricate our search results.

Every node type, such as `word`, `sentence`, `book` corresponds to a fleece. 
In Text-Fabric, every node has exactly one node type, so the whole space is neatly divided into
a small set of fleeces.

The most important characteristic of a fleece is it size: the number of nodes in a node type.

# Spinning thick yarn

![spin thick](SearchDesign/SearchDesign.003.jpeg)

Consider search templates where we ask for specific members of a node type, by giving
feature constraints:

```
word part-of-speech=verb
```

or

```
book name=Genesis
```

These search templates we call *atoms*: a node type plus a feature specification.

The result of an atom is the set of all nodes in that node type that satisfy those feature conditions.

Finding the results of an atom corresponds with first thing that we do with a fleece:
*spin* a thick *yarn* from it.
Yarns in general are obtained by spinning fleeces, i.e. by filtering node sets that correspond to
a node type.

A search template may contain multiple atoms.
Text-Fabric collects all atoms of a template, grabs the corresponding fleeces,
and spins thick yarns from them.
For each atom it will spin a yarn, and if there are several atoms referring to the same node type,
there will be several yarns spun from that fleece.

This spinning of thick yarns out of fleeces happens in just one go.

All fleeces together contain exactly all nodes, so Text-Fabric walks in one pass over all nodes,
applies the feature conditions, and puts the nodes into the yarns depending on which conditions apply.

By the way, for the Hebrew dataset, we have 1.4 million nodes, and a typical pass requires a fraction
of a second.

# Spinning thin yarns

# Stitching

---
[Previous](Data-Model) -
[Next](File-formats)
