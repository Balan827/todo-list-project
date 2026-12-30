# Development Workflow

## 1. Overview

This document describes the recommended development workflow for the To-Do List application. It provides guidance for setting up the development environment, making code changes, testing functionality, managing Git changes, and maintaining project documentation.

The workflow is intended to help developers work consistently while keeping the codebase organized and maintainable.

## 2. Development Environment

The application uses the following technologies:

- **HTML, CSS, and JavaScript:** Frontend development.
- **Node.js:** JavaScript runtime.
- **Express.js:** Backend web framework.
- **SQLite:** Database management.
- **Git and GitHub:** Version control and source code management.
- **Visual Studio Code:** Recommended code editor.

### Prerequisites

Before contributing to the project, ensure that the following are installed:

- Node.js
- npm (included with Node.js)
- Git
- A code editor, such as Visual Studio Code

## 3. Initial Setup

Follow these steps to prepare the project for development.

### Step 1: Clone the Repository

Open a terminal and run:

```bash
git clone https://github.com/Balan827/todo-list-project.git
```

Navigate into the project directory:

```bash
cd todo-list-project
```

### Step 2: Install Dependencies

Install the required Node.js packages:

```bash
npm install
```

### Step 3: Start the Application

Start the Express server:

```bash
node server.js
```

The server should display:

```text
Server running at http://localhost:3000
```

Open the following address in a browser:

```text
http://localhost:3000
```

The backend opens the SQLite database and creates the tasks table if it does not already exist.

## 4. Recommended Development Workflow

The following workflow is recommended when implementing a new feature or fixing an issue.

### Step 1: Update the Main Branch

Before beginning new work, retrieve the latest changes:

```bash
git checkout main
git pull origin main
```

This helps ensure development starts from the most recent version.

### Step 2: Create a Feature Branch

Create a separate branch for the change:

```bash
git checkout -b feature/short-description
```

For example:

```bash
git checkout -b feature/task-filtering
```

Using separate branches helps keep individual changes organized.

### Step 3: Implement the Changes

Make the required modifications using the appropriate project files.

When developing a feature:

- Keep changes focused on the intended functionality.
- Follow the existing coding style.
- Use clear and descriptive variable and function names.
- Avoid introducing unnecessary dependencies.
- Update documentation when functionality or setup instructions change.

### Step 4: Test the Changes

Run the application:

```bash
node server.js
```

Open the application at `http://localhost:3000` and check the affected functionality.

A recommended manual testing checklist includes:

- [ ] The application starts without server errors.
- [ ] Existing tasks can be retrieved.
- [ ] New tasks can be created.
- [ ] Existing tasks can be edited.
- [ ] Task completion can be updated.
- [ ] Tasks can be deleted.
- [ ] Due dates are handled correctly.
- [ ] Task data remains available after refreshing the page.
- [ ] The browser console does not show unexpected errors.

Testing should also include relevant edge cases, such as empty input and invalid task IDs.

### Step 5: Review the Changes

Before committing, review the modified files:

```bash
git status
```

Review the changes themselves:

```bash
git diff
```

Confirm that:

- Only relevant files have been modified.
- No temporary files or sensitive information have been included.
- Documentation reflects any changed functionality.
- The application still starts and behaves as expected.

### Step 6: Commit the Changes

Stage the relevant files:

```bash
git add .
```

Create a commit with a descriptive message:

```bash
git commit -m "Describe the changes"
```

For example:

```bash
git commit -m "Add task filtering functionality"
```

Commit messages should briefly explain what was changed.

### Step 7: Push the Branch

Push the feature branch to GitHub:

```bash
git push -u origin feature/short-description
```

For example:

```bash
git push -u origin feature/task-filtering
```

The changes will then be available on GitHub.

A pull request can be created to review the changes before merging them into the main branch. This is a recommended collaboration practice rather than a required step in the current project workflow.

## 5. Project and File Management

Keeping the repository organized makes the application easier to maintain and understand.

Recommended practices include:

- Keep frontend files in the `public/` directory.
- Keep backend server functionality in `server.js`.
- Store project documentation in the `docs/` directory.
- Keep dependency information in `package.json` and `package-lock.json`.
- Use `.gitignore` to exclude generated files and local data.

### Files That Should Not Be Committed

The following files should remain excluded from version control:

| File or directory | Reason |
|---|---|
| `node_modules/` | Dependencies can be restored using `npm install`. |
| `database.db` | Contains local application data. |
| Other local database files | May contain personal or development data. |

Avoid committing database files, temporary backups, or sensitive information.

## 6. Documentation Maintenance

Documentation should be updated whenever a code change affects how the application is installed, used, configured, or maintained.

The project documentation is stored in the `docs/` directory.

| Document | Purpose |
|---|---|
| `getting-started.md` | Explains installation and initial setup. |
| `user-guide.md` | Describes how to use the application. |
| `api-reference.md` | Documents backend API endpoints. |
| `technical-specification.md` | Describes the architecture and technical design. |
| `faq.md` | Answers common questions and troubleshooting issues. |
| `development-workflow.md` | Describes development and contribution practices. |

### Documentation Best Practices

- Use Markdown headings to organize information.
- Write clear, concise instructions.
- Use numbered lists for procedures.
- Use code blocks for commands and code examples.
- Use tables when comparing technical information.
- Keep API examples consistent with the actual implementation.
- Review documentation after changes to application functionality.

## 7. Troubleshooting Development Issues

| Issue | Suggested Solution |
|---|---|
| Dependencies are missing | Run `npm install`. |
| Server fails to start | Check the terminal for errors and confirm the required packages are installed. |
| Port 3000 is already in use | Stop the other process using the port before restarting the application. |
| Database cannot be accessed | Check that the application has permission to access its database file. |
| Changes are not appearing | Refresh the browser and confirm the server is running the updated code. |
| Git changes are not appearing on GitHub | Confirm that the changes were committed and pushed to the correct branch. |

## 8. Future Development Recommendations

The following improvements could strengthen the development process as the application grows:

- Introduce automated tests for backend API endpoints.
- Add input validation for task creation and updates.
- Improve error handling and user feedback.
- Establish a consistent pull request review process.
- Add continuous integration to run tests automatically.
- Include screenshots and diagrams in the project documentation.

These improvements would help increase reliability, maintainability, and collaboration as additional features are introduced.

## 9. Related Documentation

- [Getting Started Guide](getting-started.md)
- [User Guide](user-guide.md)
- [API Reference](api-reference.md)
- [Technical Specification](technical-specification.md)
- [FAQ](faq.md)
