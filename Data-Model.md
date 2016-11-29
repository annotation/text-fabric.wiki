# Text-Fabric data model
Text with annotations is modeled as a sequence of text positions, started with 0, without gaps.
These are the *slots*. Text objects:

* are arbitrary compositions of slots, slots by themselves also function as text objects;
* are identified by numbers; the first non-slot text object starts just after the last slot;
* carry a *type* (just a string label); and all slots carry the same type, the *slot type*;
  e.g. *word* or *character*;
* can be annotated by *features* (key-value pairs)
* can be linked (directionally, labeled) to other text objects;

This model suffices to represent intricate text with many complicated and structured annotations.

The data in Text-Fabric describes an annotated directed graph with a bit of additional structure.
The correspondence is

* text positions => the first so many slot numbers
* text objects => nodes
* links between text objects => edges
* information associated with text objects  => node features
* labels on links between text objects => edge features
* types of text objects => a special node feature called `otype` (read: object type)
* extent of text objects in terms of slots => a special edge feature called `oslots` (read: object slots)
* together, the `otype` and `oslots` feature are called the **skeleton** of a Text-Fabric dataset

We represent the elements that make up such a graph as follows:

* nodes are integers, starting with 0, without gaps
* edges are ordered pairs of integers
* values (for nodes and for edges) are strings (Unicode, utf8)
* node features are mappings of integers to strings
* edge features are mappings of pairs of integers to strings
* the `otype` feature maps the integers `0..maxSlot` (including) to the *slot type*, 
  where `maxSlot` is the last *slot*, and the integers `maxSlot+1..maxNode` (including)
  to the relevant text obbject types
* the `oslots` feature is an unlabeled edge feature, mapping all non-slot nodes to the set of slots
  corresponding to them. So there is an edge between each non-slot node and each slot "contained" by that node
* a Text-Fabric dataset is a collection of node features and edge features containing at least the
  skeleton features `otype` and `oslots`.

When Text-Fabric works with a dataset, it reads feature data files, and offers an API to process that feature data.
The main task of Text-Fabric is to make processing efficient, so that it can be done in interactive ways,
such as here in a Jupyter notebook. To that end, Text-Fabric

* optimizes feature data after reading it for the first time and stores it in binary form
  so that it can load fast in next invocations;
* precomputes additional data from the skeleton features in order to provide convenient API functions

In Text-Fabric, we have various ways of encoding this model:

* as plain text in `.tf` feature files
* as python datastructures in memory
* as compressed serializations of the same datastructures inside `.tfx` files inside `.tf` directories.