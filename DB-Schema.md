
![Remember the Milk Clone](https://user-images.githubusercontent.com/6503151/155575529-b605ab08-0ed8-49d4-acc3-e34cf07b0d67.png)

### Users
A user represents someone signed up for the site who can make tasks and lists.

|                | type      | constraints |
|----------------|-----------|-------------|
| id             | integer   | Primary key |
| username       | string    | Not null    |
| avatarURL      | string    |             |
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
