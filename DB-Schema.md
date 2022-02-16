
![Remember the Milk Clone](https://user-images.githubusercontent.com/6503151/154175480-3aba6efb-2ba5-4424-8169-6b220fcf4a79.png)

### Users
A user represents someone signed up for the site who can make tasks and lists.

|                | type      | constraints |
|----------------|-----------|-------------|
| id             | integer   | Primary key |
| username       | string    | Not null    |
| hashedPassword | string    | Not null    |
| inboxId        | integer   | Not null    |
| createdAt      | timestamp |             |
| updatedAt      | timestamp |             |

### Tasks
A task is something a user wants to remember to do (like get milk).
|                    | type      | constraints                                |
|--------------------|-----------|--------------------------------------------|
| id                 | integer   | Primary key                                |
| ownerId            | integer   | Not null, foreign key to Users (many side) |
| listId             | integer   | Soft link to Lists (many side)             |
| title              | integer   | Not null                                   |
| done               | boolean   | Not null                                   |
| dueDate            | timestamp |                                            |
| notes              | integer   |                                            |
| createdAt          | timestamp |                                            |
| updatedAt          | timestamp |                                            |

### Lists
A list is a user created grouping of tasks.
|                 | type      | constraints                                |
|-----------------|-----------|--------------------------------------------|
| id              | integer   | Primary key                                |
| ownerId         | integer   | Not null, foreign key to Users (many side) |
| title           | integer   | Not null                                   |
| createdAt       | timestamp |                                            |
| updatedAt       | timestamp |                                            |
