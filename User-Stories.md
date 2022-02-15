## Users
### Read
**As a user with an account, the site should recognize my credentials to allow me to log in.**

Acceptance Criteria:
- Accessible when: not logged in
- Provides visible error messages when login fails
- Redirects to tasks list when successful
- Contains link to signup page

**As a logged in user, the site should tell me I am logged in and to which account.**

Acceptance Criteria:
- Should be visible in upper right corner

### Create
**As a user who wants to create an account, the site should allow me to signup with a unique credential set.**

Acceptance Criteria:
- Provides visible error message when signup fails
- Redirects to tasks list when successful
- Contains link to login page

### Update
Not supported for MVP

### Delete
Not supported for MVP

## Tasks
### Read
**As a logged in user, the site should show me the tasks I've made based on the filtering I've selected.**

Acceptance Criteria:
- Accessible when: logged in
- Clicking on task should open right panel to display task details
- When existing task notes are hovered, buttons for editing or deleting that note are shown

### Create
**As a logged in user, I can create a new task to remind myself to do something.**

Acceptance Criteria:
- Accessible when: logged in
- Task are created from text input after user clicks "Add Task"
- Add Task button is hidden when text input is not focused
- Add Task button is disabled when text input is empty
- Task is created without due date or notes
- Created tasks default to the "Inbox" list
- Task is added to view without reload

### Update
**As a logged in user, I can change the data associated with my tasks (deadline, notes, completed, etc).**

Acceptance Criteria:
- Accessible when: logged in
- Due date updates when date is selected in date input
- List is updated when list option is selected from select menu
   - After changing a task's list, the task list filters to the chosen list
- Notes are updated from a text input when the user clicks the save button
   - Save and cancel buttons on new notes are not visible unless new note text input is focused

### Delete
**As a logged in user, I can delete a task I no longer want.**

Acceptance Criteria:
- Accessible when: logged in
- Deleted task is removed from task view without reload

## Lists
### Read
**As a logged in user, I can see the lists I've created based on the filtering I've selected.**

Acceptance Criteria:
- Accessible when: logged in
- Lists are enumerated in left navbar

### Create
**As a logged in user, I can create a new list to organize my tasks.**

Acceptance Criteria:
- Accessible when: logged in
- When new list button is clicked, a model appears to prompt the user for the name of the new list
- The new list modal includes a confirm button (disabled when text input is empty) and a cancel button as well as a window closing X
- The new list is added to the left navbar without a reload

### Update
**As a logged in user, I can add tasks to my lists or rename my lists to organize my tasks.**

Acceptance Criteria:
- Accessible when: logged in
- When renamed, the left navbar is updated without reloading with the new list name

### Delete
**As a logged in user, I can delete one of my lists without changing any of the tasks in that list.**

Acceptance Criteria:
- Accessible when: logged in
- Has a confirmation modal to delete the list
- When a list is deleted, the left navbar is updated without reloading