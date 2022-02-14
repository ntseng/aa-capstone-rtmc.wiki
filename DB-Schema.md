
![Score Attack Tracker for Pokemon](https://user-images.githubusercontent.com/6503151/153964673-6645dd37-132c-41ba-82b7-23e70b1f0828.png)

The tables include some columns that are stretch goals, noted below under "priority".

### Users
A user represents someone signed up for the site who can post runs or comments.

|                | type      | constraints | priority |
|----------------|-----------|-------------|----------|
| id             | integer   | PRIMARY KEY | MVP      |
| username       | string    | NOT NULL    | MVP      |
| avatarURL      | string    |             | Stretch  |
| hashedPassword | string    | NOT NULL    | MVP      |
| createdAt      | timestamp |             | MVP      |
| updatedAt      | timestamp |             | MVP      |

### Runs
A run is a single playthrough of a game. The database table contains the singleton values for a run as well as being the reference point for Comments and Battles.
|                    | type      | constraints                                | priority |
|--------------------|-----------|--------------------------------------------|----------|
| id                 | integer   | Primary key                                | MVP      |
| playerId           | integer   | Not null, Foreign key to Users (many side) | MVP      |
| game               | string    |                                            | Stretch  |
| endMoney           | integer   | Not null                                   | MVP      |
| dexCountDifference | integer   |                                            | Stretch  |
| levelDifference    | integer   | Not null                                   | MVP      |
| isPublic           | boolean   | Not null, default: false                   | Stretch  |
| recordURL          | string    |                                            | Stretch  |
| createdAt          | timestamp |                                            | MVP      |
| updatedAt          | timestamp |                                            | MVP      |

### Battles
A battle represents an score opportunity for a run and thus holds data on how much score it represents.
|                 | type      | constraints                               | priority |
|-----------------|-----------|-------------------------------------------|----------|
| id              | integer   | Primary key                               | MVP      |
| runId           | integer   | Not null, Foreign key to Runs (many side) | MVP      |
| trainerName     | string    | Not null (if implemented)                 | Stretch  |
| baseValue       | integer   | Not null                                  | MVP      |
| avoidedSweeping | boolean   | Not null, default: false                  | Stretch  |
| noItemsUsed     | boolean   | Not null, default: false                  | Stretch  |
| skipped         | boolean   | Not null, default: false                  | MVP      |
| noFaints        | boolean   | Not null, default: false                  | Stretch  |
| createdAt       | timestamp |                                           | MVP      |
| updatedAt       | timestamp |                                           | MVP      |


### Comments
A comment is a user's communication about a run in particular.
|                 | type      | constraints                               | priority |
|-----------------|-----------|-------------------------------------------|----------|
| id              | integer   | Primary key                               | MVP      |
| runId           | integer   | Not null, Foreign key to Runs (many side) | MVP      |
| trainerName     | string    |                                           | Stretch  |
| baseValue       | integer   | Not null                                  | MVP      |
| avoidedSweeping | boolean   | Not null, default: false                  | Stretch  |
| noItemsUsed     | boolean   | Not null, default: false                  | Stretch  |
| skipped         | boolean   | Not null, default: false                  | MVP      |
| noFaints        | boolean   | Not null, default: false                  | Stretch  |
| createdAt       | timestamp |                                           | MVP      |
| updatedAt       | timestamp |                                           | MVP      |