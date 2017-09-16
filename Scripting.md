# ChaiScript

This Project is using [ChaiScript](http://chaiscript.com/).

Documentation can be found [here](https://github.com/ChaiScript/ChaiScript/blob/develop/cheatsheet.md).

<br>

## Making Classes
	class ClassName
	{
		var memberVarName;
		ClassName() // constructor
		{
			...
		}
	}
	
## Creating class instances
	var myInstance = ClassName();

## Defining functions
	def FunctionName()
	{
		...
	}
	
## Nullcheck
	variable.is_var_null()
   
## Printing
	print("Hello, World!");
   
<br><br>
  
# ChaiScript engine bindings
   
   TODO: List all types and functions
   
<br><br>

# ScriptComponents

A ScriptComponent is a component that you can attach to an Actor in order to add functionality through scripts. Each ScriptComponent can have one script class that it will automatically create an instance of. You can access this object from code and script by calling: `scriptComp.GetScriptObject()`.
When the game starts or the component is added during gameplay, `OnStart()` will be called.
Each frame `OnTick(deltatime)` will be called. See example below:

## Making a class:
	class TestClass
	{
		var testVal;
		def TestClass()
		{
			this.testVal = 1;
		}
		
		def OnStart()
		{
		}
		
		def OnTick(deltatime)
		{
		}
	}
	
## Creating a ScriptComponent in ChaiScript:
	var actorTest = CreateActor();
	var scriptTest = CreateScriptComponent();
	scriptTest.SetScriptClass("TestClass");
	actorTest.AddComponent(scriptTest);
	actorTest.SetActorName("ScriptTestActor");
	
- Accessing the ScriptComponent of the belonging ChaiSCript class instances
	var myScriptComp = this.GetScriptComponent();
   
 <br>  

# Widgets

Widgets are classes that contain UI elements to be rendered.
Since ChaiScript doesn't support inheritance from C++ out of the box, you cannot create subcasses of Widgets in ChaiScript, but you can create a class and assign it to a specific widget.
- Call CreateScriptComponent("ScriptClassName") to create a Widget using the specified script class. Note that the script containing "ScriptClassName" must have been loaded by the ScriptManager. Call GetGameEngine()->GetScriptManager()->RegisterScript("FilePath") to load a script.
- CreateContent() will be called in script when the Widget is created. Here you can add child-widgets to set up your GUI.
- OnTick() will be called each frame. Here you can do animation, and more.
- call this.GetWidget() to get the Widget instance the script class belongs to.

## Creating a Widget script

	class TestWidget
	{
		var colWidget;
		var txtWidget;
		def TestWidget()
		{
			print("Creating TestWidget");
		}
		
		def CreateContent()
		{
			this.colWidget = CreateImageWidget();
			this.colWidget.SetPosition(0.0f, 0.0f);
			this.colWidget.SetSize(1.0f, 0.12f);
			this.colWidget.SetColour(Colour(0.0f, 0.0f, 1.0f, 0.3f));
			this.GetWidget().AddChildWidget(this.colWidget);
		}
		
		def OnTick(deltatime)
		{
		}
	}

## Creating a Widget using a script class

	var scriptWidget = CreateScriptWidget("TestWidget");
	GetGameEngine().GetWidgetManager().AddWidget(scriptWidget);

 <br> 

# Examples
   
## Get actor by name:
	var getActorTest = GetActorByName("TestActor1");
	if(getActorTest.is_var_null())
	{
		print(" !!! NULL !!!");
	}
	else
	{
		print("Not null! GetActorByName worked!");
	}
	
	

## Get the script object from an actor:
	var scriptComp = getActorTest.GetScriptComponentByClass("TestClass");
	if(!scriptComp.is_var_null())
	{
		var scriptObj = scriptComp.GetScriptObject();
		if(!scriptObj.is_var_null())
		{
			print(scriptObj.memberVar); // print TestClass::memberVar
		}
	}

