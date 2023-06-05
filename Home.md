# Linked List 
## Introduction
   
  This is an area where you can get your linked list code ready to submit to leetcode.    

## File linkedl.py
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

## File RemoveDuplicatesfromSortedList.py
Leetcode problem #83 Remove Duplicates from Sorted List

The code works, but not in Leetcode. This is because I am not properly passing the data back and forth  
from main program to the Solution class. 
   
The way I am currently doing it is as follows:
*    pass in list to Solution, and convert it to a linked list
*    remove the duplicates 
*    convert the resulting linked list to list and pass it back to the main program  

I need to change how I am passing data structures from 
list to linked list.

##     There are two classes 
* ##     ListNode - The structure for the linked list node.
* ##     SLinkedList - this is the class for the list of nodes.
 
##     Solution Class 

Contains the code that removes the duplicates.  

##     Main method 
This is the main driver file.  
It calls the method in the Solution Class and passes in the input.   

You can add additional calls to Solution Class in order to 
test different inputs. 





