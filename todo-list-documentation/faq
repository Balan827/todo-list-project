# To-Do List Application – Frequently Asked Questions

**Version:** 1.0  
**Last Updated:** December 2026

## 1. General Questions

### 1.1 What is the To-Do List application?

The To-Do List application is a web-based task management tool that allows users to create, organize, update, complete, and delete tasks.

It uses Node.js and Express.js for backend functionality and SQLite for persistent data storage.

### 1.2 Do I need an account to use the application?

No. The current implementation does not include user accounts or authentication.

### 1.3 Does the application require an internet connection?

The application runs locally on your computer. Once the required dependencies are installed, an internet connection is not normally required to use the application locally.

## 2. Installation and Setup

### 2.1 What software do I need to run the application?

The application requires:

- Node.js
- npm
- The project dependencies
- A modern web browser

Git is optional but recommended for downloading the project repository.

### 2.2 How do I install the application?

Clone the repository:

```bash
git clone https://github.com/Balan827/todo-list-project.git
```

Navigate into the project directory:

```bash
cd todo-list-project
```

Install the dependencies:

```bash
npm install
```

For additional instructions, refer to the [Getting Started Guide](getting-started.md).

### 2.3 How do I start the application?

Run:

```bash
node server.js
```

Alternatively, use `npm start` if a start script is configured in `package.json`.

When the server starts successfully, the terminal displays:

```text
Server running at http://localhost:3000
```

### 2.4 How do I stop the application?

Return to the terminal where the server is running and press `Ctrl + C`.

## 3. Task Management

### 3.1 How do I create a task?

Enter a task description in the task input field, select a due date if applicable, and use the application's add-task control.

The new task should appear in the task list.

### 3.2 Can I edit an existing task?

Yes. Use the edit control associated with the task, modify its information, and save the changes.

### 3.3 How do I mark a task as completed?

Select the completion control associated with the task.

The application updates the task's completion status.

### 3.4 Can I delete a task?

Yes. Select the delete control associated with the task.

Deleting a task permanently removes its record from the database.

### 3.5 Can a task have a due date?

Yes. Tasks can have a due date stored in the database as text.

## 4. Data Storage and Persistence

### 4.1 Where are my tasks stored?

Task information is stored in a local SQLite database file named `database.db`.

The database contains a table named `tasks`.

### 4.2 Will my tasks disappear if I refresh the browser?

No. Task information is stored in SQLite rather than exclusively in browser memory.

Previously saved tasks should remain available after refreshing the page, provided the database is accessible.

### 4.3 Will my tasks remain after restarting the server?

Yes. SQLite stores task information in a database file, allowing information to persist between server sessions.

### 4.4 What happens if the database file is missing?

The application creates a database connection and initializes the `tasks` table if it does not already exist.

However, creating a new database does not recover previously stored tasks. If the original database file is missing, its previous data must be restored from a backup.

### 4.5 Should I delete the database file?

No, not if you want to preserve your existing tasks.

Deleting the database file may result in the loss of stored task information.

## 5. Troubleshooting

### 5.1 The application does not load.

**Possible causes:**
- The server is not running.
- The application is using an unavailable port.
- The browser is accessing an incorrect URL.

**Solutions:**

1. Confirm that the server is running.
2. Check the terminal for error messages.
3. Open `http://localhost:3000` in your browser.
4. Check whether another application is already using port 3000.

### 5.2 The server reports that port 3000 is already in use.

Another application may already be using the port.

**Solutions:**

1. Check whether another instance of the To-Do List application is running.
2. Stop the existing server using `Ctrl + C` in its terminal.
3. Restart the application.

### 5.3 The server cannot find a required module.

This may occur if the project dependencies have not been installed.

**Solution:**

Navigate to the project directory and run:

```bash
npm install
```

Restart the server after installation completes.

### 5.4 Tasks do not appear after refreshing the page.

**Possible causes:**
- A task was not successfully saved.
- The backend encountered a database error.
- The frontend encountered a JavaScript error.

**Solutions:**

1. Refresh the browser.
2. Check the browser developer console.
3. Review the server terminal for errors.
4. Confirm that `database.db` exists in the project directory.

### 5.5 The application cannot access the database.

**Possible causes:**
- The database file cannot be opened.
- The project directory does not have the required file permissions.
- The database is unavailable or corrupted.

**Solutions:**

1. Confirm that the project directory is accessible.
2. Check that the database file exists.
3. Review the terminal for SQLite errors.
4. Restore the database from a backup if necessary.

### 5.6 A task does not update or delete as expected.

**Possible causes:**
- The request failed.
- The supplied task identifier is incorrect.
- The backend encountered a database error.

**Solutions:**

1. Refresh the application.
2. Check the browser console.
3. Review the server terminal.
4. Confirm that the task still exists.

## 6. Additional Resources

For further assistance, refer to:

- [Getting Started Guide](getting-started.md)
- [User Guide](user-guide.md)
- [API Reference](api-reference.md)
- [Technical Specification](technical-specification.md)
