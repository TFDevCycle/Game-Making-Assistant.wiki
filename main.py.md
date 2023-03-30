# main

## imports

import tkinter as tk

## Program

Represents a program that can be launched from the application.

Attributes:
    name (str): The name of the program.
    category (str): The category the program belongs to.
    path (str): The path to the program executable.

## ProgramFrame

A GUI frame that displays a list of available programs and allows the user to launch them.

Attributes:
    master (Tk): The parent widget for the frame.
    programs (List[Program]): A list of available programs.
    category_var (StringVar): The currently selected category.
    category_option_menu (OptionMenu): The drop-down menu for selecting the category.
    program_listbox (Listbox): The listbox displaying the available programs.
    selected_program (Program): The currently selected program.
