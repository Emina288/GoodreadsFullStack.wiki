# Backend Routes

## HTML

* `GET /` ` StaticPagesController#root`

## API Endpoints

### **`users`** 

*     GET /api/users/:id - to find a single user
*     POST /api/users  - to sign up

### **`session`**

*     POST /api/session - to log in
*     DELETE /api/session - to sign out

### **`books`**

*     GET /api/books/:id - to return a single book
*     GET /api/books - to return all books

### **`bookshelves `** 

*     GET /api/bookshelves/:id - returns a single bookshelf 
*     GET /api/bookshelves - returns all bookshelves of a current user
*     DELETE /api/bookshelves - to delete a bookshelf
*     POST /api/bookshelves - to create a bookshelf 

### **`reviews_and_ratings`** 

*     GET /api/books/:id/reviews_and_ratings - to get all the reviews and ratings for a specific book
*     POST /api/books/:id/reviews_and_ratings - to create a review for a specified book
*     DELETE /api/books/:id/reviews_and_ratings - to delete a review of a current user on a specific book

### **`authors`**

*     GET /api/authors/:id - to get an author 

### **`books_in_bookshelves`** 

*     POST /api/books_in_bookshelves - to add a book in a bookshelf 
*     DELETE /api/books_in_bookshelves - to delete a book from a bookshelf

 



