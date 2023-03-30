# App04: Social Network - Inheritance
## Description
This application is the first version of a system that will allow users to post messages and photos that other users can view and like. (Any similarities to Facebook is purely coincidental!).  This App is based on the BlueJ book chapter 8 in version 5, there is no video of that chapter.  In BlueJ version 6 it is discussed in chapters 10 and 11.  

[There is a video to guide you through the code refactoring.](https://youtu.be/5zQTaEsYHoE)     
Please read the BlueJ book for a deeper understanding of the concepts covered.
## Web Only Version
If you wish to create a Web version of this app using ASP.NET Core then YOU MUST WATCH      
[Video: Implement App04 with Inheritance and ASP.NET MVC with EF Core](https://youtu.be/FfzFPZVCY8E) and  a second video in Week 8 Pre-Lesson Videos.

You can if you wish create a web only version (NO CONSOLE APP) which would also count as your extension of the requirements worth around 15% of the marks.  The **Post**, **PhotoPost** and  **MessagePost** classes would form the **Model**, the **Controllers** and **Views** would form the NetworkApp and the **NewsPost** classes. 

[2022 Example of Partial Refactor](https://github.com/BNU-CO453/ConsoleAppAnswer)    
[Friday 24/03 2023 Example Refactor](https://github.com/BNU-CO453/FridayApps/tree/13Clock)    


You must add any images to an **images** folder (the hmtl naming convention folder names start with lower case letters) inside of the wwwroot folder.  There is no need to add code for users to upload image files.  Although that is an extension that would be needed for a full featured application.
## Basic Features
The application must be re-factored to use inheritance in order to avoid unecessary code duplication as shown in the class diagram.

The user can:-
1. Add a message Post to the list of posts.
2. Add a photo or image Post to the list of posts.
3. Display all the posts with likes
4. Use inheritance for all posts
## Advanced Features
5. Display all the posts of a particular author
6. Remove a particular post.
7. Add comments to a particular post.
8. Like and unlike a particular post.
## Outstanding Features
9. Web Version or Web Front End
10. Save posts in a database
## Design
### UML: Use Case Diagram 
*to be inserted by the student*
### UML: Class Diagram
*to be replaced by the student*
![Class Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App04%20Inheritance.jpg)
## Testing

![App04-1](https://github.com/MeEntity/Applications-Programming/blob/master/Images/App04P1.png)

![App04-2](https://github.com/MeEntity/Applications-Programming/blob/master/Images/App04P2.png)

![App04-3](https://github.com/MeEntity/Applications-Programming/blob/master/Images/App04P3.png)

![App04-4](https://github.com/MeEntity/Applications-Programming/blob/master/Images/App04P4.png)

![App04-5](https://github.com/MeEntity/Applications-Programming/blob/master/Images/App04P5.png)

![App04-6](https://github.com/MeEntity/Applications-Programming/blob/master/Images/App04P6.png)

![App04-7](https://github.com/MeEntity/Applications-Programming/blob/master/Images/App04P7.png)

![App04-8](https://github.com/MeEntity/Applications-Programming/blob/master/Images/App04P8.png)

![App04-9](https://github.com/MeEntity/Applications-Programming/blob/master/Images/App04P9.png)

## Testing for id invalid

![App04-T1](https://github.com/MeEntity/Applications-Programming/blob/master/Images/App04T1.png)

![App04-T2](https://github.com/MeEntity/Applications-Programming/blob/master/Images/App04T2.png)

![App04-T3](https://github.com/MeEntity/Applications-Programming/blob/master/Images/App04T3.png)

![App04-T4](https://github.com/MeEntity/Applications-Programming/blob/master/Images/App04T4.png)

![App04-T5](https://github.com/MeEntity/Applications-Programming/blob/master/Images/App04T5.png)

### Black Box Testing
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Adding message post | name = "name", message = "message" | Add new post and display it | Added new post and displayed it | Works correctly |
| 02 | Adding photo post | name = "name", filename = "filename", caption = "caption" | Add new post and display it | Added new post and displayed it | Works correctly |
| 03 | Remove a post | id = 1 | Remove post with id = 1 | Removed post with id = 1 | Works correctly |
| 04 | Display all posts | --- | Display all posts | Displayed all posts | Works correctly |
| 05 | Adding a comment | id = 1, comment = "comment" | Add new comment to post with id = 1 | Added new comment | Works correctly |
| 06 | Like a post | id = 1 | Like post with id = 1 | Added 1 like to post with id = 1 | Works correctly |
| 07 | Unlike a post | id = 1 | Unlike post with id = 1 | Removed 1 like to post with id = 1 | Works correctly |
| 08 | Display by author | name = "name" | Display all posts with the author "name" | Displayed all posts with the author "name" | Works correctly |
| 09 | Quit | --- | Exit out of App04 | Exited out of App04 | Works correctly |

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Limitation - My knowledge of C#
2. Extension - Save posts in a database
3. Improvement - Add graphics
4. Extension - Make a web app
5. Extension - Make a mobile phone app
