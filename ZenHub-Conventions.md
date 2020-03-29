# Creating Zenhub Cards


## Feature (FT-#)
Issues corresponding to the project's user stories should already be created with the name, description, labels, etc.

Please add the following
* Please connect UI mockups to your issue so that we know the corresponding UI display
* Please ensure there is acceptance criteria are in the comment as a text
* Add checkboxes for criteria needed to pass the issue
* Check the checkboxes as you code and as the criteria is fulfilled
* Please do not create a pull request till your acceptance criteria has been fulfilled
* Link to the pull request (Can be done from the pull request itself, or from the issue)



Please ensure your feature card is in the proper pipeline  (i.e. icebox or in progress or complete, etc.)
* Please move your feature card once it’s in a different pipeline (i.e To do -> In progress)

## Bugs/Defects (DEF ISSUES)
You should create a DEF issue once a bug in your feature has been found. 

1. Add the name of the defect to the deliverable section “Defect Tracking and Report” as DEF-#
2. Create a new Issue as “DEF-#-Name of feature” on Zenhub
* Select the “Bug Report Template”
* Fill out the fields of the template
* Add the “Bug” Label to the issue    
* Assign someone if applicable.      
* Set the Issue’s Milestone to the current one      
* Put an Estimate for resolution       
* Label the issue with the epic it falls under, if applicable       
* Click on “Submit New Issue”     
* Link other issues if applicable

3. Add the description to the defect in the deliverable
* Copy the template you created for your DEF issue.
* Please make sure you’ve included: **Defect ID, description, which sprint it was discovered in, which sprint it was resolved in, status, steps for replication**

## Development (DEV ISSUES)
You should create a DEV issue once you realize there can be a potential enhancement to your feature or you must refactor/optimize your feature. 
1. Reflect this issue in the Deliverable
* Add the name of the Developer story to the deliverable section “Backlog” with ID “DEV-#”
* Assign an epic to it
* Give a description to this issue in this format "As a developer, I want to…"
* Assign a USP (user story priority) and an estimate
2. Reflect this issue on Zenhub
  * Create a new Issue on Zenhub as “DEV-#-Name”
  * Add a description to what needs to be done with checkboxes placed next to it so we may track progress
  * Assign people to it, if applicable. 
  * Assign the priority label
  * Assign the current sprint
  * Assign the estimate number of points
  * Assign the epic label if applicable
  * Place the link to the connected issues as a comment. Github will link the issue as a hyperlink.
  * Assign one of the two labels: “enhancement” or “refactoring”
    * The refactoring label denotes issues that require optimization or refactoring of poor quality code. (“I’ll make my code good”)
    * The enhancement label denotes little enhancements that can be added to good quality code. (I”ll make my code better”)

