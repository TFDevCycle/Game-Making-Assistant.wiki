# Todo

## imports

import json

## App

A class representing the main application window.

Attributes:
    master (tkinter.Tk): The root window of the application.
    listbox (tkinter.Listbox): A listbox widget displaying the TODO list.
    todo_list (TodoList): A TodoList object containing the list of tasks.
    add_task_entry (tkinter.Entry): An entry widget for adding new tasks.
    add_task_button (tkinter.Button): A button widget for adding new tasks.
    remove_task_button (tkinter.Button): A button widget for removing selected tasks.
    complete_task_button (tkinter.Button): A button widget for marking selected tasks as complete.
    incomplete_task_button (tkinter.Button): A button widget for marking selected tasks as incomplete.
    save_button (tkinter.Button): A button widget for saving the TODO list to a file.
    load_button (tkinter.Button): A button widget for loading the TODO list from a file.

## Task

Represents a task in the todo list.

Attributes:
    description (str): The description of the task.
    completed (bool): The completion status of the task.

## TodoList

Represents a todo list.

Attributes:
    name (str): The name of the todo list.
    tasks (list): A list of tasks in the todo list.
    listbox (tk.Listbox): The Listbox widget displaying the tasks in the GUI.
