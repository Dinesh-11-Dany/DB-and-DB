# DB-and-DB
MongoDB is a popular NoSQL database that differs from traditional systems (like MySQL or PostgreSQL) by storing data in flexible, JSON-like documents rather than fixed tables and rows.   It’s a top choice for developers who need to move fast or handle unpredictable data, as you don't have to define a strict schema before you start saving info
# MongoDB Basics

## Description

This repository contains basic MongoDB commands to understand how databases and collections work. It covers simple CRUD operations using the MongoDB shell.

##  Tools Used

* MongoDB
* MongoDB Shell (mongosh)

##  Topics Covered

* Creating a database:<img width="1899" height="1002" alt="Screenshot 2026-03-26 101859" src="https://github.com/user-attachments/assets/bb1bcd8a-6b57-4435-8e1d-b237fbedc30a" />

* Creating collections:<img width="1899" height="1002" alt="Screenshot 2026-03-26 101859" src="https://github.com/user-attachments/assets/3b8c2b30-f6e5-4a8a-971d-a3148a5a389a" />

* Inserting documents:<img width="1899" height="1002" alt="Screenshot 2026-03-26 101859" src="https://github.com/user-attachments/assets/3bad048b-4e58-4008-a04e-ae566222d12d" />

* Reading documents:<img width="1902" height="1003" alt="Screenshot 2026-03-26 102128" src="https://github.com/user-attachments/assets/f2d5cf29-a57e-4c76-8b8f-d395a02f83b5" />

* Updating documents:<img width="1900" height="999" alt="Screenshot 2026-03-26 102544" src="https://github.com/user-attachments/assets/d4b88d8c-91d4-48f4-9d8f-bc8bcd7c94ea" />

* Deleting documents:<img width="1900" height="999" alt="Screenshot 2026-03-26 102544" src="https://github.com/user-attachments/assets/4d92ea8f-ae65-4253-9cbf-b99ce5edcd7c" />


##  How to Use

1. Install MongoDB

2. Open MongoDB shell using:
   mongosh

3. Run the commands from the file:
   mongo_commands.js (or queries.txt)

##  Example Commands

use myDatabase

db.users.insertOne({ name: "John", age: 25 })

db.users.find()

db.users.updateOne(
{ name: "John" },
{ $set: { age: 26 } }
)

db.users.deleteOne({ name: "John" })

## Files

* mongo_commands.js

##  Author

Your Name: Dinesh K M
