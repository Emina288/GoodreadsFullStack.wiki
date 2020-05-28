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
* /bookshelves/new 
    * BookshelfForm 
* /books/:bookId/reviewsAndRatings
    * ReviewsAndRatingsIndex
* /reviewsAndRatings/new
    * ReviewsAndRatingsForm
* /books/:id/authorId 
    * AuthorShow 
* /books/:bookId 
    * BookShow
* /reviewsAndRatings/delete
    * ReviewsAndRatingsForm
 
 
  





   


