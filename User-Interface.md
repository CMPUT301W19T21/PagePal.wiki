# User Interface Diagrams
## Main Flow
Basic Actions:
![BasicActions](https://i.imgur.com/OU5cjik.png)
[full size image](https://camo.githubusercontent.com/1e1e1a5cdfa28a31995cd447f4d6511cfda97454/68747470733a2f2f692e696d6775722e636f6d2f4f5535636a696b2e706e67)

Borrower Actions Only:
![BorrowerActions](https://i.imgur.com/sT4VToh.png)
Owner Actions Only:
![OwnerActions](https://i.imgur.com/yR8OhNk.png)

## Storyboard
Storyboard: ![Storyboard](https://raw.githubusercontent.com/CMPUT301W19T21/PagePal/master/doc/Storyboard.png)

Flow:
1. Login page. This is the first page the user sees when they open the app
2. New account page. This is what the user sees when they haven’t used the app before and need to make a new account
3. Main page. This is what the user sees after they login to the app or, in this case, create a new account. 
4. The user has clicked the menu button and is presented with various actions they can perform
5. The user clicked the “Add A Book” button, and is presented with text fields to enter the book information
6. The user has added the book and now shows up on their “All my Books” page as available, with all the relevant information, as well as a delete and edit button. 
7. A borrower has requested the book, so the status now shows “Requested”
8. The owner has clicked on the book and is shown the details of the request, including the book info and the user who requested it. They are shown the option to accept or decline
9. The owner is prompted to select a drop-off location
10. The status of the book is updated to “Accepted”
11. The owner is shown information about the request, and is given the option to initiate the request
12. The owner is prompted to scan the book to give it to the borrower
13. The owner now sees their book with the status “Borrowed. 
14. The owner was also shown a notification that their book was requested
15. The borrower is done with the book and wants to return the book
16. The owner is shown the location that the borrower wants to return the book, and is prompted with a button to initiate the return process
17. The owner is then prompted with the option to scan the barcode to complete the return
18. The status of the book is updated to say “Available” again since the book has been returned
