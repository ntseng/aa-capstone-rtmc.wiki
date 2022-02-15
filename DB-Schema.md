
![Remember the Milk Clone](https://user-images.githubusercontent.com/6503151/154153937-087253aa-8473-4b32-91fc-2d155a287a55.png)

### Users
A user represents someone signed up for the site who can make tasks and lists.

|                | type      | constraints |
|----------------|-----------|-------------|
| id             | integer   | PRIMARY KEY |
| username       | string    | NOT NULL    |
| hashedPassword | string    | NOT NULL    |
| createdAt      | timestamp |             |
| updatedAt      | timestamp |             |

### Tasks
A task is something a user wants to remember to do (like get milk).
|                    | type      | constraints                                |
|--------------------|-----------|--------------------------------------------|
| id                 | integer   | Primary key                                |
| ownerId            | integer   | Not null, Foreign key to Users (many side) |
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
| ownerId         | integer   | Not null, Foreign key to Users (many side) |
| title           | integer   | Not null                                   |
| createdAt       | timestamp |                                            |
| updatedAt       | timestamp |                                            |
