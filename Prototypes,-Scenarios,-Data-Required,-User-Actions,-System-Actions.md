# Prototype
<img width="813" alt="Screen Shot 2023-01-11 at 3 40 09 PM" src="https://user-images.githubusercontent.com/86238390/211913110-1a276086-af6e-4e76-aa7c-6ac6fa5ecd4a.png">

  ## Links
  ### Scenarios
  * The user clicks on a link and is taken to the correct website
  * The user clicks on a link and it taken to the wrong website
  * The user clicks the link but it doesn't take the user anywhere
  
  ### Data Required
  * None
  
  ### Actions user can perform in the UI 
  * The user can click on a link 
  
  ### Actions/Reactions the system may perform in response to user action
  * None
  ----------------------------------------------------------------------------
  ## Tools
  ### Scenarios
  * The user can access and use the tools in the way they were intended
  * The user cannot use the tools in the way they were intended

  ### Data Required
  * Import repositories from my personal github
  
  ### Actions user can perform in the UI 
  * The user will be able to use the tools 
  
  ### Actions/Reactions the system may perform in response to user action
  * None
  ----------------------------------------------------------------------------
  ## Reviews (unfinished)
  ### Scenarios
  * The user enters in their name, company, choose a star and leave a comment
  * The user completes a review and their review isn't displayed
  * The user receives an error when they try to submit their review
  * The user receives an error when trying to enter one of the required inputs

  ### Data Required
  * None
  
  ### Actions user can perform in the UI 
  * Can enter information in text boxes
  * Can click on a star out of the 5 stars
  
  ### Actions/Reactions the system may perform in response to user action
  * The system will save the entered information
  * The system will display the entered information on the website for anyone to see
  ----------------------------------------------------------------------------
  ## Timer
  ### Scenarios
  * The user wants to enter numbers into the hours and minutes text fields
  * The user wants to start the timer
  * The user wants to reset the timer
  * The user wants pause the timer
  * The user leaves the hour text field blank but not the minutes (and vice versa)
  * The user tries to start the timer without entering any numbers into the text fields
  * The user enters a letter instead of a number in the text field

 ### Data Required 
 * Hours and minutes user has inputted in the text fields
 
 ### Actions user can perform in the UI
 * The user can enter number in text field boxes
 * The user can click on the button to start the timer
 * The user can click on the button to stop the timer
 * The user can click on the button to pause the timer
  
  ![timer countdown logic](https://github.com/NatalieHarrison/harrison_site/assets/86238390/07d19488-4e83-4669-8203-2bec2a03632e)
 * Logic can be simplified
 * Using code from: https://medium.com/bb-tutorials-and-thoughts/how-to-create-a-countdown-timer-in-react-app-typescript-version-5617abfe44f3
   * Changed the tick function to work better and make logic more understandable.
  ----------------------------------------------------------------------------
## To-Do List
### Scenarios
* Users enters text to text field and adds this to the list
* User enters a blank text field to the list
* User removes an item from the list
* User accidentally removes an item from the list
* User accesses past items 
* User adds sub items to main item 
* User adds note to the item for more context

### Data required 
* Text from text-field that user enters

### Actions user can perform in the UI
* Add item
* Remove item
* Edit item
* Look at completed tasks from the day
* Move item from completed to uncompleted 

### Actions/Reactions the system may perform in response to user action
* The system will move the item to the correct box of completed or uncompleted
* The system will display the item once added 