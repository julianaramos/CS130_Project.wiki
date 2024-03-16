# Home Page
When you load the app for the first time, you will always start at the Home page.  
![Home Page](https://github.com/julianaramos/CS130_Project/blob/main/wiki_images/How-to-Use-UML-Lab/Home_Page.png)  

## Navigation Bar

The top part of the page is called the navigation bar (navbar). It is visible on every page of the app.  
![Navigation Bar](https://github.com/julianaramos/CS130_Project/blob/main/wiki_images/How-to-Use-UML-Lab/Navigation_Bar.png)  
On the left side you can see the UML Lab logo. Clicking it will always return you to the Home page.  
On the right side you can see options to [sign up or log in](https://github.com/julianaramos/CS130_Project/wiki/Signup-and-Logging-In). Clicking these will take you to their respective pages.

## Diagram Gallery

At the very bottom of the page is a gallery where you can see UML diagrams made by others.  
![Gallery](https://github.com/julianaramos/CS130_Project/blob/main/wiki_images/How-to-Use-UML-Lab/Gallery.png)  
Clicking on any of the diagrams in the gallery will take you to the [Query page](https://github.com/julianaramos/CS130_Project/wiki/How-to-Use-UML-Lab#query-page), where a copy of the diagram will be loaded for you to play around with. If you are signed in, you can save this copy to your account.

## Filter Bar

Right above the gallery is the filter bar.  
![Filter Closed](https://github.com/julianaramos/CS130_Project/blob/main/wiki_images/How-to-Use-UML-Lab/Filter_Closed.png)   

Clicking on it will open it up, revealing some filter options. 
![Filter Opened](https://github.com/julianaramos/CS130_Project/blob/main/wiki_images/How-to-Use-UML-Lab/Filter_Opened.png)  

You can select which types of UML diagrams you want to see in the gallery, and click "Apply" for it to take effect.  
![Filter Used](https://github.com/julianaramos/CS130_Project/blob/main/wiki_images/How-to-Use-UML-Lab/Filter_Used.png)  

You can also search diagrams by name.  
![Diagram Search](https://github.com/julianaramos/CS130_Project/blob/main/wiki_images/How-to-Use-UML-Lab/Search_Bar_Utilized.png)  
Clicking "Reset" will recheck any unchecked boxes and clear the search bar.  

## Idea Bar

Now we can head up to the idea bar.  
Here you can enter an idea for a UML diagram you would like to create.
![Populated Idea Bar](https://github.com/julianaramos/CS130_Project/blob/main/wiki_images/How-to-Use-UML-Lab/Idea_Bar.png)  
Hitting enter after entering an idea will take you to the [Query page](https://github.com/julianaramos/CS130_Project/wiki/How-to-Use-UML-Lab#query-page), where the idea will be used to generate UML code and an associated diagram.

# Query Page
The query page is where UML diagram creation and visualization happens.  
![Query Page](https://github.com/julianaramos/CS130_Project/blob/main/wiki_images/Query/Query_Page.png)  

## Navigation Bar
This page features its own nav bar.  
![Query Page Navigation Bar](https://github.com/julianaramos/CS130_Project/blob/main/wiki_images/Query/Navigation_Bar.png)  

You can set the name of the UML diagram by clicking and entering text in the name box.  
![Name Box](https://github.com/julianaramos/CS130_Project/blob/main/wiki_images/Query/Name.png)  

Clicking the description box will allow you to set the description of the diagram.  
![Description Box](https://github.com/julianaramos/CS130_Project/blob/main/wiki_images/Query/Description.png)  

To the right of that, you can select wither public or private as the diagram's privacy setting.  
![Privacy Box](https://github.com/julianaramos/CS130_Project/blob/main/wiki_images/Query/Privacy.png)  
If the diagram is set to public, it will be visible to others on the app. Otherwise it will only be visible to you on your [dashboard](https://github.com/julianaramos/CS130_Project/wiki/How-to-Use-UML-Lab#user-dashboard).  

Finally, you can save your diagram by clicking save.  
![Save Box](https://github.com/julianaramos/CS130_Project/blob/main/wiki_images/Query/Save.png)  

## Prompts
At the bottom of the page, you can leverage AI to generate diagrams by entering a prompt.  
![Prompt](https://github.com/julianaramos/CS130_Project/blob/main/wiki_images/Query/Prompt.png)  

After hitting submit, the left side of the screen will load with the generated UML code in PlantUML syntax.  
![Generated](https://github.com/julianaramos/CS130_Project/blob/main/wiki_images/Query/Generated.png)  
The right side of the screen will load with the visualization of the generated diagram from the PlantUML server.  

## Altering Code
You can edit the code manually on the left. Any invalid syntax will yield an error on the right diagram.  
![Invalid Code](https://github.com/julianaramos/CS130_Project/blob/main/wiki_images/Query/Invalid.png)  

You can also leverage AI to modify already existing code by entering a prompt while there is code on the left.  
![Modify Before](https://github.com/julianaramos/CS130_Project/blob/main/wiki_images/Query/Modify_Before.png)  

Hitting submit will yield the new code.  
![Modify After](https://github.com/julianaramos/CS130_Project/blob/main/wiki_images/Query/Modify_After.png)  

## Queries
Back to the bottom of the screen, if you switch the mode to query, you can ask AI questions about the code.  
![Query](https://github.com/julianaramos/CS130_Project/blob/main/wiki_images/Query/Query.png)  

The response of the AI will be visible on the left side of the screen with the code.  
![Query Response](https://github.com/julianaramos/CS130_Project/blob/main/wiki_images/Query/Query_Response.png)  

# User Dashboard
The dashboard is where our users can manage all of the UML diagrams they have created.
![Dashboard](https://github.com/julianaramos/CS130_Project/blob/main/wiki_images/Dashboard/Dashboard.png) 

## User Generations
The bottom part contains all of the UML diagrams a user has made. Each card holds the name of the diagram, the description, its image, and the associated actions a user can perform on it. If a user has saved their diagram without an associated image (such as if the UML code is invalid), a placeholder image is instead shown.
![User Generations](https://github.com/julianaramos/CS130_Project/blob/main/wiki_images/Dashboard/User-Generations.png) 

Clicking on the edit button of a diagram will bring the user to the [Query page](https://github.com/julianaramos/CS130_Project/wiki/How-to-Use-UML-Lab#query-page) with the associated code and image loaded in so that the user can edit their design.

Clicking on the download button will download a textfile of the UML code.
![Download](https://github.com/julianaramos/CS130_Project/blob/main/wiki_images/Dashboard/Downloaded.png)  
![Textfile](https://github.com/julianaramos/CS130_Project/blob/main/wiki_images/Dashboard/Textfile.png)  

Clicking on the delete button will permanently delete the user's UML diagram, additionally removing it from the diagram gallery of the [Home page](https://github.com/julianaramos/CS130_Project/wiki/How-to-Use-UML-Lab#home-page) if the diagram was public.

## Create Button
The top part of the page contains a create button. Clicking this button brings the user to the [Query page](https://github.com/julianaramos/CS130_Project/wiki/How-to-Use-UML-Lab#query-page) with a blank canvas to create a UML diagram from scratch.

![Create-Button](https://github.com/julianaramos/CS130_Project/blob/main/wiki_images/Dashboard/Create-Button.png) 





