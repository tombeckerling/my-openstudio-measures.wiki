Writing user scripts and measures for OpenStudio allows the user to extend and customise the OpenStudio software tools. 
This is a short, simple introduction to getting started with the OpenStudio software development kit. 

## A simple Sketchup user script - add zone multipliers
A sensible strategy for writing a new user script includes
1. Find a similar, existing, script
2. Edit it to do your desired tasks
3. Test it in the Sketchup environment
4. Enjoy !

## Development environment

The aim of this short tutorial is to illustrate the basics of writing your own user scripts. Starting this process in the Sketchup environment is a good idea, because it is a gentle introduction, and it gives visual feedback.

The user scripts for the OpenStudio Sketchup plugin live in the OpenStudio installation folder, such as

insert image of windows file location

To make a scripts 'do something' in Sketchup, access it from the Sketchup menu

insert image of menu

You can write your own measures using a text editor and debug them using the Ruby console in Sketchup. This is a simple, minimal distraction approach. 

 ![Sketchup Ruby Console](https://github.com/tombeckerling/my-openstudio-measures/blob/master/HowTo/ruby-console.png)

## Add Zone Multipliers Sketchup User Script
The following sections describes the basic steps to create a new user script, by way of starting from an existing similar script. 

### Step one
Copy the existing user script Add_New_Thermal_Zone_For_Spaces_With_No_Thermal_Zone.rb and save it with the filename Add_Zone_Multipliers.rb
### Step two
Because you have copied an existing script, you need to change the Class name 
**from **`class AssignUniqueZonesToUntaggedSpaces < OpenStudio::Ruleset::ModelUserScript` 
**to **`class AddZoneMultipliers< OpenStudio::Ruleset::ModelUserScript` (line 30) 
and again on line 70, change 
**from **`AssignUniqueZonesToUntaggedSpaces.new.registerWithApplication` 
**to **`AddZoneMultipliers.new.registerWithApplication`

Open Add_Zone_Multipliers.rb in a text editor (Notepad will do fine, Notepad++ will be better).
this will change the Class name and also the instantiation of this class that happens on the last line of the script. 

Now lets tidy up the script, deleting bits you don't need. 
The action happens inside the run function which starts on line ?.
From that line down to the 'end' delete all the stuff. 

The script should now look like this

 insert code block

Our script needs 
1. A method for allowing the user to set the number of multipliers 
2. A method to apply the desired number of zone multipliers to the intended thermal zones

We can borrow some code from another user script to add an input argument. 
Open up the user script called Add_Overhangs_By_Projection_Factor.rb
and copy the block of text that relates to user_arguments. 
This includes the following lines of code

 insert code block

Now we need to add a loop over the selected spaces, to get the associated thermal zones, and assign the zone multipliers. 
This code will do the job

 insert code block

You can do a quick experiment to see what effect this code will have in the Ruby console. 
You'll need to load up an OpenStudio model, then fire up the Ruby console and enter this command
 
 insert code block
 model = Sketchup.active_model.model_interface.openstudio_model
 
once you have access to the model in the console, you can explore the data, and methods, this snippet of code will allow you to explore; enter the thing you are looking for between the backslashes
 
 model.methods.grep(/my search text/i)
 e.g, 
 model.methods.grep(/multipliers/i)

The Add_Zone_Multipliers.rb user script is included in my-openstudio-measures repo. 

Enjoy. 
 



