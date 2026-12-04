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

### Arrays 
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