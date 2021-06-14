# What is it?
The Bloom filter is a space efficient hash-based data structure, designed to test whether an element is in a set. It consists of a bit array of m bits, initialized with zeros, and h hash functions. To insert or test the membership of an element, h hash values are computed, yielding h array positions. The insert operation corresponds to setting all these positions to 1. The membership operation returns yes if and only if all of the bits at these positions are 1. A no answer means the element is definitely not in the set. A yes answer indicates that the element may or may not be in the set. Hence, the Bloom filter has one-sided errors. The probability of false positives increases with the number of elements inserted in the Bloom filter. When considering hash functions that yield equally likely positions in the bit array, and for large enough array size m and number of inserted elements n, the false positive rate F is:
```
F≈(1−e−hn/m)h=(1−e−h/r)h

where r = m/n is the number of bits per element. 
For a fixed ratio r, minimizing Equation 1 yields the optimal number of hash functions h≈0.7r, for whichF is approximately 0.6185r. 
Solving Equation 1 for m, assuming that h is the optimal number of hash function, yields m ≈ 1.44log2(1/F)n.
```