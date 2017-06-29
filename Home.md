# Welcome to the Project-Bob wiki!
Project Bob is a series of three lectures which step through the creation of a simple application.  The intent is to provide a basic understanding of some of the key features that a beginner using Swift and Xcode is likely to need.

Bob-1S-Instructions.pdf and is included when you clone the project.

## What is in the code?
- **Master Branch** contains the current version for the of project Bob.  This consists of code for all three phases of this project (as they are built).

* Bob 1 - Working with TextFields and Image Pickers to collect data for a person.   The completed version of this project is the starting point for Bob 2
* Bob 2 - Adding person data to a Table View, editing it and managing the Table View. We cover segues, custom cell, and uses of the Table View.
* Bob 3 - Persisting the data using Core Data.

***

## Instructions:  Project Bob
In order to participate actively in the DEMO you will need the following: 
1. **A MacBook with a copy of Xcode** installed.   
2. You should have some familiarity with **SWIFT 3.0** or later
3. You should have some familiarity with **Xcode 8.2** or later
4. YOU will get the most value if you **Download the Project Bob Branch** which pertains to the Demo.  
  * **_Bob-1S_** is the Branch in which we build Project Bob-1, UIView, textFields, Picker, etc. _(available)_
  * **_Bob-2S_** is the Branch in which we build Project Bob-2, TableViews, Custom Cells, etc._(available)_
  * **_Bob-3S_** is the Branch in which we build Project Bob-3, using Core Data to persist info _(not available)_
5. A PDF version of the slide decks for each of the lectures is also available for 
download here.  These provide a step by step guide to the build.   
  * For Project Bob-1 download this PDF [Project_Bob.pdf](stuff/Project_Bob-1.pdf)
  * For Project Bob-2 download this PDF
  * Project Bob-3 PDF (to be released) 
 
## YouTube Video of Lectures
**Project Bob-1** is also available on YouTube:  [ Project Bob-1](https://youtu.be/7dK1L1g1Ntw)
* Additional videos will be listed here as they are published.

***

# Project Bob-1 in Detail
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

# Project Bob-2 in Detail

- **Bob-2S** is the branch that someone who is attending a Bob-2 lecture (i.e., second lecture of the series) should download.   It contains all of the code discussed in **Project Bob-1** for a single UIViewController as well as code for the TableViewController we introduce in Project Bob-2, but the new code however is commented out, so that as the lecture proceeds it can be enabled and various functions are activated.  

The Bob-2 lecture is a deep dive into creating a TableView with Custom Cells which can create new listings using the UIView we developed in Bob-1 and can also edit existing entries using that same UIView.  We will cover the following topics:

**It also includes discussions of:**
* creating a file which contains the data model
* adding a second cylinder to a Picker
* setting up the MemberUIView to handle both New Members (add member) and Current Members (edit member)
* adding a TableViewController with a default Cell type
* configuring a TableView with sample data
* handling re-usable cells; dequeue a reusable cell
* adding a controller for a custom TableViewCell
* designing a custom TableViewCell; Outlets for a Custom Cell
* dequeue a custom Cell
* Navigation from the TableView;  add a new member
* adding Navigation Bar Buttons in UIView (to get back to TableView)
* solving a problem caused by a fixed response to the keyboard
* correct response to the appearance of a keyboard using keyboard dimenstions
* adding a Present Modal segue - to add a new Member
* preparing for a segue
* adding a Show segue - editing a current Member
* returning to the TableView with a Cancel
* enabling the Save button to insure valid data
* prepare for segue when saving data back to the Tableview
* unwind to TableView when you Save 
* implementing a Delete option in the TableView
* solving a Bug


***


# Quick Start (for Bob-1)
_If you understand how the terminal command language works you can just enter the following SIX  lines into the terminal.   
You can get more **Detailed Instructions** here:  [Bob-1S-Instructions.pdf](stuff/Bob-1S-Instructions.pdf)  ._

`cd documents`

`mkdir DemoBob`

`cd DemoBob`

`git clone -b Bob-1S https://github.com/emil535/Project-Bob.git Bob-1`

`cd Bob-1`

`ls`

This will create a folder in your Documents folder called DemoBob and will clone (copy) the Bob-1S branch into a sub folder called Bob-1, which we will use during the demo.   
You can **download a bash shell** of the above commands here:  [Bob-1.sh](stuff/Bob-1.sh)  Put the dowloaded bash shell file (text file) into a folder and from the terminal enter two lines:

   **chmod u+x Bob-1.sh**

   **./Bob-1.sh**

This will execute the shell and pretty much do what the line by line entry above does.

You can confirm that you have the correct by set up by looking at the file: *MemberViewController.swift*

which has the comment:  **//  This is a STARTING POINT for those following the lecture for Bob-1**


***


Download a copy of the **Project Bob** code from the **Bob-1S  Branch** (the above instructions will automatically load the right Branch of this project).


Your Main.Storyboard should look like this:

![image](https://cloud.githubusercontent.com/assets/7109433/23766157/84777e08-04b8-11e7-9614-17423247e80d.png)



## MemberViewController
Note that most of the code in this branch has been commented out with /\*...code ...\*/.  This is illustrated in the first few lines  in the image below:
![image](https://cloud.githubusercontent.com/assets/7109433/23766802/17ad2536-04bb-11e7-8725-d2e1ad94dfb3.png)
   
We can suppress this very simply by:

- [ ] Add  /  to the leading  marker  /\*  an addition /  so that it reads:  //\*
Add // to the trailing marker \*/  an additional // so that it reads:  //\*/

You should now have enabled three lines of code and your app should run without an error.
![image](https://cloud.githubusercontent.com/assets/7109433/23767059/04fa7a3c-04bc-11e7-8fbd-14fbef6ee2b5.png)

As we proceed with the lecture, we will enable (and sometimes disable) various lines of code, but at the end of this process you will have a working copy of Bob-1.

# Quick Start (for Bob-2)

Same as above by make the following changes.

`cd documents`

`mkdir DemoBob`

`cd DemoBob`

`git clone -b Bob-2S https://github.com/emil535/Project-Bob.git Bob-2`

`cd Bob-2`

`ls`
  
***


If you have questions please feel free to contact me on [https://swiftcodersla.slack.com/messages/@emil535/](url)

Future additional branches will be documented here.
``