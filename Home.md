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

This code now works in Leetcode. 
   
The changes I had to make are as follows:  
*    I had to create a function to build linked list from a list 
*    I had to create a function to print out the values from the result linked list
*    I had to make sure that the I was passing a ListNode object to the Solution Class.  
I could assure this by checking the type of the argument I was passing in to deleteDuplicates method.  
I got rid of SLinkedList Class 

*    I now get rid of the forward duplicate instead of the trailing duplicate. 

*    When checking for duplicates, instead of using an if statement to check one node against the node next to it, 
I use a while statement, so if there is a long string of duplicates I can get rid of all of them. 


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





