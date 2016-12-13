<a name="top">

[Previous](Home) -
[Next](Data-Model)

---

**walk through the**
[tutorial](/etcbc/text-fabric/blob/master/docs/tutorial.ipynb)
**after each major update**

It illustrates all implemented functions in a clear use case.

## 1.2.5

2016-12-13

* **documentation update**

## 1.2.0

2016-12-08

* **new**
  [`F.feature.freqList()`](Api#node-features)
  : get a sorted frequency list for any feature.
  Handy as a first step in exploring a feature.
* **new**
  [`TF.exportMQL()`](Api#export-to-mql) : export a whole dataset as a MQL database.
  Including all modules that you have loaded with it.
* **changed** The slot numbers start at 0, no longer at 1. 
  Personally I prefer the zero starting point, but Emdros insists on positive monads and objects ids.
  Most important is that users do not have to add/subtract one from the numbers they see in TF if they
  want to use it in MQL and vice versa.
