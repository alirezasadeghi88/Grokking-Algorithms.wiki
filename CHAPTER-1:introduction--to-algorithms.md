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

---

## Running time

- Any time I talk about an algorithm, I’ll discuss its running time. 
Generally you want to choose the most eicient algorithm—
whether you’re trying to optimize for time or space.
Back to binary search. How much time do you save by using 
it? Well, the irst approach was to check each number, one by 
one. If this is a list of 100 numbers, it takes up to 100 guesses. 
If it’s a list of 4 billion numbers, it takes up to 4 billion guesses. So the 
maximum number of guesses is the same as the size of the list. his is 
called linear time.
Binary search is diferent. If the list is 100 items long, it takes at most 
7 guesses. If the list is 4 billion items, it takes at most 32 guesses. 
Powerful, eh? Binary search runs in logarithmic time (or log time, as 
the natives call it). 

---

## Big O notation

- Big O notation is special notation that tells you how fast an algorithm is.
 Big O notation tells you how fast an algorithm is. For example, suppose 
you have a list of size n. Simple search needs to check each element, so 
it will take n operations. he run time in Big O notation is O(n). Where 
are the seconds? here are none—Big O doesn’t tell you the speed in 
seconds. Big O notation lets you compare the number of operations. It 
tells you how fast the algorithm grows. his tells you the number of operations an algorithm will make. It’s 
called Big O notation because you put a “big O” in front of the number 
of operations (it sounds like a joke, but it’s true!).

---

## Some common Big O run times

- Here are ive Big O run times that you’ll encounter a lot, sorted from 
fastest to slowest:
• O(log n), also known as log time. Example: Binary search.
• O(n), also known as linear time. Example: Simple search.
• O(n * log n). Example: A fast sorting algorithm, like quicksort  
(coming up in chapter 4).
• O(n2). Example: A slow sorting algorithm, like selection sort  
(coming up in chapter 2).
• O(n!). Example: A really slow algorithm, like the traveling 
salesperson (coming up next!).