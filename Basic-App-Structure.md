# Basic NiGui App Structure
All basic NiGui applications should follow these steps

## Importing the NiGui Library
First, in order to use any of NiGui's features or capabilities, you must first import the NiGui library. You can do this with this line of code:<br />
```nim
import nigui
```

## Initialize the App
The second step in creating a NiGui application will be to initialize the application. Without this you will still have access to NiGui features, but with a more limited scope. If you are writing your main app window file, you must include this line: <br />
```nim
app.init()
```

## Create a New Window
In order to start the GUI for your application, you will need to first create a new window to hold all of the components of your application. You can do this by: <br />
```nim
var window = newWindow()
```
You can also optionally include a string parameter in the creation of a new window, this string will become the title of the window.
The next step after creating a window will be to add a single component or a container which can hold multiple components, which can be done using the [add](link here) method

## 