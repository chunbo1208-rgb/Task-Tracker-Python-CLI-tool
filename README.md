# Introduction
This is a Python CLI tool, which used to track your tasks.
# Main functions
## Manage your tasks 
Item categories: taskList, task
For every task:
    name
    deadline
    tags
    list
    description: editor used
    prioritize
**State**: Waiting, Running, Finished
    Waiting: Setting up but not start (White)
    Running: you are working for this stuff (Orange)
    Closing: you are close to the (Red)
    Finishing: Every time use ls to show a list, this will be hidden (Green)
**Command**
    add_task: add a task in tha list
    add_list
    update_task: shows an editor (vim or nvim in CLI) which contains all about a task
    search: search by a tag or list or task name (or just a simple words) 
    ls [list name] : shows all tasks in the list in the order of prioritize

# Things to mind
1. Add id for lists or tasks in json (if someone wants to rename a list then all the links will explode)
