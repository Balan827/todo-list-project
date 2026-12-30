# To-Do List Application

A full-stack To-Do List application built with HTML, CSS, JavaScript, Node.js, Express, and SQLite. The application allows users to manage tasks, track completion, and assign due dates, with task data stored in a local database.

The project also includes technical documentation covering setup instructions, application usage, API endpoints, system architecture, and development workflows.

## Features

- Create and manage tasks.
- Edit existing tasks.
- Mark tasks as completed.
- Delete tasks.
- Assign due dates to tasks.
- Persist task data using SQLite.
- Serve frontend files through an Express backend.
- Responsive and personalized pastel-themed interface.

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML | Application structure |
| CSS | Styling and layout |
| JavaScript | Frontend functionality |
| Node.js | Backend runtime |
| Express.js | Server and API routing |
| SQLite | Local database storage |
| Git and GitHub | Version control |

## Getting Started

### Prerequisites

Install the following before running the application:

- [Node.js](https://nodejs.org/)
- npm (included with Node.js)
- [Git](https://git-scm.com/) (optional, for cloning the repository)

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/Balan827/todo-list-project.git
```

**2. Navigate into the project directory**

```bash
cd todo-list-project
```

**3. Install dependencies**

```bash
npm install
```

**4. Start the application**

```bash
node server.js
```

**5. Open the application**

Navigate to:

```text
http://localhost:3000
```

The Express server serves the frontend and connects to the SQLite database. The tasks table is created automatically if it does not already exist.

To stop the server, press `Ctrl + C` in the terminal.

For more detailed instructions, see the [Getting Started Guide](docs/getting-started.md).

## API Overview

The application provides a REST API for managing tasks.

| Method | Endpoint | Description |
|---|---|---|
| GET | `/tasks` | Retrieve all tasks |
| POST | `/tasks` | Create a task |
| PUT | `/tasks/:id` | Update a task |
| DELETE | `/tasks/:id` | Delete a task |

For request parameters, response examples, and implementation details, see the [API Reference](docs/api-reference.md).

## Database Structure

The application uses SQLite to store task information.

The `tasks` table contains the following fields:

| Field | Type | Description |
|---|---|---|
| `id` | INTEGER | Unique task identifier |
| `text` | TEXT | Task description |
| `completed` | INTEGER | Completion status (0 or 1) |
| `dueDate` | TEXT | Task due date |

The database is stored locally and is not included in the Git repository.

## Project Documentation

The `docs/` directory contains documentation covering different aspects of the application.

| Document | Description |
|---|---|
| [Getting Started Guide](docs/getting-started.md) | Installation, configuration, and startup instructions |
| [User Guide](docs/user-guide.md) | Instructions for using the application |
| [API Reference](docs/api-reference.md) | API endpoints, request formats, and responses |
| [Technical Specification](docs/technical-specification.md) | System architecture, technologies, and database design |
| [FAQ](docs/faq.md) | Frequently asked questions and troubleshooting |
| [Development Workflow](docs/development-workflow.md) | Development practices, Git workflow, and documentation maintenance |

## Development

The project uses Git for version control.

A typical development workflow is:

1. Pull the latest changes from the main branch.
2. Create a feature branch.
3. Implement the required changes.
4. Test the application.
5. Review and commit the changes.
6. Push the branch to GitHub.
7. Update relevant documentation.

See the [Development Workflow](docs/development-workflow.md) for more information.

## Future Improvements

Potential improvements include:

- Automated backend API testing.
- Input validation and improved error handling.
- Additional task organization and filtering options.
- Enhanced accessibility.
- Improved application security.

## Acknowledgements

The initial frontend was developed with guidance from the [Codédex To-Do List project tutorial](https://www.codedex.io/projects/create-a-to-do-list-app-with-html-css-js).

The project was subsequently expanded with a Node.js and Express backend and SQLite database integration to support persistent task storage.
