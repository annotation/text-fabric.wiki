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