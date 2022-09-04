# Welcome to the book-review-listing wiki!

## EndPoints on Client

* ### Search good reads api for a list of books 

`http://localhost:8080/showBooks?search={keyword}`

![search](https://github.com/ROHITHKUMARN/book-review-listing/blob/master/images/search.png)

### Search good reads api for a list of books sorted by Author

`http://localhost:8080/showBooks?search={keyword}&sortByAuthor={true/false}`

![searchByAuthor](https://github.com/ROHITHKUMARN/book-review-listing/blob/master/images/searchByAuthor.png)

### Search good reads api for a list of books sorted by Title

`http://localhost:8080/showBooks?search={keyword}&sortByTitle={true/false}`
![searchByTitle](https://github.com/ROHITHKUMARN/book-review-listing/blob/master/images/searchByTitle.png)

### Search good reads api for a paginated list of books

`http://localhost:8080/showBooks?search={keyword}&page={int}&size={int}`

![searchPage](https://github.com/ROHITHKUMARN/book-review-listing/blob/master/images/searchByPage.png)

### Search good reads api for a paginated list of books sorted by Author
`http://localhost:8080/showBooks?search={keyword}&sortByAuthor={true/false}&page={int}&size={int}`
![searchByAuthorAndPage](https://github.com/ROHITHKUMARN/book-review-listing/blob/master/images/searchByAuthorAndPage.png)

### Search good reads api for a paginated list of books sorted by Title
`http://localhost:8080/showBooks?search={keyword}&sortByTitle={true/false}&page={int}&size={int}`
![searchByTitleAndPage](https://github.com/ROHITHKUMARN/book-review-listing/blob/master/images/searchByTitleAndPage.png)

### Error page when failed to fetch results
![errorPage](https://github.com/ROHITHKUMARN/book-review-listing/blob/master/images/error.png)


## Rest Calls on the Server side:

* `http://localhost:8081/api/books?search={keyword}`
* `http://localhost:8081/api/books?search={keyword}&sortByAuthor={true/false}`
* `http://localhost:8081/api/books?search={keyword}&sortByTitle={true/false}`
* `http://localhost:8081/api/books?search={keyword}&page={int}&size={int}`
* `http://localhost:8081/api/books?search={keyword}&sortByAuthor={true/false}&page={int}&size={int}`
* `http://localhost:8081/api/books?search={keyword}&sortByTitle={true/false}&page={int}&size={int}`
