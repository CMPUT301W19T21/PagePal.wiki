|Use Case Name|book_Scan|
|-|-|
|Participating Actors|System Books|
|Goal|Load description based on ISBN|
|Trigger|User scans a ISBN|
|Precondition|The camera is active, the user has the book|
|Postcondition|On success the book description will be presented|
## Basic Flow
1. System opens the camera
2. The user scans the ISBN
3. The system matches the ISBN to the description.
4. System presents the description.

## Exceptions
3.0 The ISBN is not related to a book in the catalogue  
3.1 System presents an error  
3.2 System returns to step 1  


Qualities


Constraints


Includes


Extends


Related Artifacts


Notes


Open Issues


