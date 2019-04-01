## Books
[01.01.01](https://github.com/CMPUT301W19T21/PagePal/wiki/addBook):  
- As an owner, I want to add a book in my books, each denoted with a clear, suitable description (at least title, author, and ISBN)
- So that people can easily find the books that I want to offer when they search for them.
- value: 1

[01.02.01](https://github.com/CMPUT301W19T21/PagePal/wiki/book_scan):  
- As an owner, I want the book description by scanning it off the book (at least the ISBN)
- So that I can quickly view the details and status of the book in the app.
- value: 4

[01.03.01](https://github.com/CMPUT301W19T21/PagePal/wiki/check_status):  
- As an owner or borrower, I want a book to have a status of one of: available, requested, accepted, or borrowed
- So that I can see the availability of any books I own or am interested in.
- value: 1

01.04.01:  
- As an owner, I want to view a list of all my books, and their descriptions, statuses, and current borrowers
- So that I know the status of all the books I own.
- value: 1

01.05.01:  
- As an owner, I want to view a list of all my books, filtered by status
- So that I can quickly see which books are borrowed, etc.
- value: 1

01.06.01:  
- As an owner, I want to view and edit a book description in my books
- So that I can change how a book is described.
- value: 2

01.07.01:  
- As an owner, I want to delete a book in my books
- So I can stop them from being borrowed or get rid of them.
- value: 2

## User Profile
02.01.01:  
- As an owner or borrower, I want a profile with a unique username and my contact information 
- So that people can contact me about books I own or have borrowed.
- value: 1

02.02.01:  
- As an owner or borrower, I want to edit the contact information in my profile
- So that people can see my current info.
- value: 1

02.03.01:  
- As an owner or borrower, I want to retrieve and show the profile of a presented username
- So that I can quickly find contact information for any user.
- value: 1

## Searching
03.01.01:  
- As a borrower, I want to specify a set of keywords, and search for all books that are not currently accepted or borrowed whose description contains all the keywords
- So I can find books I want to read.
- value: 2

03.02.01:  
- As a borrower, I want search results to show each book not currently accepted or borrowed with its description, owner username, and status
- So that searches provide meaningful information and that I am only viewing books that are available.
- value: 2

## Requesting
04.01.01:  
- As a borrower, I want to request a book that is not currently accepted or borrowed
- So that the owner knows I want to borrow a book, and so that I am not requesting books that are not available.
- value: 2

04.02.01:  
- As a borrower, I want to view a list of books I have requested, each book with its description, and owner username
- So I can see which books I have already asked for.
- value: 2

04.03.01:  
- As an owner, I want to be notified of a request
- So that I can quickly respond to any requests on my books
- value: 2

04.04.01:  
- As an owner, I want to view all the requests on one of my books
- So that I can respond to any open request.
- value: 2

## Accepting
05.01.01:  
- As an owner, I want to accept a request on one of my books. (Any other requests are declined.)
- So that I can begin lending the book to the requester, and the status of the book is updated so that other requesters know the book has been lent out.
- value: 2

05.02.01:  
- As an owner, I want to decline a request on one of my books
- So that the requester knows they may not borrow the book.
- value: 2

05.03.01:  
- As a borrower, I want to be notified of an accepted request
- So that I know I may borrow a book.
- value: 2

05.04.01:  
- As a borrower, I want to view a list of books I have requested that are accepted, each book with its description, and owner username
- So that I know how to get in touch with the owner to pick them up.
- value: 2

## Borrowing
 06.01.01:  
- As an owner, I want to hand over a book by scanning the book ISBN code and denoting the book as borrowed
- So that my books are automatically tracked.
- value: 4

06.02.01:  
- As a borrower, I want to receive an accepted book by scanning the book ISBN code to confirm I have borrowed it
- So that the books I borrow are automatically tracked.
- value: 4

06.03.01:  
- As a borrower, I want to view a list of books I am borrowing, each book with its description and owner username
- So can keep track of the books I have borrowed.
- value: 1

## Returning
07.01.01:  
- As a borrower, I want to hand over a book I borrowed by scanning the book ISBN code to denote the book as available
- So that books I return are automatically returned.
- value: 4

07.02.01:  
- As an owner, I want to receive a returned book by scanning the book ISBN code to confirm I have it available.
- So that I can easily accept books books being returned and returned books show up as available again.
- value: 4

## Photographs
08.01.01:  
- As an owner, I want to optionally attach a photograph to a book of mine
- So that people can see the cover, version, and condition of the book
- value: 3

 08.02.01:  
- As an owner, I want to delete any attached photograph for a book of mine
- So that I can keep the photos up to date.
- value: 3

08.03.01:  
- As an owner or borrower, I want to view any attached photograph for a book
- So that I can see the cover, version, and condition of the book.
- value: 3

## Location
09.01.01:  
- As an owner, I want to specify a geo-location on a map of where to receive a book when I accept a request on the book.
- So that I can choose the location of the drop-off. 
- value: 3

 09.02.01:  
- As a borrower, I want to view the geo location of where to receive a book I will be borrowing
- So that I know where to pick up the book from the owner.
- value: 3

## Wow!
[10.01.01:](https://github.com/CMPUT301W19T21/PagePal/wiki/recommendations)
- As a borrower, I want to see recommended books based on my reading history including genre and I want to see my book history in case I want to delete a previous book
- So that I can find books similar to those I've read available around me.
- value: 4