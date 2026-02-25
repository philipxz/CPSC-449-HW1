Books REST API

## Project Description
This project extends a Books REST API built using Spring Boot.  
It includes CRUD operations along with advanced filtering, sorting, and pagination features.
---

## How to Run the Application

1. Clone the repository:
```
   git clone https://github.com/philipxz/CPSC-449-HW1.git
```
2. Open the project in IntelliJ as a **Maven Project**

3. Run: WebbackendApplication.java

4. The application will start on:
   http://localhost:8082

---

# API Endpoints

Base URL:

http://localhost:8082/api

---

## 1. GET All Books

**Endpoint**
GET /api/books

**Description**  
Returns all books in the system.

**Screenshot**

![GET All Books](screenshots/get-all-books.png)

---

## 2. GET Book By ID

**Endpoint**
GET /api/books/{id}

**Example**
GET /api/books/1

**Screenshot**

![GET Book By ID](screenshots/get-by-id.png)

---

## 3. POST Create Book

**Endpoint**
POST /api/books

**Body (JSON)**

{
"title": "New Book",
"author": "Author Name",
"price": 29.99
}

**Screenshot**

![POST Create Book](screenshots/post-create-book.png)

---

## 4. PUT Update Book (Full Update)

**Endpoint**
PUT /api/books/{id}

**Example**
PUT /api/books/1

**Body**

{
"title": "Updated Title",
"author": "Updated Author",
"price": 39.99
}

**Screenshot**

![PUT Update Book](screenshots/put-update-book.png)

---

## 5. PATCH Partial Update

**Endpoint**
PATCH /api/books/{id}

**Body Example**

{
"price": 19.99
}

**Screenshot**

![PATCH Book](screenshots/patch-book.png)

---

## 6. DELETE Book

**Endpoint**
DELETE /api/books/{id}

**Example**
DELETE /api/books/3

**Screenshot**

![DELETE Book](screenshots/delete-book.png)

---

## 7. Pagination

**Endpoint**
GET /api/books/paginated?page=1&size=5

**Screenshot**

![Pagination](screenshots/pagination.png)

---

## 8. Advanced Query (Filter + Sort + Pagination)

**Endpoint**
GET /api/books/advanced?author=Martin&sortBy=price&order=asc&page=0&size=5

**Order of Operations**
1. Filter
2. Sort
3. Paginate

**Screenshot**

![Advanced Query](screenshots/advanced-query.png)


**Endpoint**
GET /api/books/advanced?author=Craig&minPrice=30&maxPrice=50&sortBy=price&order=desc&page=0&size=5

**Screenshot**
![Advanced Query2](screenshots/advanced-query2.png)
