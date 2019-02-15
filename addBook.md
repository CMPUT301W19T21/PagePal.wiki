
|Use Case Name|add_Book|
|-|-|
|Participating Actors|Owner, System|
|Goal|Add a book to users catalogue|
|Trigger|User hits add button|
|Precondition|User knows the details of the book to add|
|Postcondition|On success the book is added to the users catalogue|

## Basic Flow
1. User hits the add button
2. User goes to a page with empty fields to enter the information about the book they want to add.
3. User hits the complete button
4. The book is added to the users catalogue
5. The system presents the user with a success message.
## Exceptions
4.0 If the book is already in the catalogue  
4.1 Present an error message.  
4.2 System returns to step 2  
4.b If the fields are not filled out correctly  
4.1b System presents an error message  
4.2b System returns to step 2  

Qualities

Constraints
- ISBN used for book id

Includes


Extends


Related Artifacts


Notes


Open Issues


