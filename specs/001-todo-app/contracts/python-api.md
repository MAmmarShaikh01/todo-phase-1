# Python API Contracts: Console-Based Python Todo Application

## Module: models.task

### Class: Task
```python
class Task:
    def __init__(self, content: str, priority: str = "medium"):
        """
        Initialize a new task.

        Args:
            content (str): The task description
            priority (str): Priority level ("low", "medium", "high")

        Raises:
            ValueError: If content is empty or priority is invalid
        """

    def mark_complete(self):
        """
        Mark the task as completed and set completed_at timestamp.
        """

    def mark_incomplete(self):
        """
        Mark the task as incomplete and clear completed_at timestamp.
        """

    def add_tag(self, tag: str):
        """
        Add a tag to the task.

        Args:
            tag (str): The tag to add

        Raises:
            ValueError: If tag is empty
        """

    def remove_tag(self, tag: str):
        """
        Remove a tag from the task.

        Args:
            tag (str): The tag to remove
        """

    def update_content(self, new_content: str):
        """
        Update the task content.

        Args:
            new_content (str): The new content for the task

        Raises:
            ValueError: If new_content is empty
        """

    def update_priority(self, new_priority: str):
        """
        Update the task priority.

        Args:
            new_priority (str): New priority level ("low", "medium", "high")

        Raises:
            ValueError: If priority is invalid
        """

    def update_due_date(self, new_due_date):
        """
        Update the task due date.

        Args:
            new_due_date (datetime): The new due date

        Raises:
            ValueError: If due date is in the past
        """
```

## Module: services.task_service

### Class: TaskService
```python
class TaskService:
    def __init__(self):
        """
        Initialize the task service with an empty task collection.
        """

    def add_task(self, content: str, priority: str = "medium") -> Task:
        """
        Create and add a new task to the collection.

        Args:
            content (str): The task description
            priority (str): Priority level ("low", "medium", "high")

        Returns:
            Task: The newly created task with assigned ID

        Raises:
            ValueError: If content is invalid
        """

    def get_task(self, task_id: int) -> Task:
        """
        Retrieve a task by its ID.

        Args:
            task_id (int): The ID of the task to retrieve

        Returns:
            Task: The task object

        Raises:
            ValueError: If task with ID doesn't exist
        """

    def get_all_tasks(self) -> List[Task]:
        """
        Get all tasks in the collection.

        Returns:
            List[Task]: List of all tasks
        """

    def update_task(self, task_id: int, **kwargs) -> Task:
        """
        Update task properties.

        Args:
            task_id (int): ID of the task to update
            **kwargs: Properties to update (content, priority, due_date, etc.)

        Returns:
            Task: The updated task

        Raises:
            ValueError: If task doesn't exist or updates are invalid
        """

    def delete_task(self, task_id: int) -> bool:
        """
        Remove a task by ID.

        Args:
            task_id (int): ID of the task to delete

        Returns:
            bool: True if task was deleted, False if not found
        """

    def mark_task_complete(self, task_id: int) -> Task:
        """
        Mark a task as complete.

        Args:
            task_id (int): ID of the task to mark complete

        Returns:
            Task: The updated task

        Raises:
            ValueError: If task doesn't exist
        """

    def mark_task_incomplete(self, task_id: int) -> Task:
        """
        Mark a task as incomplete.

        Args:
            task_id (int): ID of the task to mark incomplete

        Returns:
            Task: The updated task

        Raises:
            ValueError: If task doesn't exist
        """

    def filter_tasks(self, **filters) -> List[Task]:
        """
        Filter tasks based on criteria.

        Args:
            **filters: Filter criteria (status, priority, tags, etc.)

        Returns:
            List[Task]: List of tasks matching the criteria
        """

    def sort_tasks(self, sort_by: str, reverse: bool = False) -> List[Task]:
        """
        Sort tasks by specified field.

        Args:
            sort_by (str): Field to sort by ("created_at", "priority", "due_date", "status")
            reverse (bool): Whether to sort in descending order

        Returns:
            List[Task]: List of tasks in sorted order
        """
```

## Module: cli.menu

### Class: Menu
```python
class Menu:
    def display_main_menu(self):
        """
        Display the main menu options to the user.
        """

    def get_user_choice(self) -> str:
        """
        Get and validate user menu choice.

        Returns:
            str: The user's menu choice
        """

    def handle_add_task(self):
        """
        Handle the add task workflow.
        """

    def handle_list_tasks(self):
        """
        Handle the list tasks workflow.
        """

    def handle_mark_task(self):
        """
        Handle the mark task workflow.
        """

    def handle_edit_task(self):
        """
        Handle the edit task workflow.
        """

    def handle_delete_task(self):
        """
        Handle the delete task workflow.
        """

    def handle_filter_tasks(self):
        """
        Handle the filter tasks workflow.
        """

    def handle_sort_tasks(self):
        """
        Handle the sort tasks workflow.
        """
```