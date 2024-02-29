# The problem

## Text as nodes

A node in Text-Fabric stands for a textual object within a corpus.
Every node is linked to a set of slot nodes: the basic textual positions in a corpus.

```
1       2          3       4          5       6     7       8   9             slots 
The     great     (his     words)     man     leapt         the window

 100={1,2,3}               101={4,5,6,7,8,...}
>speaker1       speaker1<  >speaker2
        110={2,3} 
        >edited-------<               120={5,6}
                                      >damaged-<    130={7}
                                                    >missing<
                  1001={3,4}                             
                  >phrase-------<         
1000={1,2,5}                     1000-cted    1002={6} 1003={7,8,9}
>phrase----------<...............>phrase---<  >phrase< >phrase---------<
2004={1,2,3,4,5,6,7,8,9}
>clause----------------------------------------------------------------<
2005={1,2,3,4,5,6,7,8,9,...}
>sentence--------------------------------------------------------------------------<
```

Above you see the text and the slot nodes.
Below you see the other nodes, together with the slot nodes they are linked too.

## Plain display

The function `plain(n)` must display the text corresponding to node `n`.

Examples:

* `plain(1) =` The
* `plain(100) =` The great (his
* `plain(1000) =` The great : man

## Pretty display

The function `pretty(n)` must display the structure corresponding to node `n`.

Examples:

* `pretty(1) =` `[` The `]`
* `pretty(100) =` `speaker1: `[phrase {` The `} {` great `} : [phrase(edited {`(his`}`
* `pretty(1000) = `[phrase {` The `} {` great `} : {` man `}]`

Real examples:

* [BHSA](https://nbviewer.jupyter.org/github/annotation/tutorials/blob/master/bhsa/display.ipynb)
* [Uruk](https://nbviewer.jupyter.org/github/annotation/tutorials/blob/master/uruk/jumps.ipynb)
* [Old Babylonian](https://nbviewer.jupyter.org/github/annotation/tutorials/blob/master/oldbabylonian/display.ipynb)
* [DSS](https://nbviewer.jupyter.org/github/annotation/tutorials/blob/master/bhsa/dss.ipynb)


## Problem statement

Given a set of nodes and their linking to slots, find a way to represent an arbitrary node the `plain` way and
the `pretty` way.
The representations must contain contributions of all nodes that are linked to the same slots as the node to be
displayed, and the visual layout of these contributions must match the spatial relationships of the nodes,
such as sequential order (defined by the slots) or embedding (defined by the links to the slots), plus all the
other ways that two subsets of a sequence can be spatially related to each other.

## The easy case

When all nodes involved constitute a proper hierarchy, it is straightforward to map them to a nest of HTML `<span>` or `<div>` elements with the same hierarchy.

## The general case

In practice, nodes almost never form a pure hierarchy:

1. nodes can be linked to non-consecutive segments of slots (gaps)
2. nodes can be organized in a few proper hierarchies, mutually incompatible
3. nodes can be organized in a hierarchy with violations
4. nodes can have long-distance links

## Solution strategies

1. Implement the hierarchical case and cater for violations by means of workarounds
2. Implement the hierarchical case identify patterns in the violations and implement those patterns
3. Do not bother about hierarchy, decorate each node according to all relationships it is in

Text-Fabric is now at stage 2 and then only half way.

## Non-hierarchical patterns

### Gap

The BHSA has nodes with gaps, such as `phrase`, `clause`, `sentence`. It also has companion node types:
`phrase_atom`, `clause_atom`, `sentence_atom` that  consist of the continuous chunks inside their gapped
brothers.

In the example above, phrase 1000 has two phrase atoms.

Text-Fabric identifies a pattern called *hasChunks* for types like `phrase`, and `phrase_atom` is *chunkOf*
`phrase`.

When the display algorithm needs to display a phrase, it descends to its atoms, displays those, and where the
original phrase has a gap, the border of the phrase atoms around the gap will be dashed.

### Cluster

Uruk, Old Babylonian, Dead Sea Scrolls are corpora with cluster structures for indicating missing/damaged/uncertain text or other properties of sequences of signs.
They are often not properly embedded in each other, nor in the rest of the nodes.

In Uruk we rely on custom code to make a proper representation of clusters.

In Text-Fabric itself there is already a scaffold to deal with clusters, but it is not yet fully employed.

One of the problems is when a sign is contained in several clusters. When we display a cluster, we descend to the nodes  within that cluster, find signs and other clusters, unravel the clusters, find signs and other clusters, and if we do not keep track of signs that we have already seen, we will display some signs multiple times.

When Text-Fabric calls `pretty` and `plain`, it collects all nodes it encounters in a `seen` set.

### Going generic

Instead of waiting untill we bump into new patterns on which our display algorithms will break, we can also try to do a good generic job. But how?

We are in Text-Fabric, so we have easy access to all nodes involved, and we know their spatial relationships.
So we can start with the slots, compute all nodes that are linked to each slot, and order them.
Maybe we discover that there are 10 different kind of nodes that can surround the slots of interest.
We can order those nodes in terms of size. Then we have an order list of 10 node types, biggest first, smallest last. Then we can draw ten borders around each slot, in that order, and let the borders of adjacent slots connect. A left/right border that corresponds to a node that has a gap there, will become a dashed border.
If the node continues there, there will be no border. If the node starts or end there, there will be a solid border.

This is only an idea, and probably it will not work without a lot of additional care.

# Challenge to the reader

**Anyway, you're invited to come up with a surprising solution! Something out-of-the-box and yet practical.**

## Additional requirements:

* we want to be able to highlight every node that occurs in a `pretty` or `plain` display
* we want to be able to display additional feature information in `pretty` displays
* we want to be able to reduce `pretty` displays by going `plain` for certain types of nodes
  (e.g. when we `pretty` a sentence, we want to be able to decide whether to drill down
  to the words or only to the phrases)
* we want to be able to draw in additional graphics if the data set defines
  a mapping between nodes and pieces of graphical material (now only  in Uruk)

## Additional devices:

* Text-Fabric knows already a lot about the nodes. You may use that information.
  It is in the `F E T L C` APIs
* If corpus-dependent traits are really needed, you may provide them in a YAML file.
  There is already a format for such information.
  See [app-default](https://github.com/annotation/app-default/blob/master/code/config.yaml).
  To see how that information transpires into Text-Fabric, run `A.showContext()` after loading a corpus.

## Things to avoid

Currently, there is still corpus dependent Python code in some apps.
This whole effort is meant to reduce the size of that code.
So we discourage new hooks for corpus dependent code.

# Interested?

Let me know!

How?

* Create an issue in this repo?
* On Slack (ancient-data or etcbc) if you're already there?
* Mail (text.annotation@icloud.com)

What are the rewards?

Recognition and involvement.
