# About HTML Editor

Object-Oriented Programming, Autumn 2017. A course in university to learn basic Java programming and how to use Swing components.

This is a Java program to build basic HTML websites with only pressing buttons and setting basic element attributes (color, fonts, position, etc). No knowledge of HTML is required to build your own website.

This program is aimed at people who do not know any HTML/CSS, and it is used to create basic, simple websites. 

---

# Currently

This project is currently a proof of concept. It has a lot of unfinished functionality, and it has a few major bugs. However, all of the core functionality exists and works, with a few exceptions. 

Dragging and dropping elements in the element tree is very, very, buggy. Creating, nesting and removing divs by dragging elements on top of each other proved to be extremely difficult, and proved to be buggy even after over two weeks of development time. This is a major area of improvement.

Creating new files and folders is currently not possible, purely because of time restrictions. It is not a huge thing to work in, but big issues arose with properly displaying and updating the UI to reflect the creation of new files and folders and sorting out config issues. 

Creating a new HTML element requests information from a Mongo database, which does not have all attributes for every single HTML element. What this means is that when creating a new HTML element that does not have the information in the database, it will display a message along the lines of "Element specific attributes were not found" in the Element Specific Attributes tab. This will still properly allow you to create the element, however it will most likely not be able to serve its full purpose as the element specific attributes are obviously extremely an important part of any html element. All "basic" HTML elements should be supported.

---

# Future

The goal is to be able to create and fully customize a webpage using only simple buttons and menus. Basic Javascript can be added to make the page dynamic, and all HTML elements will be properly supported with correct database entries.

***

# Issues

### 1. 1920x1080 and lower resolutions dialog locations and sizes
**The program was developed on a 2560x1440 display, and catching all 1920x1080 and lower resolution display issues is difficult.**<br>
There are some issues with dialogs being weird sizes and being created in weird locations, even though they should be getting created in screenWidth/2, screenHeight/2 and +- dialogWidth/2, dialogHeight/2. The issue only appears in resolutions of 1920x1080 and lower. 2560x1440 works as intended.

### 2. Element tree drag-and-drop

Currently majorly buggy, as creating and destroying divs is proving to be a very hard issue to work with.

### 3. Temp directory deletion

Currently around 15% of the time, temp directories are not deleted properly. All files inside the directories are deleted, but the directories themselves remain. Most of the time they delete themselves properly.

### 4. Deletion hook will delete the entire user's project directory

Due to the random nature of Java threading, calling for temp file deletion in the shutdown hook will occasionally delete the temp files before the program has saved the temp files to the user's project folder. This will result in the program deleting the user's project folder and then saving null into the user's project folder. 

**As a temporary fix, the shutdown hook has been disabled. As a result, about 15% of the time temp directories are not deleted. Temp files are always deleted, but the folders may remain.**

### 5. Editing \<head>

Currently not possible. Will be looked into later.

### 6. Editing the CSS rules of body

Currently not possible. Will be looked into later. 

### 7. MongoDB missing entries for some HTML elements

(╯°□°）╯︵ ┻━┻

### 8. Developer is the issue

(ノಠ益ಠ)ノ彡┻━┻