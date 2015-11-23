Development Log
===============

# 2015-11-23
- Working on creating an object to handle the button list. When the user checks a box it should create a button and link it to a slot. When button is pressed it's colour is changed to the current colour.
- Had trouble with getting slots to work from the Button List class so now writing a wrapper in the MainWindow class.

# 2015-10-27
Working on slots and signals

# 2015-10-21
- Work on button list

# 2015-10-12
- Working on Analysis page.

# 2015-10-11
- Worked on Analysis page. Had troubles with button background colours. Looking at stylesheets now

# 2015-09-07
- GUI

# 2015-09-06
- GUI

# 2015-09-02
- Work on GUI

# 2015-08-28
- Work on manually adding the check boxes to an array
- Finished adding Roles to GUI

# 2015-08-23
- Working on accessing the check boxes from the layout

# 2015-08-09
- Add Interests and Sub Interests to GUI

# 2015-08-06
- Continue adding interests to class and GUI
- Fixed bug where data not saved and load successfully

# 2015-08-05
- Continue adding interests to use class and fixing bugs.
- Discovered The LifeKeys were not being saved to file.
- The Check failed because the vars were not initialized and were trying
to access

# 2015-08-03
- Add interests to User class
- Bug where data is no longer loaded correctly, struggle to fix it

# 2015-08-02
- Work on GUI Load, Display and Save
- Add Function headers for GUI
- Finish Name and Surname
- Finish MBTI
- Finish Life keys

# 2015-08-01
- Working on GUI Loading and Saving
- Failed to compile static libraries on linux
- Will have to package the components with the USB

# 2015-07-12
- Commit GUI prototype
- Prototype integrates the load and save function. This is the most important part
of the application.
- Now working on recreating the original GUI and adding functionality and stubs
- Finished creating GUI front end. Analysis page will be done later with the coding.

# 2015-06-36
- Installed Qt 5.4.2
- Installed OpenGL libraries for Qt to work (Instructions on Qt wiki - Installing Qt for Ubuntu)
- started work on GUI prototype

# 2015-06-04
- Finish save and load functions
- Finish encode and decode functions
- Finish unit tests for save and load functions
- Upload proposed GUI changes images

# 2015-05-26
- Work on data encoding
- Some data load validation

# 2015-05-23
- Finish load and save functions
- Finish functions to test load and save functionality
- Moved User class to its own file
- Integrated headers into project

# 2015-05-22
- Issues

# 2015-05-21
- Work on Save and Load functions

# 2015-05-20
- Attempt to create GUI, did not get very far
- Attempted GUI with wxWidgets.
- Attempted to compile for windows. was successful until something broke and could not compile for windows again.
- Will reset IDE settings

# 2015-05-19
- Create the User Data class
- Docs

# 2015-05-18
- Add Class properties and functions to [Modules](modules).
- Create prototype showing how to add and remove strings from a vector. See [commit](https://github.com/egeldenhuys/prothesis/blob/21b4695f6dd5d32ef2f85f04799cbf38bce24bcb/prototypes/classes.cpp)

# 2015-05-17
- Add Issues
- Little documentation progress
- Classes and Objects prototypes
- Found it very difficult and frustrating jumping straight into prototypes
without a clear understanding of how the structure should look like.
 - TODO: Create the structure based on the GUI.
 - What information do we need to store in order to load the GUI to previous state? 

# 2015-05-16
- Upload [Original GUI](https://github.com/egeldenhuys/prothesis/wiki/Original-GUI)
- Release original application as [v0.0.0](https://github.com/egeldenhuys/prothesis/releases/tag/v0.0.0)

# 2015-05-15
- Create documentation stubs on wiki.
- Upload original GUI.
 - This will be used a reference for writing the back-end functions and data storage.
 - Using Windows Virtual Machine to run original application.