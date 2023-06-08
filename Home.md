# Linked List 
## Introduction
   
  This is an area where you can get your linked list code ready to submit to leetcode.    
 
---
# linkedl.py
Contains core classes and method that can be useful in solving leetcode linked list problems.
##     There are two classes 
* ##     ListNode - The structure for the linked list node.
* ##     SLinkedList - this is the class for the list of nodes. It includes these methods. 
  * ##           addToBeginning
  * ##           addToEnd 
  * ##           addInBetween
  * ##           removeNode
  * ##           findNode
  * ##           listPrint
##     Solution Class 
Contains test cases that test methods in the SLinkedList class.  
These test cases serve as examples that show you how to call methods in SlinkedList.  
The listPrint method is very valuable when troubleshooting.  

##     Main method 
This is the main driver file.  
It calls the method in the Solution Class and passes in the input.   

You can add additional calls to Solution Class in order to 
test different inputs. 

--- 
# RemoveDuplicatesfromSortedList.py
Leetcode problem #83 Remove Duplicates from Sorted List

This code now works in Leetcode. 
   
The changes I had to make are as follows:  
*    I had to create a function to build linked list from a list 
*    I had to create a function to print out the values from the result linked list
*    I had to make sure that the I was passing a ListNode object to the Solution Class.  
I could assure this by checking the type of the argument I was passing in to deleteDuplicates method.  
I got rid of SLinkedList Class 

*    I now delete the forward duplicate instead of the trailing duplicate. 

*    When checking for duplicates, instead of using an if statement to check one node against the node next to it, 
I use a while statement, so if there is a long string of duplicates I can get rid of all of them. 
* I deleted the SLinkedList class

##     Added two methods 
*    buildLinkedList - takes a list as input, builds a linked list, and returns the linked list
*    printList - takes a linked list as input, and prints its values. 
 
##     Solution Class 

Contains the code that removes the duplicates.  

##     Main method 
This is the main driver file.  
It calls the method in the Solution Class and passes in the input.   

##     Test Cases

|  Cases  | Description| Leetcode testcase?|
|---------|------------|---|
|  [ 1, 1, 2 ]|   Test for 2 duplicates at the beginning| yes|
|   [ 1, 1, 2, 3, 3 ] | Test for 2 duplicates at the beginning, and two duplicates at the end| yes|
|    [ 1 ]  |       Test the case for just one item in the list | |
|    [ ]   |       Test for no items in the list | |
|   [ 1, 2, 3, 4 ]  | Test for no duplicates in the list | |
|    [ 1, 1, 2, 2, 2, 2, 3, 4, 5, 5, 6, 6, 7 ] |Test for more than one duplicate in a row (2), test for two duplicates (5) followed by another two duplicates (6) | |

 
---
# MergeTwoSortedList.py

Leetcode problem 21. Merge Two Sorted Lists

This code works in Leetcode. 

## Key Points

* The dummy ListNode object is very useful in helping us deal  
with the beginning of the list
* The while loop takes care of the case when both list have entries.
* If one list is bigger than the other, then, after exhausting the while loop, there  
are two if statements that add the remaining items on the list to the result list.

##     Added two methods 
*    buildLinkedList - takes a list as input, builds a linked list, and returns the linked list
*    printList - takes a linked list as input, and prints its values. 
 
##     Solution Class 

Contains the code that removes the duplicates.  

##     Main method 
This is the main driver file.  
It calls the method in the Solution Class and passes in the input.   

##     Test Cases

|  Cases  | Description| Leetcode testcase?|
|---------|------------|---|
|  [ 1, 2, 4 ] [1,3,4] |   Test for 2 list of the same size| yes|
|   [] []  | Test for 2 empty list | yes|
|   [] [ 1 ]  |       Test the case of 1 empty list one not empty  |yes |
|   [ 1, 2, 4 ] [ 1,2,4, 5, 6, 7] | Test for list of different sizes | |

---
# MiddleoftheLinkedList.py

Leetcode problem 876. Middle of the Linked List

This code works in Leetcode. I posted the solution in  
Leetcode, which includes an explanation

## Key Points

* Use two pointers.
* Set both pointers to the beginning of the list. 
* Advance one pointer one node at a time.
* Advance the second pointer two nodes at a time.
* When the second pointer reaches the end of the  
list, the first pointer will be at the middle
of the list. 

##     Added two methods 
*    buildLinkedList - takes a list as input, builds a linked list, and returns the linked list
*    printList - takes a linked list as input, and prints its values. 
 
##     Solution Class 

Contains the code that removes the duplicates.  

##     Main method 
This is the main driver file.  
It calls the method in the Solution Class and passes in the input.   

##     Test Cases

|  Cases  | Description| Leetcode testcase?|
|---------|------------|---|
|  [ 1, 2, 3, 4, 5 ] |   Test with an odd number of nodes| yes|
|   [ 1, 2,3, 4, 5, 6 ] | Test with an even number of nodes | yes|


