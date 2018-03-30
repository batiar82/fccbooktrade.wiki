Welcome to the fccbooktrade wiki!

Casos de uso / endpoints de api:

* **GetAllBooks:** Trae todos los libros de todos los usuarios, por lo tanto hay repetidos, ordenados por primero agregado.. y 
 para los que no solicitaron trade, muestro el icono para solicitarlo
* **Requesttrade** de un book pasando el id del book (ver quien lo tiene, etc).
* **GetMyBooks**: trae mis libros
* **AddBook**: permite buscar el libro (server side) y agregarlo a mi lista, puede tirar error si no lo encuentra (cuando lo busque fijarme si no lo tengo ya, aunque en el de demo trae repetidos.
* getMyTradeRequest: Traigo los libros que pedi para cambiar. 
* deleterequestedbook: cancelo el pedido del libro.
* getTradeRequestForme: Trailo los libros que me pidieron
* **Deleterequestedforme**: declino el cambio que me hicieron.
* **accept requestedforme**: acepto el cambio que me hicieron (lo agrego a mis libros y se lo saco al ro)
* **deletebook**: borro un libro que tengo(sacarlo de los request de la gente si es necesario)

***

Config
* updatelocation: permite actualizar city y state
* changepassword: permite actualizar la clave


***


* sign up: name, email, password
* login: email y password.
logout:
