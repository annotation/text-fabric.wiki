<a name="top">

![logo](https://raw.github.com/Dans-labs/text-fabric/master/docs/tf.png)

Text-Fabric is a Python3 package for Text plus Annotations.

It provides a data model, a text file format, and a binary format for (ancient) text plus
(linguistic) annotations.

The emphasis of this all is on:

* data processing
* sharing data
* contributing modules

A defining characteristic is that Text-Fabric does not make use of XML or JSON,
but stores text as a bunch of features.
These features are interpreted against a *graph* of nodes and edges, which make up the
abstract fabric of the text.

# Install

Have [Python3](https://www.python.org/downloads/) on your system.

Optionally install [Jupyter](http://jupyter.org) as well:

```sh
(sudo) pip(3) install jupyter
```

Install Text-Fabric:

```sh
(sudo) pip(3) install text-fabric
```

Get (Hebrew) data:

```sh
cd ~/github
git clone https://github.com/Dans-labs/text-fabric-data
```

Start programming: write a python script or code in the Jupyter notebook

```sh
cd somewhere-else
jupyter notebook
```

Enter the following text

```python
from tf.fabric import Fabric
TF = Fabric(modules=['my/dataset'])
api = TF.load('sp lex')
api.makeAvailableIn(globals())
```

Maybe you have to tell Text-Fabric exactly where your data is.
If you cloned the data into `~/github`, Text-Fabric can find it.
Otherwise you have to say something like:

```python
TF = Fabric(locations='mydirectory/text-fabric-data', modules='my/dataset')
```

You might want to consult the
[tutorial](/Dans-labs/text-fabric/blob/master/docs/tutorial.ipynb)
in this repo.
It contains a lot of test cases and elementary examples of what Text-Fabric can do.

# About

Most ideas derive from an earlier project, 
[LAF-Fabric](https://github.com/Dans-labs/laf-fabric).
We have taken out everything that makes LAF-Fabric complicated and is not essential for the
kind of data processing we have in mind.

[Motivation](http://www.slideshare.net/dirkroorda/text-fabric)

[Data](https://github.com/Dans-labs/text-fabric-data)

---
[Previous](Roadmap) -
[Next](News)

