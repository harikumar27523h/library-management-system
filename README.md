# library-management-system

Thsi is a library managment API Backend for the managment  of user and the books

# Routes and the Endpoints 

## /users
GET: Get all the list of users in the system
POST: Craete/Register a new user

## /user/{id}
GET:GET a user by their ID
PUT:Upadting a user by their ID
DELETE:Delating a user by their ID (Check if the is user still has an issued book)&&{is there any fie/penalty to be collected}
## /user/subscription-details{id}
GET :GET a user subcription details by ther ID
>> Date of subscriptiom
>>Vaild till?
>>Fine if any?
## /books
GET:get all the books in the system 
POST:Add a new book to the system
## /books{id}
GET: Get a book by its ID
PUT: Update a book by its ID
DELETE:Delete a book by its ID
## /books/issued
GET:Get all the issued books
## /books/issued/withFine
GET: get all issued books with their fine amount 
## Subscription Types
 >>Basic(3 months)
 >>Standard(6 month)
 >> premium(12 months)


 >> If a user missed the renewal date,then user should be collecte with $100
 >>If a user misses his subscription, then user us expexted to pay $100
 >>If a user misses both renewal& subscription, then the collected amount should be &200
 # Commands:
 npm init 
 npm i express
 npm i nodemon --save-dev

 npm run dev
 to restore node module and package-lock.json --> npm i/npm install