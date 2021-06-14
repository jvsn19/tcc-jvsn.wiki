# De Bruijn Graph
## What is it?
In Graph Theory, the De Bruijn Graph is a **directed** that represents a string S divided in substrings of lenght k (called *k-mers*). For example:
```
S = ABCABCD; k = 3
ABC, BCA, CAB, ABC, BCD
```
An edge between those k sets occurs when, giving a "shift operation", if a suffix of one of the k-mers matches with another's prefix. For example, there is an edge between ABC and BCA since the suffix BC in A(BC) matches with the prefix BC in (BC)A.
```
ABC -> BCA, BCD
BCA -> CAB
```
#### OBS: Note here that the *k-mer* ABC matches with two other *k-mers*