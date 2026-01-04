---
description: "Task list for console-based Python Todo application"
---

# Tasks: Console-Based Python Todo Application

**Input**: Design documents from `/specs/001-todo-app/`
**Prerequisites**: plan.md (required), spec.md (required for user stories), research.md, data-model.md, contracts/

**Tests**: The examples below include test tasks. Tests are OPTIONAL - only include them if explicitly requested in the feature specification.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Include exact file paths in descriptions

## Path Conventions

- **Single project**: `todo_app/`, `tests/` at repository root
- Paths shown below assume single project - adjust based on plan.md structure

<!--
  ============================================================================
  IMPORTANT: The tasks below are the actual tasks based on the feature specification,
  research, data model, and implementation plan.
  ============================================================================-->

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and basic structure

- [X] T001 Create project structure per implementation plan: todo_app/, tests/, and subdirectories
- [X] T002 [P] Create empty module files: todo_app/main.py, todo_app/models/task.py, todo_app/services/task_service.py
- [X] T003 [P] Create empty CLI files: todo_app/cli/menu.py, todo_app/cli/input_handler.py
- [X] T004 [P] Create empty utility file: todo_app/utils/validators.py
- [X] T005 [P] Create test directories: tests/unit/, tests/integration/, tests/fixtures/

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that MUST be complete before ANY user story can be implemented

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

- [X] T006 [P] Implement Task model in todo_app/models/task.py with basic properties (id, content, completed, created_at)
- [X] T007 [P] Implement TaskService in todo_app/services/task_service.py with in-memory storage
- [X] T008 Implement main menu loop in todo_app/main.py with basic menu display
- [X] T009 [P] Create basic input validation utilities in todo_app/utils/validators.py

**Checkpoint**: Foundation ready - user story implementation can now begin in parallel

---

## Phase 3: User Story 1 - Add New Tasks (Priority: P1) 🎯 MVP

**Goal**: Users can quickly add new tasks to their todo list via console interface

**Independent Test**: User can enter task text and see the task appear in the list immediately

### Tests for User Story 1 (OPTIONAL - only if tests requested) ⚠️

- [X] T010 [P] [US1] Unit test for Task model initialization in tests/unit/test_task.py
- [X] T011 [P] [US1] Unit test for TaskService add_task method in tests/unit/test_task_service.py

### Implementation for User Story 1

- [X] T012 [P] [US1] Add Task model methods: __init__, validation for content (not empty)
- [X] T013 [US1] Implement TaskService.add_task method with validation
- [X] T014 [US1] Add input handling for task creation in todo_app/cli/input_handler.py
- [X] T015 [US1] Implement add task functionality in menu system (option 1)
- [X] T016 [US1] Add error handling for empty task content
- [X] T017 [US1] Add success feedback when task is added

**Checkpoint**: At this point, User Story 1 should be fully functional and testable independently

---

## Phase 4: User Story 2 - View and Manage Task Lists (Priority: P1)

**Goal**: Users can view their list of tasks and manage their state (complete/incomplete)

**Independent Test**: User can see all their tasks in a clear list format, mark tasks as complete/incomplete, and see visual feedback

### Tests for User Story 2 (OPTIONAL - only if tests requested) ⚠️

- [X] T018 [P] [US2] Unit test for Task completion methods in tests/unit/test_task.py
- [X] T019 [P] [US2] Unit test for TaskService get_all_tasks and mark_task methods in tests/unit/test_task_service.py

### Implementation for User Story 2

- [X] T020 [P] [US2] Add Task model methods: mark_complete, mark_incomplete
- [X] T021 [US2] Implement TaskService.get_all_tasks method
- [X] T022 [US2] Implement TaskService.mark_task_complete and mark_task_incomplete methods
- [X] T023 [US2] Add display formatting for tasks in menu system
- [X] T024 [US2] Implement list tasks functionality in menu system (option 2)
- [X] T025 [US2] Implement mark task complete/incomplete functionality in menu system (option 3)
- [X] T026 [US2] Add visual feedback for task completion status (e.g., [X] for completed)

**Checkpoint**: At this point, User Stories 1 AND 2 should both work independently

---

## Phase 5: User Story 3 - Delete Tasks (Priority: P2)

**Goal**: Users can remove tasks they no longer need with appropriate confirmation

**Independent Test**: User can delete tasks from their list with appropriate confirmation to prevent accidental deletion

### Tests for User Story 3 (OPTIONAL - only if tests requested) ⚠️

- [X] T027 [P] [US3] Unit test for TaskService delete_task method in tests/unit/test_task_service.py

### Implementation for User Story 3

- [X] T028 [US3] Implement TaskService.delete_task method
- [X] T029 [US3] Add delete confirmation functionality in menu system
- [X] T030 [US3] Implement delete task functionality in menu system (option 4)
- [X] T031 [US3] Add success/error feedback for deletion

**Checkpoint**: User Stories 1, 2, and 3 should all work independently

---

