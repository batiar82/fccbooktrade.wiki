**Todos los endpoints /api/1.0/**
* GetAllBooks:
GET /books  [{_id,title, author, url, tradeable},{{_id,title, author, url, tradeable}]   (talvez paging como extra)

* RequestTrade:
PATCH /books/bookid  {tradeable: false} 
* AddBook
POST /books {title: "seach title"}

* GetMyBooks
GET /users/userId/books [{_id,title, author, url},{{_id,title, author, url}] 

* accepttrade (capaz hacer un patch??)
POST /users/userId/trade  {_id}

* denytrade (capaz hacer un patch??)
POST /users/userId/denytrade  {_id}

* gettraderequest
GET /users/{userId}/trades [{_id,title, author, url},{{_id,title, author, url}] 

* gettraderequired
GET /users/{userId}/required [{_id,title, author, url},{{_id,title, author, url}] 

* DeleteBook
DELETE /books/bookid

* 
