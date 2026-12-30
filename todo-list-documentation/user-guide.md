# To-Do List Application – User Guide

**Version:** 1.0  
**Last Updated:** December 2026

## 1. Introduction

The To-Do List application is a task management tool that allows users to organize their activities, track task completion, and manage deadlines.

This guide explains how to use the application's features, including creating, editing, completing, and deleting tasks.

### 1.1 Key Features

- Create and manage tasks.
- Edit existing task descriptions.
- Assign due dates to tasks.
- Mark tasks as completed.
- Delete tasks that are no longer needed.
- Automatically save task information using persistent database storage.

## 2. Accessing the Application

Before using the application, ensure that the server has been started.

1. Open the project in your development environment.
2. Start the application using the configured startup command.
3. Open a web browser.
4. Navigate to:

   `http://localhost:3000`

The application interface should appear in the browser.

## 3. Managing Tasks

### 3.1 Creating a Task

To create a new task:

1. Locate the task input field.
2. Enter a description of the task.
3. Select a due date if applicable.
4. Submit the task using the application's add-task control.

The new task should appear in the task list.

**Tip:** Use clear and descriptive task names to make tasks easier to identify.

### 3.2 Editing a Task

To modify an existing task:

1. Locate the task you want to change.
2. Select its edit control.
3. Modify the task description.
4. Save the changes.

The updated information should appear in the task list.

### 3.3 Marking a Task as Completed

To mark a task as completed:

1. Locate the task in the task list.
2. Select its completion control.

The task's completion status will be updated.

Completed tasks can be distinguished from incomplete tasks through the application's visual indicators.

### 3.4 Deleting a Task

To remove a task:

1. Locate the task you want to delete.
2. Select its delete control.
3. Confirm the deletion.

The task will be removed from the task list and database.

**Note:** Deleting a task permanently removes its database record.

## 4. Task Storage and Persistence

The application uses an SQLite database to store task information.

Task records contain the following information:

| Field | Description |
|---|---|
| Task ID | Unique identifier assigned to each task |
| Description | Text describing the task |
| Completion Status | Indicates whether the task is completed |
| Due Date | The date by which the task should be completed |

Task information is stored in the database rather than exclusively in browser memory.

This allows tasks to remain available after refreshing the browser or restarting the application, provided the database file is retained.

## 5. Troubleshooting

### 5.1 The Application Does Not Load

**Possible causes:**
- The server is not running.
- The application is using a different port.
- The browser is accessing an incorrect URL.

**Recommended actions:**
1. Confirm that the server is running.
2. Check the terminal for error messages.
3. Verify that the browser is accessing `http://localhost:3000`.

### 5.2 Tasks Do Not Appear After Refreshing

**Possible causes:**
- The database connection failed.
- The task was not successfully saved.
- The application encountered a server-side error.

**Recommended actions:**
1. Refresh the application.
2. Check the browser console for errors.
3. Check the server terminal for database errors.
4. Confirm that the database file is available.

### 5.3 The Server Will Not Start

**Recommended actions:**
1. Confirm that Node.js is installed.
2. Navigate to the project directory.
3. Run `npm install` to install dependencies.
4. Check whether port 3000 is already in use.
5. Review the terminal output for additional information.

## 6. Additional Resources

For additional technical information, refer to:

- [Getting Started Guide](getting-started.md)
- [API Reference](api-reference.md)

