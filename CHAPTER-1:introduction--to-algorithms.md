# CHAPTER 1:introduction  to algorithms

---

## Introduction

- An algorithm is a set of instructions for accomplishing a task. Every 
piece of code could be called an algorithm

---

## Binary search

- Binary search is an algorithm; its input is a sorted list of elements  . If an element you’re  
looking for is in that list, binary search returns the position  where it’s located. Otherwise, binary search returns null.
With binary search, you guess the middle number and eliminate half the remaining numbers every time. Binary search only works when your list is in sorted order. 

---

## Logarithms

- You may not remember what logarithms are, but you probably know what 
exponentials are. log10
 100 is like asking, “How many 10s do we multiply 
together to get 100?” he answer is 2: 10 × 10. So log10
 100 = 2. Logs are the 
lip of exponentials.In this book, when I talk about running time in Big O notation (explained 
a little later), log always means log2
. When you search for an element using 
simple search, in the worst case you might have to look at every single 
element. So for a list of 8 numbers, you’d have to check 8 numbers at most. 
For binary search, you have to check log n elements in the worst case. For 
a list of 8 elements, log 8 == 3, because 23 == 8. So for a list of 8 numbers, 
you would have to check 3 numbers at most. For a list of 1,024 elements, 
log 1,024 = 10, because 210 == 1,024. So for a list of 1,024 numbers, you’d 
have to check 10 numbers at most.