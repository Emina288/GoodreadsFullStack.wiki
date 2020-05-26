# Postgres Database Schema

## _users_ 

| column name  	 | data type  	 |   details 	 |
|---	 |---	 |---	 |
|   id		 |  integer not null 	 |   	not null, primary key |
|   email	 |   string	 |   not null, indexed, unique	 |
|   password_digest	 | string  	 |   not null 	 |
|   	session_token |   string	 |   not null, indexed, unique	 |
|   	username |    string	 |  not null, indexed, unique	 |
|   	created_at |   	 datetime |  	not null |
|   updated_at	 |   	datetime |   	not null |


##  _books_

| column name  	| date type  	| details  	|
|---	|---	|---	|
|  id 	|   integer	| not null, primary key  	|
|   title	|  string 	|   not null, indexed	|
|   isbn	|   integer	|  not null, indexed, unique 	|
|   author	|   string	|   not null, indexed	|

## _bookshelves_

|   column name	|   date type 	|   details	|
|---	|---	|---	|
|     title		|   string	|   	not null, indexed, unique	|
| author_id| integer  	| not null, foreign key    |


## _books_in_bookshelves_ 

|   column name	|   date type 	|   details	|
|---	|---	|---	|
|   id	|   integer	|   	not null, primary key|
| book_id| integer  	| not null, foreign key  |
|   bookshelf_id	|   integer	| 	not null, foreign key|

## _comments_

|   column name	|   date type 	|   details	|
|---	|---	|---	|
|   	book_id| integer  	|   not null, foreign key 	|
|   	author_id|   integer	|   not null, foreign key 	|
|   body	|   string	|   not null	|

## _likes_

|   column name	|   date type 	|   details	|
|---	|---	|---	|
|   	book_id| integer  	|   not null, foreign key 	|
|   	author_id|   integer	|   not null, foreign key 	|







