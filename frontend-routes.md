# Frontend Routes

The components are organized in the following way: 

* Root 
    * App 
         * NavBar 
         * main component 
         * Footer 

The following routes, defined in App, will render components between NavBar and Footer.
* /
    * if there is a current user we will have Home page(Bookshelves/Signout/Write a review) 
    * if there is no current user we will have Home page(Signin/Signout/Search and browse books)
* /signin 
    *  SessionForm
* /signup
    *  SessionForm
* /search 
    *  BookIndex 
* /books/:bookId/reviews
    * ReviewIndex
* /books/:bookId/reviews/new
    * ReviewForm
* /books/:bookId/reviews/delete
    * ReviewForm
* /books/:bookId 
    * BookShow
* /users/:userId/bookshelves 
    * BookshelfIndex
       * BookIndex
       * BookshelfForm
* /books/:bookId/author 
    * AuthorShow 
 
 
  





   


