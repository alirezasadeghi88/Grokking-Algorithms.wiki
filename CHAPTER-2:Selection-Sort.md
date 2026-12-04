# CHAPTER 2:Selection Sort

---

## How memory works

- Your computer looks like a giant set of drawers, and 
each drawer has an address.Each time you want to store an item in memory, you ask the computer 
for some space, and it gives you an address where you can store your 
item. If you want to store multiple items, there are two basic ways to 
do so: arrays and lists.

---

## Arrays and linked lists

 - Sometimes you need to store a list of elements in memory.
If you’re out of space and need to move to a 
new spot in memory every time, adding a new item will be really slow. 
One easy ix is to “hold seats”: even if you have only 3 items in your task 
list, you can ask the computer for 10 slots, just in case. hen you can 
add 10 items to your task list without having to move. his is a good 
workaround, but you should be aware of a couple of downsides:

    • You may not need the extra slots that you asked for, and then that 
    memory will be wasted. You aren’t using it, but no one else can use  
    it either.

    • You may add more than 10 items to your task list and have to  
    move anyway.
    So it’s a good workaround, but it’s not a perfect solution. Linked lists 
    solve this problem of adding items. 

### linked list

- With linked lists, your items can be anywhere in memory.
Each item stores the address of the next item in the list. A bunch of 
random memory addresses are linked together.Adding an item 
to a linked list is easy: you stick it anywhere in memory and store the 
address with the previous item.With linked lists, you never have to move your items
. Suppose you want to read the last 
item in a linked list. You can’t just read it, because you don’t know what 
address it’s at. Instead, you have to go to item #1 to get the address for  
item #2. hen you have to go to item #2 to get the address for item #3. 
And so on, until you get to the last item. Linked lists are great if you’re 
going to read all the items one at a time: you can read one item, follow 
the address to the next item, and so on. But if you’re going to keep 
jumping around, linked lists are terrible.

### Arrays list

- You know the address for every item in your array. Arrays are great if you want to read 
random elements, because you can look up any element in your array 
instantly.

### Terminology

- he elements in an array are numbered. his numbering starts from 0, 
not 1

<img width="138" height="63" alt="image" src="https://github.com/user-attachments/assets/298d3a43-6cb9-45be-beb3-c3771e72f17b" />

And 10 is at position 0. his usually throws new programmers for a 
spin. Starting at 0 makes all kinds of array-based code easier to write,  
so programmers have stuck with it. Almost every programming 
language you use will number array elements starting at 0. You’ll  
soon get used to it.he position of an element is called its index. So instead of saying, “20 is 
at position 1,” the correct terminology is, “20 is at index 1.”

### Inserting into the middle of a list

- Earlier, you were adding things to the end of the list.
Now you want to add them in the order in which they should  
be done.What’s better if you want to insert elements in the middle: arrays or 
lists? With lists, it’s as easy as changing what the previous element 
points to But for arrays, you have to shit all the rest of the elements down.
And if there’s no space, you might have to copy everything to a new 
location! Lists are better if you want to insert elements into the middle. 

### Deletions

- What if you want to delete an element? Again, lists are better, because 
you just need to change what the previous element points to. With 
arrays, everything needs to be moved up when you delete an element.
Unlike insertions, deletions will always work. Insertions can fail 
sometimes when there’s no space let in memory. But you can always 
delete an element.It’s worth mentioning that insertions and deletions are O(1) time only 
if you can instantly access the element to be deleted. It’s a common 
practice to keep track of the irst and last items in a linked list, so it 
would take only O(1) time to delete those.

---

## Selection sort

- Let’s put on our computer science hats and see how long this will take to 
run. Remember that O(n) time means you touch every element in a list 
once.