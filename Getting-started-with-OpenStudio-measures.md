Writing user scripts and measures for OpenStudio allows the user to extend and customise the OpenStudio software tools. 
This is a short, simple introduction to getting started with the OpenStudio software development kit. 

## Sketchup user script - add zone multipliers
A sensible strategy for writing a new user script includes
1. Find a similar, existing, script
2. Edit
3. Test
4. Enjoy

## Development environment

The aim of this short tutorial is to illustrate the basics of writing your own user scripts. Starting this process in the Sketchup environment is a good idea, because it is a gentle introduction, and it gives visual feedback.

The user scripts for the OpenStudio Sketchup plugin live in the OpenStudio installation folder, such as
C:\openstudio-2.1.0\
  SketchUpPlugin
   \openstudio
     \sketchup_plugin
       \user_scripts
         \Alter or Add Model Elements

To make a scripts 'do something' in Sketchup, access it from the Sketchup menu
****Extensions > OpenStudio User Scripts > Add or Alter Model Elements

You can write your own measures using a text editor and debug them using the Ruby console in Sketchup. This is a simple, distraction free approach. 

 image of the Ruby Console and how to fire it up

Copy the existing user script 'Add New Thermal Zone for Spaces with no Thermal Zone'
save your copy as 
Add_Zone_Multipliers.rb

Edit the Class name from 
X to Y

Edit that same name in the last line in the ruby script
X to Y

Now lets tidy up the script, deleting bits you don't need. 
The action happens inside the run function which starts on line ?.
From that line down to the 'end' delete all the stuff. 

The script should now look like this

 insert code block

Our script needs 
1. A method for allowing the user to set the number of multipliers 
2. A method to apply the desired number of zone multipliers to the intended thermal zones

 



