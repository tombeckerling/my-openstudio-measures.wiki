Writing user scripts and measures for OpenStudio allows the user to extend and customise the OpenStudio software tools. 
This is a short, simple introduction to getting started with the OpenStudio software development kit. 

## A simple Sketchup user script - add zone multipliers
A sensible strategy for writing a new user script includes
* Find a similar, existing, script
* Edit it to do your desired tasks
* Test it in the Sketchup environment
* Enjoy !

## Development environment
The aim of this short tutorial is to illustrate the basics of writing your own user scripts. Starting this process in the Sketchup environment is a good idea, because it is a gentle introduction, and it gives visual feedback.

The user scripts for the OpenStudio Sketchup plugin live in the OpenStudio installation folder, such as

![image of windows file location](https://github.com/tombeckerling/my-openstudio-measures/blob/master/HowTo/sketchup-scripts-location.png)

To make a scripts 'do something' in Sketchup, access it from the Sketchup menu

![image of menu](https://github.com/tombeckerling/my-openstudio-measures/blob/master/HowTo/sketchup-scripts-menu.png)

You can write your own measures using a text editor and debug them using the Ruby console in Sketchup. This is a simple, minimal distraction approach. 

![Sketchup Ruby Console](https://github.com/tombeckerling/my-openstudio-measures/blob/master/HowTo/ruby-console.png)

## How to write your own simple user script
The following sections describes the basic steps to create a new user script, by way of starting from an existing similar script. 

### Step one
Copy the existing user script `Add_New_Thermal_Zone_For_Spaces_With_No_Thermal_Zone.rb` and save it with the filename `Add_Zone_Multipliers.rb`

### Step two
Because you have copied an existing script, you need to change the Class name. 
Open Add_Zone_Multipliers.rb in a text editor (Notepad will do fine, Notepad++ will be better) and make these changes to the class name;
**from** `class AssignUniqueZonesToUntaggedSpaces < OpenStudio::Ruleset::ModelUserScript` 

**to** `class AddZoneMultipliers< OpenStudio::Ruleset::ModelUserScript` (line 30) 

and again on the last line of the script, change
 
**from** `AssignUniqueZonesToUntaggedSpaces.new.registerWithApplication`
 
**to** `AddZoneMultipliers.new.registerWithApplication`

### Step 3
Delete the bits you don't need.
The action happens inside the run function which starts on (or about) line 46. Delete the guts of it. 
The run function should now be bare bones with just the following lines of code

    def run(model, runner, user_arguments)
      super(model, runner, user_arguments) # initializes runner for new script
	
    end
### Step 4
Add user arguments.  
Our script needs a method for the user to pass arguments to the script. In this case we need an integer value from the user which will be applied to the selected Zone objects Multiplier parameter.
For an example of the code we need, there are two resources to check
1. [Openstudio Measure Writing Guide](https://nrel.github.io/OpenStudio-user-documentation/reference/measure_writing_guide/)
2. Other user scripts (e.g Add_Overhangs_By_Projection_Factor.rb)

In this case, we can borrow some code from another user script, and adapt it following the guidance of the offical [Openstudio Measure Writing Guide](https://nrel.github.io/OpenStudio-user-documentation/reference/measure_writing_guide/) Open up the user script called Add_Overhangs_By_Projection_Factor.rb and identify the code that relates to creating a user argument and also to grabbing this user argument inside the run function. 
Your user script functions `arguments` and `run` should now look like so

    def arguments(model)
      result = OpenStudio::Ruleset::OSArgumentVector.new
      numberOfZones  = OpenStudio::Ruleset::OSArgument::makeIntegerArgument("zoneMultiplier",false)
      numberOfZones.setDisplayName("zoneMultiplier")
      numberOfZones.setDefaultValue("2".to_i)
      result << numberOfZones
      return result
    end

    def run(model, runner, user_arguments)
      super(model, runner, user_arguments) # initializes runner for new script
      numberOfZones = runner.getIntegerArgumentValue("zoneMultiplier",user_arguments)
    end

You can test that the user arguments are working in the Sketchup environment. 
Restart Sketchup after creating a new user script. Therafter, you can reload changes via the Extensions menu.

![image of Load User Scripts](https://github.com/tombeckerling/my-openstudio-measures/blob/master/HowTo/sketchup-scripts-menu-load-scripts.png)

Restart sketchup and run the user script Add Zone Multipliers
you should see a prompt like the example shown below. 

![Image of the user argument panel in Sketchup](https://github.com/tombeckerling/my-openstudio-measures/blob/master/HowTo/user-args.PNG)

### Step 5
Apply zone multiplier to selected spaces.
Now we need to add the code that will apply the zone multiplier to the selected spaces. The existing user script `Export Selected Spaces to New File` includes ruby code that shows how to loop over selected spaces.
Add the following code to your user script, so that the run function looks like so

	def run(model, runner, user_arguments)
		super(model, runner, user_arguments)
		numberOfZones = runner.getIntegerArgumentValue("zoneMultiplier",user_arguments)
		# get all spaces from the model
		spaces = model.getSpaces
		# Info for progress bar updates
		runner.createProgressBar("Looping through spaces")
		num_total = spaces.size
		num_complete = 0
		# loop through thermal zones via spaces
		any_in_selection = false
		 spaces.each do |space| 
			next if not runner.inSelection(space)
			any_in_selection = true
			if space.thermalZone.empty?
				puts "You need to assign a thermal zone to space #{space.name.to_s}"
				next
			end
			if not space.thermalZone.empty?
				space.thermalZone.get.setMultiplier(numberOfZones)
			end
			  num_complete += 1
			  runner.updateProgress((100*num_complete)/num_total)
		end
		runner.destroyProgressBar
	end

### Step 5
Testing. 
You can use the ruby console to do quick experiments, testing the key parts of your code. To use the Sketchup ruby console, you'll need to load up an OpenStudio model, then fire up the Ruby console and then access the OpenStudio model via this snippet

    model = Sketchup.active_model.model_interface.openstudio_model
 
once you have access to the model in the console, you can explore the model data and methods. 
For example, this snippet of code will allow you to explore the methods that the model object has
 
    model.methods.grep(/'my search text'/i)
    model.methods.grep(/multipliers/i)

 ![Explore the OpenStudio model in Sketchup ruby console](https://github.com/tombeckerling/my-openstudio-measures/blob/master/HowTo/explore-model.png)

### Step 6. 
Enjoy !
 



