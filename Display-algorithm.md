# The problem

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