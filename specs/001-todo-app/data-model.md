# Data Model: Console-Based Python Todo Application

## Task Entity

### Properties
- **id** (int): Unique identifier for the task (auto-generated)
- **content** (str): The main text content/description of the task
- **completed** (bool): Whether the task is completed (default: False)
- **created_at** (datetime): Timestamp when the task was created
- **priority** (str): Priority level of the task (values: "low", "medium", "high", default: "medium")
- **due_date** (datetime, optional): Deadline for the task (default: None)
- **tags** (list[str]): List of tags associated with the task (default: empty list)
- **completed_at** (datetime, optional): Timestamp when task was marked complete (default: None)
- **is_recurring** (bool): Whether the task is recurring (default: False)
- **recurrence_pattern** (str, optional): Pattern for recurring tasks (values: "daily", "weekly", "monthly", "yearly", default: None)
- **recurrence_end** (datetime, optional): End date for recurring tasks (default: None)

### Methods
- `__init__(content: str, priority: str = "medium")`: Initialize a new task
- `mark_complete()`: Mark the task as completed and set completed_at timestamp
- `mark_incomplete()`: Mark the task as incomplete and clear completed_at timestamp
- `add_tag(tag: str)`: Add a tag to the task
- `remove_tag(tag: str)`: Remove a tag from the task
- `update_content(new_content: str)`: Update the task content
- `update_priority(new_priority: str)`: Update the task priority
- `update_due_date(new_due_date: datetime)`: Update the task due date
- `is_overdue() -> bool`: Check if the task is past its due date
- `is_due_soon(hours: int = 24) -> bool`: Check if the task is due soon
- `generate_next_occurrence() -> Task`: Generate the next occurrence for recurring tasks

### Validation Rules
- Content must not be empty or contain only whitespace
- Priority must be one of: "low", "medium", "high"
- Due date must be a future date if provided
- Tags must be non-empty strings
- Recurrence pattern must be one of: "daily", "weekly", "monthly", "yearly" if recurring

## TaskService Entity

### Responsibilities
- Manage the collection of Task objects in memory
- Provide CRUD operations for tasks
- Handle task filtering and sorting operations
- Maintain the in-memory data store
- Handle recurring task generation

### Methods
- `add_task(content: str, priority: str = "medium") -> Task`: Create and add a new task
- `get_task(task_id: int) -> Task`: Retrieve a task by ID
- `get_all_tasks() -> List[Task]`: Get all tasks
- `update_task(task_id: int, **kwargs) -> Task`: Update task properties
- `delete_task(task_id: int) -> bool`: Remove a task by ID
- `mark_task_complete(task_id: int) -> Task`: Mark task as complete
- `mark_task_incomplete(task_id: int) -> Task`: Mark task as incomplete
- `filter_tasks(**filters) -> List[Task]`: Filter tasks based on criteria
- `sort_tasks(sort_by: str, reverse: bool = False) -> List[Task]`: Sort tasks by specified field
- `get_recurring_tasks() -> List[Task]`: Get all recurring tasks
- `generate_recurring_occurrences() -> None`: Generate new occurrences for recurring tasks

## State Transitions

### Task Status Transitions
- **Incomplete** → **Complete**: When user marks task as done
- **Complete** → **Incomplete**: When user unmarks completed task
- **Active Recurring Task** → **New Instance**: When recurring task generates next occurrence