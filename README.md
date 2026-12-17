# Task Manager CLI

A task manager that runs in the terminal, written in Python.

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![License](https://img.shields.io/badge/License-MIT-purple)

## Setup

Requires Python 3.10+ and [Rich](https://github.com/Textualize/rich).

```sh
pip install rich
python task_manager/main.py
```

Tasks are saved to `tasks.json` in the folder you run it from.

## Features

- Add tasks with a title, and optionally a due date, priority, notes and category
- List tasks in a table, sorted by priority, with overdue and completed tasks marked
- Edit, complete and delete tasks
- Filter by status, due date, priority or category
- Search by text or task ID
- Export to JSON, CSV or text, and import from JSON
- Summary of total, active, completed, overdue and due-today tasks on the main screen

## Usage

Everything is done through numbered menus:

```
1. List tasks
2. Add task
3. Complete task
4. Delete task
5. Edit task
6. Filter tasks
7. Search tasks
8. Export / Import
9. Quit
```

When editing, press Enter to keep the current value. Enter `-` to clear a due date.

## License

MIT. See [LICENSE](task_manager/LICENSE).
