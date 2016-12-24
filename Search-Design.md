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

or, asking for multiple types:

```
verse
clause
phrase
lex
word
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
verse book=Genesis
clause type=rela
phrase determined=yes
lex id=jc/
word number=pl
```

Every line in this search templates we call an *atom*: a node type plus a feature specification.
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

The most important characteristic of a yarn is its *thickness*, which we define as the number of nodes
in the yarn divided by the number of nodes in the fleece.

For example, a yarn consisting of the `book` node of Genesis only, has a thickness of 1/39, because
there are 39 books in the fleece.
A much thicker yarn is that of the verbs, which has a thickness of roughly 1/6.
A very thin thread is that of the word `<CQH` (which occurs only once) with a thickness of only 1/400,000.

# Spinning thin yarns

In order to find results, we have to further narrow down the search space.
In other words, we are going to spin our thick yarns into thinner and thinner yarns.
Before we can do that, we should make one thing clear.

## Connected by constraints

If the template above were complete, it would lead to a monstrous number of results.
Because a result of a template like this is any combination of verse-, clause-, phrase-, lex-, word nodes
that individually satisfy their own atom condition.
So the number of results is the product of the number of results of the individual atoms, which is pretty
enormous. 
It is hard to imagine a situation where these results could be consumed.

Usually, there are *constraints* active between the atoms. For example in a template like this:

```
1 verse book=Genesis
2    clause type=rela
3        phrase determined=yes
4            w:word number=pl
5
6 l:lex id=jc/
7 
8 w ]] l
```

The meaning of this template is that we look for a `verse` that 

* (1) claims to be in Genesis
* (2) has a clause whose type is `rela`
* (3) which in turn has a phrase of a determined character
* (4) which contains a word in the plural

There should also be a

* (6) lex object, identified by `jc/`

which is connected to the rest by the constraint that

* (8) the word of line 4 is contained in it.

Note that all atoms are linked by constraints into one network.
In graph theoretical terms: this template consists of exactly one
[connected component](http://www.analytictech.com/networks/graphtheory.htm).

If this were not so, we would have in fact two independent search tasks, where the result set
would be the (cartesian) product of the result sets of the separate components.

For example, if line 8 were missing, we would effectively search for things that match lines 1-4,
and, independently, for things that match line 6. And every result of the first part,
combined with any result of the second part, would be a valid result of the whole.

Well, Text-Fabric is nobody's fool: it refuses to accept two search tasks at the same time,
let alone that it wants to waste time to generate all the results in the product.
You will have to fire those search tasks one by one, and it is up to you how you combine the results.

The upshot it: **the atoms in the search template should form a network, connected by constraints**.

Text-Fabric will check this, and will only work with search templates that have only one connected component.

## Terminology

By now we have arrived at the idea that our search template is a graph underneath: 
what we have called *atoms* are in fact the nodes, and what we have called *constraints*, are the edges.

From now on, we will call the *atoms* **qnodes** and the constraints **qedges**. 
The **q** is to distinguish the nodes and the edges from the nodes and the edges of your dataset,
the *text* nodes and *text* edges. When we use the term *nodes* and *edges* we will always refer
to *text* nodes and edges.

When we are searching, we maintain a *yarn* for every *qnode*. This yarn starts out to be
the thick yarn as described above, but we are going to thin them.

We can also see how our query templates are really *topographic*: a query template is a piece of local
geography that we want to match against the data. 
Finding results is nothing else than instantiating *qnodes* of the search template by text nodes
in such a way that the *qedges* hold between the text edges.

## Spinning a qedge

![spin thin](SearchDesign/SearchDesign.004.jpeg)

So, where were we? We have spun thick threads based on the *qnodes* individually, but we have not done
anything with the *qedges*.
That is going to change now.

Consider this piece of search template:

```
phrase determined=yes
    w:word number=pl
```

The indent is an implicit way of saying that the "embeds" relation `[[` holds between the `phrase` and the `word`.
An equivalent formulation of the template is

```
p:phrase determined=yes
w:word number=pl
p [[ w

```

So our *qnodes* are `p` and `w`, and our *qedge* is `p [[ w`.
We will now check the pairs of (phrase, word)-nodes in the text, where the phrase node
is taken from the yarn of the qnode `p`, and the word from the yarn of the qnode `w`.

We can throw away some words from the yarn of `w`, namely those words that do not lie in 
a phrase that is in the yarn of `p`.
In other words: the words that are not contained in a determined phrase are out!

Similarly, we can throw out some phrases from the yarn of `p`, namely those phrases that do not contain
words in the yarn of `w`.
In other words: the phrases without plural words are also out.

This pass over the yarns at both sides of a qedge is a spin action. We spin this qedge, and the result
is that the two yarns become spun more thinly.

## Spinning all qedges

If we have more than one qedge, we will spin all qedges. 
After spinning a qedge, the yarns involved may have changed.
If that is the case, it might make sense to re-spin other qedges that are involved in the changed yarns.

That is exactly what we do.
We keep spinning, until the yarns have stabilized.

A few key questions need to be addressed:

* do the yarns stabilize?
* if they stabilize, what have we got?
* is this an efficient process?

### Termination of spinning

Yes, spinning qedges until nothing changes anymore terminates, provided you do not try to spin
qedges that are up-to-date.
If the yarns around an edge have not changed, it does not make sense to spin that qedge.
I have a proof of this elsewhere.

### What have we got?
After spinning, it is guaranteed that we have not thrown away results.
All nodes that are parts of valid results, are still in the yarns.

But, conversely, can it be that there are still nodes in the yarns that are not part of a result?
Yes, that is possible.

Only when the graph of qnodes and qedges does not have a cycle, we know that all members of all yarns
occur at least once in a result.
I have a proof of this elsewhere.

Quite a few interesting queries, however, have cycles in in their graphs.
So, in those cases, spinning qedges will not cause the maximal narrowing down of the search space.

### Efficiency
And that raises the question: how effective is the process of spinning qedges?

The answer is: it depends. If your qnodes have strong conditions on them, so that the first yarn is already
very thin, then every yarn that is connected to this one by a qedge has also the chance to get very thin
after spinning.

But if none of the yarns is thin at the outset, spinning qedges will not result in appreciable thinning of the
yarns, while it might be an enormous amount of work, depending on the actual relations involved.

The good news is that it is possible to detect those situations.
Text-Fabric estimates whether it makes sense to spin a qedge, and if not, it will just skip spinning that edge.
Which will make the final result gathering (stitching) more expensive.

There is more to efficiency than this. It turns out that the strategy by which you select the next qedge
to be spun, influences the efficiency.
In general, it is best to always start with the thinnest yarns, and select edges that affect them.
Also here there is complication: not every qedge is equally expensive when computed over a yarn.
It might be better to compute a cheaper edge over a thicker yarn.

# Stitching

---
[Previous](Data-Model) -
[Next](File-formats)
