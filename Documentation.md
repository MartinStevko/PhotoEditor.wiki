Below you can find programmers documentation.

# Responsibilities

## Image tasks

Image task is a general class for storing all types of image tasks. Has image modification parameter to determine which task type it is and process method to process image. 

All other image tasks are implementations of particular tasks.

## Restore point

Structure implemented as class which remembers previous state of image set to let user revert his changes.

## Queue

Simple queue data structure with customized methods for easier storing of restore points.

## Task control

Is responsible for task ordering and processing image tasks in the right time in parallel thread. Also handles restore points to let user use undo and redo buttons. 

## Engine

Implements algorithms responsible for image processing and stores images. Engine output is show directly in main form.

## Logger

Entry point to the log file. Also formats log messages to unified format.

## Main form

Class `MainForm` is responsible for whole user interface. Scales app and works as main entry point to other classes. Uses task control for obtaining processes and engine for generating output. Also uses logger for logging everything important to the log file.

## Pipeline

Is a class which remembers image tasks and its processors without executing processors. Before execution combine inputs and outputs of processors for obtaining better processing performance. 

## LUT handler

Static class responsible for LUT file handling - export, apply and list known LUT files. Export method uses pipeline for color recalculation and apply method uses engine.

# Application flow

1. User perform an action in the UI.
2. Main form event is raised.
3. If action does not change image or changes image to the previous state, action is performed directly in the responsible method.
4. Otherwise particular image task is created.
    1. Image task is added to the task control.
    2. When all previous tasks were executed, application creates new restore point and task processing starts by calling responsible engine function. 
    3. When task is completed, task control forces image set redraw in the main form.
    4. New output is shown to user.
