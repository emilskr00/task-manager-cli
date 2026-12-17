# 📝 Task Manager CLI  
A simple, clean, and fully featured **Command-Line Task Manager** written in Python.  
Supports due dates, priorities, categories, notes, filters, search, import/export and colour-coded tables.

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Status](https://img.shields.io/badge/Status-Active-success)
![License](https://img.shields.io/badge/License-MIT-purple)
![Platform](https://img.shields.io/badge/Platform-Windows-green)

This project was built as a practical portfolio piece to demonstrate:

- Python fundamentals  
- File handling & persistence  
- Dataclasses  
- Clean code structure  
- CLI user experience  
- Terminal UI with [Rich](https://github.com/Textualize/rich) (tables, panels, prompts)  
- Version control workflow (Git + GitHub)

---

## ⚙️ Getting started

You need **Python 3.10+** and the `rich` library.

```sh
pip install rich
python task_manager/main.py
```

Your tasks are saved in `tasks.json` in the folder you run the program from (this file is ignored by Git).

---

## 🚀 Features

### ✔ Add tasks with:
- Title  
- Optional due date (YYYY-MM-DD)  
- Priority (Low / Medium / High)  
- Optional notes  
- Optional category (e.g. Work, School, Personal)

### ✔ Overview dashboard
- Shown every time the main menu opens  
- Total, completed, active and overdue tasks, plus tasks due today

### ✔ View tasks:
- Shown in a table: ID, title, status, priority, due date, category, notes  
- Automatically sorted by priority  
- Overdue tasks flagged with a red ⚠ OVERDUE label  
- Completed tasks marked ✅ Done in green  

### ✔ Edit existing tasks:
- Change the title, due date, priority, notes or category  
- Press Enter to keep the current value, or `-` to clear the due date  
- All through an interactive menu

### ✔ Filter and search:
- Filter by: active, completed, overdue, due today, high priority, or a category  
- Search titles, notes and categories (case-insensitive), or find a task by its ID

### ✔ Export and import:
- Export to JSON (backup), CSV or a plain text file  
- Import tasks from a JSON file (added to your existing tasks)

### ✔ Manage tasks:
- Complete tasks  
- Delete tasks  
- Persistent storage in `tasks.json`

---  

## 🖥 Menus

**Main menu**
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

**Filter tasks**
```
1. All tasks
2. Active only (⏳)
3. Completed only (✅)
4. Overdue (⚠)
5. Due today (📅)
6. High priority only (🔥)
7. By category (tag)
8. Back
```

**Edit task**: choose the title, due date, priority, notes or category to change.

**Export / Import**: export to JSON, CSV or text, or import from JSON.

---

## 📄 License

MIT. See [LICENSE](task_manager/LICENSE).
