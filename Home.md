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

# Guide for Project Bob - Part 1
Project Bob is a set of three lectures which result in building a simple application.  

- Bob 1 - Working with TextFields and Image Pickers to collect data for a person
- Bob 2 - Adding person data to a custom Table View, editing it and managing the Table View
- Bob 3 - Persisting the data using Core Data.

For each lecture there is an associated PDF of the Keynote slide presentation that is used for the lecture.   The PDF files can be downloaded directly from this REPO.

If you plan to attend the lecture or want to step through it on your own, you should read the following instructions.

## Bob 1 
### To Start

- Download a copy of the **Project Bob** code from the **Bob-1S  Branch**
- Download a copy of **Bob.pdf**  - this is the slide deck for the lecture.

Your Main.Storyboard should look like this:

![image](https://cloud.githubusercontent.com/assets/7109433/23766157/84777e08-04b8-11e7-9614-17423247e80d.png)

If you try and RUN this code you will get this error:
![image](https://cloud.githubusercontent.com/assets/7109433/23766426/99fa9c8c-04b9-11e7-8327-fbc40709e815.png)

## This is INTENTIONAL.    
Note that all of the code lines that we want to add during the lecture are already in the file you downloaded, but they are commented out.   Code will be added as we go through each slide of the lecture by uncommenting (activating) the code which is relevant.   Doing it this way will keep the lecture and code correct and synched up.

## MemberViewController
The only code active when we start in the View Controller file is:
![image](https://cloud.githubusercontent.com/assets/7109433/23766802/17ad2536-04bb-11e7-8725-d2e1ad94dfb3.png)

Note that there are several lines commented out with /*.....*/.    
We can suppress this very simply by:

- [ ] Add  /  to the leading  marker  /*  an addition /  so that it reads:  //*
Add // to the trailing marker */  an additional // so that it reads:  //*/

You should now have enabled three lines of code and your app should run without an error.
![image](https://cloud.githubusercontent.com/assets/7109433/23767059/04fa7a3c-04bc-11e7-8fbd-14fbef6ee2b5.png)

As we proceed with the lecture, we will enable (and sometimes disable) various lines of code, but at the end of this process you will have a working copy of Bob-1.



Bob-2 is under  construction.

If you have questions please feel free to contact me on [https://swiftcodersla.slack.com/messages/@emil535/](url)




Future additional branches will be documented here.
