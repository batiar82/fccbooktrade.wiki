user:{ id: number,
 name: String,
 email: String,
 password: String,
city: String,
state: String,
books: Book[],
books_requested: Book[],
books_required: Book[] }

book: {id number,
title: String,
author: String,
owner: User,
tradeable: boolean,
cover_url: String}

