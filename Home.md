# Welcome to the Project-Bob wiki!
Project Bob is a series of three lectures which step through the creation of a simple application.  The intent is to provide a basic understanding of some of the key features that a beginner using Swift and Xcode is likely to need.
## Prerequisites
You should have some knowledge of the following:
* Beginner level understanding Xcode
* Beginner level understanding of Swift
* You should understand Constraints and how they work

## Keynote Slide Deck
A pdf version of the slide decks for each of the lectures is also available for download.

## What is in the code?
- **Master Branch** contains the current final version for the completed project Bob.  This consists of code for all three phases of this project, which cover various topics.

***

- **Bob-1S** is the branch that someone who is attending a Bob-1 lecture (i.e., first lecture of the series) should download.   It contains all of the code for a single UIViewController which is used to collect information for a member of a group.  The code however is commented out, so that as the lecture proceeds it can be enabled and various functions are activated.    

![](https://cloud.githubusercontent.com/assets/7109433/23766157/84777e08-04b8-11e7-9614-17423247e80d.png)

The **Bob-1** lecture is a deep dive into he use of the text field and keyboard.    
It also includes discussions of:
- various keyboard types
- removing the Keyboard from view (resign first responder) 
- using a Picker View to populate the textField from a set of choices
- using the Date Picker to populate a textField with a date
- animating the moving of textFields out of the way of the Keyboard
- using a tap gesture to resign first responder
- using notifications to detect when the Keyboard will hide
- using validation for special type of textFields (e.g., e-mail)
- using an ImagePicker control to select an image from the iPhone Photo Album

***

- **Bob-2** is the branch which is currently in development and will cover use of a Table View in which the Member View created in Bob-1 is used to both edit and create new members.   This branch will eventually be merged with the Master Branch and we will then create a Bob-2S branch (starting branch for a lecture for this phase of the project.

Future additional branches will be documented here.
