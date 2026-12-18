# To-Do List

A lightweight, client-side task manager built with HTML, CSS, JavaScript and Bootstrap. Create tasks with a title and description, view them in a table, and remove them when they are no longer needed. Tasks are persisted using the browser's local storage.

[Live demo](https://phinix-morgan.github.io/to-do_list/) · [Report an issue](https://github.com/Phinix-Morgan/to-do_list/issues)

## Features

- Create tasks containing a title and description.
- View saved tasks in a numbered table.
- Delete individual tasks.
- Restore saved tasks when the page loads.
- Run without a project backend or remote database.

## Technology stack

| Technology | Purpose |
| --- | --- |
| HTML5 | Form and task table |
| CSS3 | Application styling |
| JavaScript | Task operations and dynamic table rendering |
| Bootstrap 5.3.3 | Locally bundled layout and UI assets |
| Browser Local Storage API | JSON-based task persistence |

## Getting started

### Prerequisites

- A modern web browser with JavaScript and local storage enabled.
- Git, if cloning the repository; downloading the source ZIP also works.
- Python 3, only for the recommended local HTTP server.

Bootstrap is already included in the repository. No npm installation, build step, API key, environment variables or database setup is needed.

### 1. Get the source

```bash
git clone https://github.com/Phinix-Morgan/to-do_list.git
cd to-do_list
```

### 2. Run locally (recommended)

From the repository root:

```bash
python3 -m http.server 8000
```

On Windows, use `py -m http.server 8000` if Python is installed via the Python launcher.

Open [http://localhost:8000](http://localhost:8000) in your browser. Press `Ctrl+C` in the terminal to stop the server.

**Alternative:** Open `index.html` directly. Storage behavior for `file://` URLs can vary by browser, so use the HTTP server for reliable local testing.

## Usage

1. Enter a task title, such as `Review README`.
2. Enter a description, such as `Check the setup instructions`.
3. Select **Add To List**. The task appears in the table.
4. Refresh the page using the same browser and address to check that the task is restored.
5. Select **Delete** beside a task to remove it from the table and storage.

There is no separate completion checkbox or editing action in the current version.

## How it works

```mermaid
flowchart TD
    A[Page load] --> B[Read itemsJson from local storage]
    B --> C[Render task table]
    D[Add or delete a task] --> E[Update task array]
    E --> F[Save JSON to local storage]
    F --> C
```

The application stores a JSON array under the local storage key `itemsJson`. Each task is represented by an object with `title` and `des` properties:

```json
[
  {
    "title": "Review README",
    "des": "Check the setup instructions"
  }
]
```

Storage is specific to the browser profile and origin (scheme, hostname and port). Tasks are not synchronized between devices or different site addresses. Clearing site data can permanently remove saved tasks.

## Project structure

```text
to-do_list/
├── index.html    # Task form and table
├── app.js        # Task operations and persistence
├── style.css     # Custom styles
├── css/          # Bundled Bootstrap CSS assets
├── js/           # Bundled Bootstrap JavaScript assets
└── README.md
```

## Deployment

Deploy the repository root as a static site with `index.html` as the entry point. For GitHub Pages, select the branch containing the application and the root (`/`) folder under **Settings → Pages**.

Preserve the `css/` and `js/` directories along with the application's source files.

## Troubleshooting and limitations

| Issue | What to check |
| --- | --- |
| Saved tasks seem to be missing | Use the same browser profile and site address; make sure site storage has not been cleared or blocked. |
| Page reloads after adding a task | The current form does not prevent default submission. A reload can occur even when the task has been saved. |
| Styles are missing | Ensure the local Bootstrap folders and `style.css` are present and in their original locations. |

> [!IMPORTANT]
> Use this version for non-sensitive, trusted plain-text tasks only. Task values are currently rendered as HTML without escaping, and default form submission can place entered text in the URL. These behaviors should be corrected before production use with untrusted data.

Task editing, completion status, due dates, filtering and cross-device synchronization are not implemented.

## License

The original project documentation identifies the MIT License. A standalone project license file has not yet been included. Bundled Bootstrap assets retain their upstream license notices.
