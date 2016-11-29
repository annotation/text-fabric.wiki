# At a glance

Take a text, put a grid around the words, and then leave out the words.
What is left, are the textual positions, or *slots*.

![Slots](DataModel/DataModel.001.jpeg)

Pieces of text correspond to phrases, clauses, sentences, verses, chapters, books.
Draw circles around those pieces, and then leave out their contents.
What is left, are the textual objects, or *nodes*.

![Nodes](DataModel/DataModel.002.jpeg)

Nodes can be connected to other nodes by *edges*. 
A basic function of edges is to indicate *containment*:
*this* node corresponds to a set of slots that is
contained in the slots of *that* node.
But edges can also denote more abstract, linguistic relations between nodes.

Nodes have types. Types are just a label that we use to make distinctions between word nodes,
phrase nodes, ..., book nodes.
The type assignment is an example of a *feature* of nodes: a mapping that assigns to each node
a piece of information. The type assignment has a name: **otype**, and every Text-Fabric dataset has
such a feature.

Nodes are linked to textual positions or *slots*.
Some nodes are linked to a single slot, others to a set of slots. 
Nodes of the first kind are identified with their slots, they have the same number as slot as as node.
Nodes of the second kind have an edge to every slot (which is also a node) that they are linked to.
The collection of these edges from nodes of the second kind to nodes of the first kind, is an example of a
*feature* of edges: a mapping that assigns to each pair of nodes a boolean value: is this pair a link or not.
This particular edge feature is called **oslots**, and every Text-Fabric dataset has such a feature.

This pair of node feature **otype** and edge feature **oslots** is called the *grid* of a 
Text-Fabric dataset.
It provides the structure of a text and its annotation, without the content of the annotations.
Even the text itself is left out!

![Grid](DataModel/DataModel.003.jpeg)

All other information is added to the grid as *features*: node features and edge features.
A feature is a special aspect of the textual information, isolated as a kind of module.
It is a collection of values which can be hung onto the grid. 
Or, using an other metaphor: features are strings that can be stitched unto the fabric.

On of the more basic things to add to the grid is the text itself.
Ancient texts often have several text representations, like original (unicode) characters
or transliterated characters.
With or without the complete set of diacritical marks.
In Text-Fabric we do not have to choose between them: we can package each representation into 
a feature, and add it to the fabric.

We call the collection of features the *fabric* of the dataset.
It is just a collection of strings (in the computing sense), precisely put into place.

![Fabric](DataModel/DataModel.004.jpeg)

# Model
Text objects:

* occupy arbitrary compositions of slots;
* carry a *type* (just a string label); all slots carry a single type, the *slot type*;
  e.g. *word* or *character*;
* can be annotated by *features* (key-value pairs)
* can be linked (directionally, labeled) to other text objects.

The data in Text-Fabric is organized as an annotated directed graph with a bit of additional structure.
The correspondence is

* text positions => the first so many slot numbers
* text objects => nodes
* links between text objects => edges
* information associated with text objects  => node features
* labels on links between text objects => edge features
* types of text objects => a special node feature called `otype` (read: object type)
* extent of text objects in terms of slots => a special edge feature called `oslots` (read: object slots)
* together, the `otype` and `oslots` feature are called the **grid** of a Text-Fabric dataset

# Representation
We represent the elements that make up such a graph as follows:

* nodes are integers, starting with 0, without gaps;
* the first `maxSlot` nodes correspond exactly with the slots, in the same order, where `maxSlot` is the number of slots;
* nodes greater than *n* correspond to general text objects;
* edges are ordered pairs of integers;
* values (for nodes and for edges) are strings (Unicode, utf8);
* node features are mappings of integers to strings;
* edge features are mappings of pairs of integers to strings;
* the `otype` feature maps
  * the integers `0..maxSlot` (including) to the *slot type*, where `maxSlot` is the last *slot*,
  * the integers `maxSlot+1..maxNode` (including) to the relevant text object types
* the `oslots` feature is an unlabeled edge feature, mapping all non-slot nodes to corresponding sets of slots;
  so there is an edge between each non-slot node and each slot *contained* by that node
* a Text-Fabric dataset is a collection of node features and edge features containing at least the
  grid features `otype` and `oslots`.

## More about the grid

Remember that the node feature `otype` and the edge feature `oslots` constitute the *grid* of a Text-Fabric dataset.

## otype

A node feature, which maps each node to a label. The label typically is the kind of object that the node represents, 
with typical values

    book
    chapter
    verse
    sentence
    clause
    phrase
    word

There is a special kind of object type, the *slot type*, which is the atomic building block of the text objects.
It is assumed that the complete text is built from a sequence of *slots*, from slot 0 till the last slot, where 
the slots are numbered consecutively. There must be at least one slot.

All other objects are defined with respect to the *slots* they contain.

The *slot type* does not have to be called `slot` literally. 
If your basic entity is `word`, you may also call it `word`. Slots are then filled with *words*.
You can model text on the basis of another atomic entity, such as `character`.
In that case, slots are filled with *characters*.

The only requirement is that all slots correspond exactly with the first so many nodes.
It is also assumed that there is at least one slot in the dataset.

So the `otype` feature will map node `0` on an object type, and this object type is the type of the
(things that fill the) slots.

We do not have to hard code the slot type in our program, we can find it in the grid data by looking at

    otype[0]

since there is always at least one slot.

## oslots

An edge feature, defining which slots are occupied by which objects.
There is an edge from each node to each slot it contains.

From this we can compute a nice node ordering, and node embedding relationships.
When Text-Fabric works with a dataset, it reads feature data files, and offers an API to process that feature data.
The main task of Text-Fabric is to make processing efficient, so that it can be done in interactive ways,
such as here in a Jupyter notebook. To that end, Text-Fabric

* optimizes feature data after reading it for the first time and stores it in binary form
  so that it can load fast in next invocations;
* precomputes additional data from the grid features in order to provide convenient API functions

In Text-Fabric, we have various ways of encoding this model:

* as plain text in `.tf` feature files
* as python datastructures in memory
* as compressed serializations of the same datastructures inside `.tfx` files inside `.tf` directories.

[Previous](Home)
[Next](File-formats)
