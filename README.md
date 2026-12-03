# 📚 Homework Tracker

> A clean desktop application for tutors to monitor and manage students' homework assignments.

Built with **Python** and **CustomTkinter**, with persistent JSON storage — no database setup required.

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python)
![CustomTkinter](https://img.shields.io/badge/UI-CustomTkinter-informational)

---

## ✨ Features

| Feature | Details |
|---|---|
| **Add / remove students** | Manage your student roster from the sidebar |
| **Add assignments** | Set title, notes, assigned date and due date using calendar pickers; the due date defaults to **one week from today** |
| **Edit assignments** | Change the title, notes and dates of an existing assignment |
| **Delete assignments** | Remove a task with a confirmation prompt |
| **Toggle status** | Mark assignments as *Done* or revert to *Pending* |
| **Due date & overdue alert** | Overdue pending tasks are highlighted automatically |
| **Student history** | Full assignment log per student (newest first) with dates and statuses |
| **Completion stats** | Live count and percentage shown in the student header |
| **Filter by status** | View All / Pending / Done assignments instantly |
| **Search students** | Real-time name filtering in the sidebar |
| **Light & Dark modes** | Switch in the ⚙ settings panel (top-right corner) |
| **Polish & English UI** | Language switch in the ⚙ settings panel (Polish by default); the choice is saved to `settings.json` |
| **Persistent storage** | All data saved automatically to `homework_data.json` |

---

## 🚀 Getting Started

### Prerequisites

- Python **3.10** or newer

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/bartox125/tutorApp.git
   cd tutorApp
   ```

2. **Install the only required dependency**
   ```bash
   pip install customtkinter
   ```

3. **Run the app**
   ```bash
   python main.py
   ```

No additional configuration is needed. Using a virtual environment (`python -m venv .venv`) is optional.

`homework_data.json` and `settings.json` are always created next to the source files, regardless of the directory the app is started from.

---

## 📁 Project Structure

```
tutorApp/
├── main.py              # Entry point — run this file
├── data_manager.py      # Business logic & JSON persistence (no UI code)
├── app.py               # CustomTkinter GUI (no business logic)
├── date_picker.py       # Date input field & calendar popup widget
├── i18n.py              # Translations (pl/en) and language setting
├── homework_data.json   # Auto-generated database (git-ignored)
├── settings.json        # Auto-generated UI settings, e.g. language (git-ignored)
├── .gitignore
└── README.md
```

### Architecture

The project follows a strict **separation of concerns**:

```
main.py
  │
  ├── DataManager (data_manager.py)
  │     Pure Python — reads/writes homework_data.json
  │     Raises domain exceptions (StudentNotFound, AssignmentNotFound,
  │     InvalidFieldValue, DatabaseError)
  │
  └── HomeworkTrackerApp (app.py)
        CustomTkinter root window + ⚙ settings panel (theme, language)
        ├── StudentPanel             — left sidebar: search, student list
        │     AddStudentDialog       — modal
        └── StudentDetailPanel       — main content: stats, filter, assignment list
              AddAssignmentDialog    — modal with two date inputs
              AssignmentRow          — single assignment widget
                EditAssignmentDialog — modal

date_picker.py — DateInput (text field + 📅 button) and DatePickerPopup (calendar)
i18n.py        — t() translation lookup, language persisted in settings.json
```

---

## 🛡️ Error Handling

- **Empty student name** → error dialog, no data written
- **Empty assignment title** → error dialog, no data written
- **Invalid date** → the field is outlined in red and an error with a YYYY-MM-DD format hint is shown; the dialog stays open and entered values are preserved
- **Deleting a student or assignment** always requires confirmation
- **Unreadable or invalid database** → startup shows an error and leaves the original file untouched. Restore or repair the file before restarting.
- **Failed save** → an error is shown; the previous database file and in-memory records stay unchanged (saves use atomic file replacement)

---

## 🗂️ Data Format

Data is stored in plain JSON (`homework_data.json`):

```json
{
  "students": {
    "<uuid>": {
      "id": "...",
      "full_name": "Alice Johnson",
      "date_added": "2024-10-28",
      "assignments": {
        "<uuid>": {
          "id": "...",
          "title": "Algebra exercises p.45",
          "description": "Exercises 1 through 10",
          "date_assigned": "2024-10-28",
          "due_date": "2024-11-04",
          "status": "Done"
        }
      }
    }
  }
}
```

- Dates use the `YYYY-MM-DD` format; `due_date` may be `null`.
- `status` is either `"Pending"` or `"Done"` (stored in English regardless of the UI language).

---

## 📦 Dependencies

| Package | Version | Purpose |
|---|---|---|
| [customtkinter](https://github.com/TomSchimansky/CustomTkinter) | ≥ 6.0 | Modern Tkinter UI widgets |
| `tkinter` | stdlib | Base GUI framework |

All other imports (`json`, `uuid`, `pathlib`, `datetime`, `calendar`, `tempfile`) are part of the Python standard library.
