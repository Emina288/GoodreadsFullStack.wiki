# Postgres Database Schema

## _users_ 

| column name  	 | data type  	 |   details 	 |
|---	 |---	 |---	 |
|   id		 |  integer not null 	 |   	not null, primary key |
|   email	 |   string	 |   not null, indexed, unique	 |
|   password_digest	 | string  	 |   not null 	 |
|   	session_token |   string	 |   not null, indexed, unique	 |
|   	name |    string	 |  not null, indexed, unique	 |
|   	created_at |   	 datetime |  	not null |
|   updated_at	 |   	datetime |   	not null |


##  _books_

| column name  	| date type  	| details  	|
|---	|---	|---	|
|  id 	|   integer	| not null, primary key  	|
|   title	|  string 	|   not null, indexed	|
|   isbn	|   integer	|  not null, indexed, unique 	|
|   author_id	|   integer	|   not null, indexed	|
|   description	|   string	|   not null	|
|   book_url	|   string	|  null allowed|
|   description 	|   string	| 	null allow|

## _bookshelves_

|   column name	|   date type 	|   details	|
|---	|---	|---	|
|  id 	|   integer	| not null, primary key  	|
|     title		|   string	|   	not null, indexed, unique	|
| user_id| integer  	| not null, foreign key    |


## _books_in_bookshelves_ 

|   column name	|   date type 	|   details	|
|---	|---	|---	|
|   id	|   integer	|   	not null, primary key|
| book_id| integer  	| not null, foreign key  |
|   bookshelf_id	|   integer	| 	not null, foreign key|


## _reviews_

|   column name	|   date type 	|   details	|
|---	|---	|---	|
|  id 	|   integer	| not null, primary key  	|
|   	book_id| integer  	|   not null, foreign key 	|
|   	user_id|   integer	|   not null, foreign key 	|
|   body	|   string	|   not null	|
|   rating	|   integer	|  not null	|



## _authors_

|   column name	|   date type 	|   details	|
|---	|---	|---	|
|   	id| integer  	|   not null, primary key 	|
|   	name|   string	|   not null, indexed	|
|   	bio|   text 	|   not null	|

## _books_and_users_

|   column name	|   date type 	|   details	|
|---	|---	|---	|
|   id	|   integer	|   	not null, primary key|
| book_id| integer  	| not null, foreign key  |
|   user_id	|   integer	| 	not null, foreign key|
|   status	|  string	| 	not null |