## Phase 6: User Story 4 - Handle Empty States (Priority: P2)

**Goal**: When users have no tasks, the app provides helpful guidance instead of showing a blank screen

**Independent Test**: When no tasks exist, user sees a helpful message and clear call-to-action to add their first task

### Tests for User Story 4 (OPTIONAL - only if tests requested) ⚠️

- [X] T032 [P] [US4] Unit test for empty state handling in tests/unit/test_task_service.py

### Implementation for User Story 4

- [X] T033 [US4] Update task display to show empty state message when no tasks exist
- [X] T034 [US4] Add appropriate empty state message in menu system
- [X] T035 [US4] Ensure consistent empty state handling across all display functions

**Checkpoint**: All basic user stories (1-4) should work independently

---

## Phase 7: Enhanced Task Management (Priority: P2)

**Goal**: Add priority levels and due dates to tasks

**Independent Test**: User can set and view priority levels and due dates for tasks

### Tests for Enhanced Task Management (OPTIONAL - only if tests requested) ⚠️

- [X] T036 [P] [US5] Unit test for Task priority and due date methods in tests/unit/test_task.py

### Implementation for Enhanced Task Management

- [X] T037 [P] [US5] Update Task model to include priority property and validation
- [X] T038 [P] [US5] Update Task model to include due_date property and validation
- [X] T039 [US5] Add Task model methods: update_priority, update_due_date
- [X] T040 [US5] Update TaskService to support priority and due date operations
- [X] T041 [US5] Add functionality to set priority when creating tasks
- [X] T042 [US5] Add functionality to edit priority and due date of existing tasks
- [X] T043 [US5] Update task display to show priority and due date information
- [X] T044 [US5] Add Task model method: is_overdue() to check if task is past due date
- [X] T045 [US5] Add Task model method: is_due_soon() to check if task is due soon

**Checkpoint**: Enhanced task features should work independently

---

## Phase 8: Task Filtering and Sorting (Priority: P3)

**Goal**: Users can filter and sort tasks by various criteria

**Independent Test**: User can apply filters and sorting to view tasks in different ways

### Tests for Filtering and Sorting (OPTIONAL - only if tests requested) ⚠️

- [X] T046 [P] [US6] Unit test for TaskService filter and sort methods in tests/unit/test_task_service.py

### Implementation for Filtering and Sorting

- [X] T047 [US6] Implement TaskService.filter_tasks method
- [X] T048 [US6] Implement TaskService.sort_tasks method
- [X] T049 [US6] Add filter functionality to menu system (option 5)
- [X] T050 [US6] Add sort functionality to menu system (option 6)
- [X] T051 [US6] Add filter options by completion status, priority, due date
- [X] T052 [US6] Add sort options by creation date, due date, priority
- [X] T053 [US6] Add filter options by tags

**Checkpoint**: Filtering and sorting should work independently

---

## Phase 9: Task Editing (Priority: P3)

**Goal**: Users can edit existing task content, priority, and due date

**Independent Test**: User can modify existing task properties through the interface

### Tests for Task Editing (OPTIONAL - only if tests requested) ⚠️

- [X] T054 [P] [US7] Unit test for TaskService update_task method in tests/unit/test_task_service.py

### Implementation for Task Editing

- [X] T055 [US7] Implement TaskService.update_task method
- [X] T056 [US7] Add edit task functionality to menu system (option 7)
- [X] T057 [US7] Add input validation for task updates
- [X] T058 [US7] Update task display to show edit options

**Checkpoint**: Task editing should work independently

---

## Phase 10: Tags Support (Priority: P4)

**Goal**: Users can add and manage tags for tasks

**Independent Test**: User can add, remove, and filter tasks by tags

### Tests for Tags Support (OPTIONAL - only if tests requested) ⚠️

- [X] T059 [P] [US8] Unit test for Task tag methods in tests/unit/test_task.py

### Implementation for Tags Support

- [X] T060 [P] [US8] Update Task model to include tags property and methods (add_tag, remove_tag)
- [X] T061 [US8] Update TaskService to support tag operations
- [X] T062 [US8] Add tag functionality to task creation and editing
- [X] T063 [US8] Add tag filtering capability
- [X] T064 [US8] Add tag display in task listings

**Checkpoint**: Tags support should work independently

---

## Phase 11: Recurring Task Logic (Priority: P4)

**Goal**: Users can create recurring tasks that repeat on a schedule

**Independent Test**: User can create recurring tasks with patterns and end conditions

### Tests for Recurring Task Logic (OPTIONAL - only if tests requested) ⚠️

- [X] T065 [P] [US9] Unit test for Task recurring methods in tests/unit/test_task.py

### Implementation for Recurring Task Logic

