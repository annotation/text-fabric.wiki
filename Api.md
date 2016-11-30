# Importing and calling Text-Fabric

    from tf.fabric import Fabric
    TF = Fabric(locations=directories)

Here directory is a single directory name as string, or an iterable of directories.
These directories will be searched for `.tf` files (non-recursively), and an index of features will be made.
If a `.tf` file name occurs in multiple directories, the last one encountered will be used.

The locations list is prepended with a few standard directories, such as

    ~/Downloads
    ~/text-fabric-data
    ~/github/text-fabric-data
    .
    
in that order. 
So if you have stored your main LAF-Fabric dataset in `text-fabric-data` in your home directory,
you do not have to pass a location to Fabric.
If you want to add features from outside this dataset, you can add the directories that contain them
to the `locations` parameter.
In this way you can easily override certain features in the main dataset by your own features.

# Loading features

    T = TF.load(features)

where `features` is a string containing space separated feature names, or an iterable of feature names.
The feature names are just the file names without directory information and without extension.

# Saving features

    TF.save(nodeFeatures=nodeFeatures, edgeFeatures=edgeFeatures, metaData=metaData)
    
Saves all features specified in `nodeFeatures` and `edgeFeatures`.
These parameters are dicts, mapping a feature name to its data.

The data of a node feature is a dict with nodes as keys (integers!) and strings as (feature) values.

The data of an edge feature is a dict with nodes as keys, and sets of dicts as values.
The sets should be sets of nodes (integers!), and the dicts should have nodes as keys, and strings as values.

It is this easy to export new data as features: build the data, feed it to `TF.save()` and there you go.

The data will be written to the very last location in the list of locations that you specified when calling
`Fabric()`.

# Navigating nodes

Most processing boils down to walking through the nodes by visiting node sets in a suitable order.
Occasionally, during the walk you might want to visit embedding or embedded nodes to glean
some feature information from them.

## Walking through nodes

    for n in T.N():
        action

A generator that walks through all nodes in the canonical order.

**NB**: Later, under *Features* there is another convenient way to walk through nodes.

## Layers

Here are the methods by which you can navigate easily from a node to its embedders and embeddees.

    T.L.u(node, otype=nodetype)
    
Produces an ordered tuple of nodes **upward** from `node`, i.e. embedder nodes of `node`.

    T.L.d(node, otype=nodetype)
    
Produces an ordered tuple of nodes **downward** from `node`, i.e. embedded nodes of `node`.

In both the `.u` and `.d` methods, if the `otype` parameter is present, the result is filtered
and only nodes with `otype=nodetype` are retained.

## Sorting nodes

    T.sorted(nodeset)
    
delivers `nodeset` as a tuple sorted by the canonical ordering.
Briefly:

* embedders come before embeddees,
* earliers stuff comes before later stuff,
* if a verse coincides with a sentence, the verse comes before the sentence, because verses generally
  contain sentences and not the other way round
* if two objects are intersecting, but none embeds the other, the one with the smallest slot that does not occur
  in the other, comes before.
  
# Node features

    T.Fall()

Returns a sorted list of all usable, loaded feature names.

    T.F.feature.v(node)
    
Get the value of a `feature` for `node`.
The feature name can be used unquoted if it is a valid python identifier.
If not, you should say:

    T.Fs('feature').v(node)

This works for all feature names, so you can call features programmatically.

    T.F.feature.s(value)
    
This is the other way to walk through nodes: it returns a generator of all nodes in the canonical order
that have the value `value` for the feature `feature`.

## Skeleton feature otype

`otype` is a special node feature and has additional capabilities.

* `T.F.otype.slotType` is the node type that can fill the slots (usually: `word`)
* `T.F.otype.maxSlot` is the largest slot number
* `T.F.otype.maxNode` is the largest node number
* `T.F.otype.all` is a list of all *otypes* from big to small (from books through clauses to words)

# Edge features

    T.Eall()

Returns a sorted list of all usable, loaded edge names.

    T.E.feature.f(node)
    
Get the nodes reached by edges **from** `node`.
The result is an order tuple (again, in the canonical node ordering).
The members of the result are just nodes, if `feature` describes edges without labels.
Otherwise the members are pairs (tuples) of a node and a value.

    T.E.feature.t(node)

Same as `.f`, but now you get the nodes that are **to** `node`.

Again, `T.Es('feature')` is the same as `T.E.feature`, but works also if `feature` is not a valid python
identifier.

## Skeleton feature oslots

`oslots` is a special edge feature and is mainly used to construct other parts of the API.
It has less capabilities, and you will rarely need it.
It does not have `.f` and `.t` methods, but an `.s` method instead.

    T.E.monads.s(node)
    
Gives the sorted list of slot numbers linked to `node`.

# Messaging

Error and informational messages can be issued, with a time indication.

    T.info(msg, tm=True, nl=True)
    T.error(msg, tm=True, nl=True)
    T.indent(level=None, reset=False)

`info()` sends the message to standard output, `error()` to standard error.
In a Jupyter notebook, the standard error is displayed with a reddish background color.

If you want to suppress the time info, say `tm=False`.

If you want to suppress the newline at the end, say `nl=False`.

`indent()`
You can indicate a level, which must be an integer.
Subsequent `info()` and `error()` will display their messages with an indent.
Timers at different levels are independent of each other. 
If `reset`, the elapsed time to 0 at this level will be set to 0. 
    
[Previous](Optimizations)
[Next](Roadmap)
