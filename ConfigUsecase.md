NB! Pagenumbers are for 11 SP15 "Configuring_Solutions_Student_Manual.pdf"


**Task A**  
Parts: (Demo database)    
1. Search for all parts that start with "a" (p. 42)  
2. Search for all parts that start with "a" OR "b" (p. 42)  
3. Search for all parts that are NOT a "Component" (p. 46)  
4. Save your search (p. 48)  

If there are no parts in the database - use ItemType to run the searches:

ItemTypes: (Empty installation)      
1. Search for all ItemTypes that start with "a" (name) (p. 42)  
2. Search for all ItemTypes that start with "a" OR "b" (p. 42)  
3. How many ItemTypes do NOT start with "cmf_" (p. 46)  
4. Create a search and save it (p. 48)  


**Task B**
1. We need a template for storing "TestResult" (p. 66 + 79-82)  
1. The datamodel must include the following:
    * Description (p. 95 + p. 102) 
    * Temperature (p. 95 + p. 102)  
    * Unit - Ensure the user can only pick "C", "K" or "F". (p. 96)
    * A Reference to a Part (only one part) (p. 97 + p. 102)
    * Add a Sequence where the first number is: "TR-0001"  
    * Make that Sequence the keyed name of the ItemType
1. Create a simple form to view the data (p. 105-117)
1. We must be able to add references to a number of documents (p. 187-202, 194)
1. We must be able to add any number of comments (not related to documents) (p. 198)
    * For each comment, show who made the comment and when (p. 93)
1. We must allow everyone to see the data but only 
   allow "Engineering" to add new items. If Engineering does not exist - how would you solve that problem? (p.77 + 80, p. 149-183)

1. Create a user, add him to Engineering. Can you login as the user and make a new item? (p. 154)
Log back in as admin / or give your user access
1. Create xProperties and xClasses as specified in the image below. And associate it with your TestResult ItemType and add it to the form. 
1. Create lifecycle map Draft->Active->Closed  (p. 239)
1. Associate the lifecycle with the TestResult itemtype and move an item along the lifecycle

![xClass and xProperties](http://internal.minerva-it.com/MinervaWiki/images/xclassprops.png)

**Task C**  
1. Make sure members of Engineering can add classification to Test Results and update the values, without being "Classification Administrator".
1. Create a "Reverse relationship lookup" on the Document ItemType that shows what Parts include this Document.
   1. Create a null-relationship on the Document ItemType
   1. Open the RelationshipType and goto the "Relationship View" (Relationship tab)
   1. Set identity: World
   1. Set Start Page: ../Solutions/PLM/scripts/ReverseItemsGrid.html
   1. Set Parameter: 'ITName='+itemTypeName+'&itemID='+itemID+'&reverseITName=Part&reverseRelationshipName=Part Document'
1. Package the solution and Export the package. 
1. Install another version of Innovator - or install a 2nd database on the current site. Remember to add that database to `InnovatorServerConfig.xml`   
1. Import the package to the other version / new database.  
1. Test the solution 


**Development task:**
1. Write an AML query. Given a Specific ECO - find the Identity of the Assignment in the active Workflow step
   * Hint! Start with the relationship "Workflow" - the ECO is the "source_id" (GUID) and the Workflow Process is the related_id.    
1. Create an action on "ECO" that displays the keyed name of the above mentioned Identity
1. Add a Filter on the Search Dialog for the Part item, that limits the search to only Parts that are in state "Released".
   * Hint. Open the Item property and add an OnSearchDialog event that points to a JavaScript method with the appropriate filter.  
1. On TestResult - change the Keyed name to the sequence (From B.2.) followed by the keyed name of the part wrapped in ( ) - for example **"TR-0001 (MP0101)"**
   * There is a ServerEvent called `GetKeyedName` that is fired every time the Keyed Name needs to be re-calculated. 
   * The keyed name of an Item property is always returned as an attribute on that property: `this.getPropertyAttribute("_mypartitem","keyed_name","");`  
   * Remember to set the keyed_name property of the context item before returning. 
1. In the main search grid order by "modified_on" (date) showing the most recently modified at the top. But NOT when another sort order is selected.
   * What server event should we use to change the request?
   * "OrderBy" is an attribute (sometimes referred to as "order_by") - remember to first read the content and return the request unchanged if it already contains something
   * Set the OrderBy attribute and return the modified request.   
