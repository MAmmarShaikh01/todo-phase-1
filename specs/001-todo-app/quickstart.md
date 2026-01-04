# Quickstart Guide: Console-Based Python Todo Application

## Getting Started

### Prerequisites
- Python 3.8 or higher
- No external dependencies required (uses standard library only)

### Running the Application
1. Navigate to the project directory
2. Run the application: `python todo_app/main.py`
3. The application will start in interactive mode with a menu-driven interface

### Basic Usage
1. The application starts with a main menu showing available options
2. Select options by entering the corresponding number
3. Follow the prompts to provide required information
4. The application will display results and return to the menu

### Example Workflow
1. Launch the application: `python todo_app/main.py`
2. Choose option 1 to add a new task
3. Enter your task description when prompted
4. Choose priority level (low, medium, high)
5. Return to main menu and select option 2 to view all tasks
6. Select option 3 to mark a task as complete when done

## Key Features
- Add, edit, and delete tasks
- Mark tasks as complete/incomplete
- Set task priorities (low, medium, high)
- Set due dates for tasks
- Filter tasks by completion status, priority, or tags
- Sort tasks by creation date, due date, or priority
- Create recurring tasks (daily, weekly, monthly, yearly)
- View task details with due dates and tags

## Development Setup
- Clone the repository
- The application runs with standard Python installation (no setup required)
- Tests can be run with: `python -m unittest discover tests/`

## Architecture Overview
- `main.py`: Entry point with main menu loop
- `models/task.py`: Task data model
- `services/task_service.py`: Business logic for task operations
- `cli/menu.py`: Console interface and menu system
- `cli/input_handler.py`: Input validation and parsing
- `utils/validators.py`: Validation utilities