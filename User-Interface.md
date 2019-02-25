# User Interface Diagrams
## Mock Ups
![Login](https://i.imgur.com/vMellN1.png)

------

![Signup](https://i.imgur.com/abzuFUq.png)

------

![HomePage](https://i.imgur.com/Jpe7IB0.png)

------

![Search](https://i.imgur.com/93JHcHa.png)

------

![Profile](https://i.imgur.com/PImguBU.png)

------

![EditProfile](https://i.imgur.com/vpQPwRa.png)

------

![Notifications](https://i.imgur.com/fWCA16t.png)

------

![AllMyBooks](https://i.imgur.com/E6E4enY.png)

------

![AddBook](https://i.imgur.com/ZX3ddCt.png)

------

![Edit Book](https://i.imgur.com/apfinQ4.png)

------

![BorrowedRequested](https://i.imgur.com/VRpaGJ1.png)

------

![BookProfile](https://i.imgur.com/y9KOV7f.png)

------

![Map](https://i.imgur.com/Q415BBO.png)

------

![ISBN](https://i.imgur.com/KS4fOad.png)

------

![Recommendations](https://i.imgur.com/bRmV1jk.png)

------

## Main Flow
Basic Actions:
![BasicActions](https://i.imgur.com/OU5cjik.png)
[full size image](https://camo.githubusercontent.com/1e1e1a5cdfa28a31995cd447f4d6511cfda97454/68747470733a2f2f692e696d6775722e636f6d2f4f5535636a696b2e706e67)

Borrower Actions Only:
![BorrowerActions](https://i.imgur.com/sT4VToh.png)
[full size image](https://camo.githubusercontent.com/f55412beaf279dbac35b10534f776b03e69c29e4/68747470733a2f2f692e696d6775722e636f6d2f73543456546f682e706e67)

Owner Actions Only:
![OwnerActions](https://i.imgur.com/yR8OhNk.png)
[full size image](https://camo.githubusercontent.com/f55412beaf279dbac35b10534f776b03e69c29e4/68747470733a2f2f692e696d6775722e636f6d2f73543456546f682e706e67)

## Storyboard
Storyboard: ![Storyboard](https://i.imgur.com/dAcfO7b.png)
[full size image](https://camo.githubusercontent.com/f55412beaf279dbac35b10534f776b03e69c29e4/68747470733a2f2f692e696d6775722e636f6d2f73543456546f682e706e67)
Flow:
1. Login page. This is the first page the user sees when they open the app 
2. New account page. This is what the user sees when they haven’t used the app before and need to make a new account (US 02.01.01)
3. Main page. This is what the user sees after they login to the app or, in this case, create a new account. At the bottom is a menu with a bunch of actions that they can perform.  
4. The user has clicked the "My Books" icon and will now see all of the books they currently own (1.04.01).
5. The user clicked the plus button to "Add a Book", and is presented with text fields to enter the book information (US 01.01.01)
6. The user has added the book and now shows up on their “All My Books” page as AVAILABLE, with all the relevant information, as well as a delete and edit button. (US 01.04.01, US 01.07.01)
7. The user can go to their messages from an icon on the bottom menu. They will recieve a message when a borrower requests the book. (US 04.03.01) 
8. A borrower has requested the book, so the status now shows REQUESTED (US 01.03.01)
9. The owner has clicked on the book and is shown the details of the request, including the book info and the user who requested it. They are given the option to accept or decline (US 04.04.01, US 05.01.01, US 05.02.01)
10. The owner is prompted to select a drop-off location (US 09.01.01)
11. The status of the book is updated to ACCEPTED (US 01.03.01)
12. The book profile is now updated to display information about the transaction in progress. 
13. The owner is prompted to scan the book to give it to the borrower (US 06.01.01)
14. The owner now sees their book with the status BORROWED. (US 01.03.01, US 01.04.01)
15. When the borrower is done with the book, the owner can go to Book Profile to start the transaction
16. The owner is then prompted with the option to scan the barcode to complete the return (US 07.02.01)
17. The status of the book is updated to say AVAILABLE again since the book has been returned (US 01.03.01, US 01.04.01)