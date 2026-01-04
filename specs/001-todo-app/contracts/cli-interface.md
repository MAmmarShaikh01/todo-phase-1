# CLI Interface Contracts: Console-Based Python Todo Application

## Command Interface Specification

### Main Menu Commands
The application presents a numbered menu for user interaction:

1. **Add Task**
   - Command: `1` or `add`
   - Input: Task description text, priority (optional), due date (optional)
   - Output: Confirmation message with task ID
   - Error cases: Empty task content returns to menu with error message

2. **List Tasks**
   - Command: `2` or `list`
   - Input: None (shows all tasks) or filter options
   - Output: Formatted list of tasks with status, priority, due date
   - Error cases: No tasks available shows empty state message

3. **Mark Complete/Incomplete**
   - Command: `3` or `complete`
   - Input: Task ID
   - Output: Confirmation of status change
   - Error cases: Invalid task ID shows error and returns to menu

4. **Edit Task**
   - Command: `4` or `edit`
   - Input: Task ID, new content/priority/due date
   - Output: Confirmation of changes
   - Error cases: Invalid task ID or invalid input shows error

5. **Delete Task**
   - Command: `5` or `delete`
   - Input: Task ID
   - Output: Confirmation of deletion
   - Error cases: Invalid task ID shows error

6. **Filter Tasks**
   - Command: `6` or `filter`
   - Input: Filter criteria (priority, status, tags, due date)
   - Output: Filtered list of tasks
   - Error cases: No matching tasks shows appropriate message

7. **Sort Tasks**
   - Command: `7` or `sort`
   - Input: Sort criteria (date, priority, status, due date)
   - Output: Sorted list of tasks
   - Error cases: Invalid sort criteria shows error

8. **Manage Recurring Tasks**
   - Command: `8` or `recurring`
   - Input: Recurrence pattern (daily, weekly, monthly, yearly) and end conditions
   - Output: Confirmation of recurring task setup
   - Error cases: Invalid pattern or end date shows error

9. **Exit**
   - Command: `9` or `exit` or `quit`
   - Input: None
   - Output: Goodbye message and application termination
   - Error cases: None

## Function Contracts

### Task Creation Contract
- **Function**: `add_task(content: str, priority: str = "medium", due_date: datetime = None, is_recurring: bool = False)`
- **Precondition**: Content is non-empty string, priority is valid, due date is future if provided
- **Postcondition**: New Task object created and stored in memory
- **Side effects**: Task ID assigned automatically, recurring tasks scheduled

### Task Retrieval Contract
- **Function**: `get_task(task_id: int)`
- **Precondition**: Task with ID exists
- **Postcondition**: Returns Task object or raises exception if not found

### Task Update Contract
- **Function**: `update_task(task_id: int, **kwargs)`
- **Precondition**: Task with ID exists, updates are valid
- **Postcondition**: Task properties updated, returns updated Task

### Task Deletion Contract
- **Function**: `delete_task(task_id: int)`
- **Precondition**: Task with ID exists
- **Postcondition**: Task removed from memory, returns True if successful

### Recurring Task Generation Contract
- **Function**: `generate_recurring_occurrences()`
- **Precondition**: Recurring tasks exist in memory
- **Postcondition**: New task instances created based on recurrence patterns