![logo](https://raw.github.com/dirkroorda/text-fabric/master/docs/tf.png)

Text-Fabric is a Python3 package for Text plus Annotations.

It provides a data model, a text file format, and a binary format for (ancient) text plus
(linguistic) annotations.

The emphasis is lean and mean data processing and result serializing.

# Install

Have [Python3](https://www.python.org/downloads/) on your system.

Optionally install [Jupyter](http://jupyter.org) as well:

    (sudo) pip(3) install jupyter```

Install Text-Fabric:

    (sudo) pip(3) install text-fabric

Get (Hebrew) data:

    cd ~/github
    git clone https://github.com/dirkroorda/text-fabric-data

Start programming: write a python script or code in the Jupyter notebook

    cd somewhere-else
    jupyter notebook

Enter the following text

    from tf.fabric import Fabric
    TF = Fabric()
    T = TF.load('sp lex')

Maybe you have to tell Text-Fabric exactly where your data is.
If you cloned the data into ~/github, Text-Fabric can find it.
Otherwise you have to say something like:

    TF = Fabric(locations='mydirectory/text-fabric-data/hebrew/etcbc4c')

You might want to consult the
[notebooks](https://github.com/dirkroorda/text-fabric/tree/master/docs)
in this repo.

# About

Most ideas derive from an earlier project, 
[LAF-Fabric](https://github.com/dirkroorda/laf-fabric).
We have taken out everything that makes LAF-Fabric complicated and is not essential for the
kind of data processing we have in mind.

[Motivation](http://www.slideshare.net/dirkroorda/text-fabric)

[Data](https://github.com/dirkroorda/text-fabric-data)

[Previous](Roadmap)
[Next](Data-Model)

