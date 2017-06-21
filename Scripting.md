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
   
<br>
  
# ChaiScript engine bindings
   
   TODO: List all types and functions
   
<br>

# ScriptComponents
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
	
## Creating a ScriptComponent in C++:
	var actorTest = CreateActor();
	var scriptTest = CreateScriptComponent();
	scriptTest.SetScriptClass("TestClass");
	actorTest.AddComponent(scriptTest);
	actorTest.SetActorName("ScriptTestActor");
	
- Accessing the ScriptComponent of the belonging ChaiSCript class instances
	var myScriptComp = this.GetScriptComponent();
   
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

