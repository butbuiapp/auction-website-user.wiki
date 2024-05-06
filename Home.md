Welcome to the auction-website-user wiki!

## Used technologies
* Front-end: React, react-bootstrap, Material UI, HTML, CSS
* Back-end; Spring Boot, Spring Data JPA, Spring Security, Spring Scheduler, MySQL

## Main functions
* User registration (Customer, Seller, Admin).
* User login (authentication and authorization using Spring Security).
* Sellers posts products to bid.
* Customers bid for products. 
* After finishing a bid, refund to customers who did not win the bid (using Spring Scheduler to run a batch or is processed manually by Admin).