- [X] T066 [P] [US9] Update Task model to include recurring properties (is_recurring, recurrence_pattern, recurrence_end)
- [X] T067 [US9] Add Task model method: generate_next_occurrence()
- [X] T068 [US9] Update TaskService to support recurring task operations
- [X] T069 [US9] Implement TaskService.get_recurring_tasks() method
- [X] T070 [US9] Implement TaskService.generate_recurring_occurrences() method
- [X] T071 [US9] Add recurring task creation functionality to menu system
- [X] T072 [US9] Add recurring task management options to menu system

**Checkpoint**: Recurring task logic should work independently

---

## Phase 12: Robust Input Validation (Priority: P2)

**Goal**: Application gracefully handles invalid user input with friendly error messages

**Independent Test**: Application handles invalid input without crashing and provides helpful feedback

### Tests for Input Validation (OPTIONAL - only if tests requested) ⚠️

- [X] T073 [P] [US10] Unit test for input validation utilities in tests/unit/test_validators.py

### Implementation for Input Validation

- [X] T074 [P] [US10] Enhance input validation utilities in todo_app/utils/validators.py
- [X] T075 [US10] Add validation for extremely long task text
- [X] T076 [US10] Add validation for special characters and emojis in task text
- [X] T077 [US10] Add validation for date formats in due dates
- [X] T078 [US10] Add validation for priority values
- [X] T079 [US10] Add validation for recurrence patterns
- [X] T080 [US10] Add comprehensive error handling throughout the application

**Checkpoint**: Input validation should work across all features

---

## Phase N: Polish & Cross-Cutting Concerns

**Purpose**: Improvements that affect multiple user stories

- [X] T081 [P] Documentation updates in README.md and docstrings
- [X] T082 Code cleanup and refactoring for readability
- [X] T083 [P] Additional unit tests in tests/unit/
- [X] T084 Integration tests for CLI flows in tests/integration/
- [X] T085 Run quickstart.md validation
- [X] T086 Final code review and constitution compliance check

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies - can start immediately
- **Foundational (Phase 2)**: Depends on Setup completion - BLOCKS all user stories
- **User Stories (Phase 3+)**: All depend on Foundational phase completion
  - User stories can then proceed in parallel (if staffed)
  - Or sequentially in priority order (P1 → P2 → P3)
- **Polish (Final Phase)**: Depends on all desired user stories being complete

### User Story Dependencies

- **User Story 1 (P1)**: Can start after Foundational (Phase 2) - No dependencies on other stories
- **User Story 2 (P1)**: Can start after Foundational (Phase 2) - May integrate with US1 but should be independently testable
- **User Story 3 (P2)**: Can start after Foundational (Phase 2) - May integrate with US1/US2 but should be independently testable
- **User Story 4 (P2)**: Can start after Foundational (Phase 2) - May integrate with US1/US2/US3 but should be independently testable

### Within Each User Story

- Tests (if included) MUST be written and FAIL before implementation
- Models before services
- Services before menu/cli components
- Core implementation before integration
- Story complete before moving to next priority

### Parallel Opportunities

- All Setup tasks marked [P] can run in parallel
- All Foundational tasks marked [P] can run in parallel (within Phase 2)
- Once Foundational phase completes, all user stories can start in parallel (if team capacity allows)
- All tests for a user story marked [P] can run in parallel
- Models within a story marked [P] can run in parallel
- Different user stories can be worked on in parallel by different team members

---

## Implementation Strategy

### MVP First (User Stories 1 & 2 Only)

1. Complete Phase 1: Setup
2. Complete Phase 2: Foundational (CRITICAL - blocks all stories)
3. Complete Phase 3: User Story 1 (Add Tasks)
4. Complete Phase 4: User Story 2 (View and Manage Tasks)
5. **STOP and VALIDATE**: Test User Stories 1 & 2 together
6. Deploy/demo if ready

### Incremental Delivery

1. Complete Setup + Foundational → Foundation ready
2. Add User Story 1 → Test independently → Deploy/Demo (MVP!)
3. Add User Story 2 → Test independently → Deploy/Demo
4. Add User Story 3 → Test independently → Deploy/Demo
5. Add User Story 4 → Test independently → Deploy/Demo
6. Add Enhanced features → Test independently → Deploy/Demo
7. Add filtering/sorting → Test independently → Deploy/Demo
8. Add editing → Test independently → Deploy/Demo
9. Add tags → Test independently → Deploy/Demo
10. Add recurring tasks → Test independently → Deploy/Demo
11. Add input validation → Test independently → Deploy/Demo
12. Each story adds value without breaking previous stories

### Parallel Team Strategy

With multiple developers:

1. Team completes Setup + Foundational together
2. Once Foundational is done:
   - Developer A: User Story 1
   - Developer B: User Story 2
   - Developer C: User Story 3
   - Developer D: User Story 4
3. Stories complete and integrate independently

---

## Notes

- [P] tasks = different files, no dependencies
- [Story] label maps task to specific user story for traceability
- Each user story should be independently completable and testable
- Verify tests fail before implementing
- Commit after each task or logical group
- Stop at any checkpoint to validate story independently
- Avoid: vague tasks, same file conflicts, cross-story dependencies that break independence