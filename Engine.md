# GameEngine

The GameEngine class is the core of the game engine.
It has a World, containing Actors.
In `void GameEngine::TickEngine()` it ticks the whole world, reads input, updates managers, randers UI and world, and more.

The GameEngine can be accessed from the global variable `GGameEngine`.

<br>

# Object pointers

You normally don't want to use raw pointers to reference objects that might get deleted from somewhere else, while you are still referencing it.
You can safely use the smart pointer classes offered by the standard library. However, the Engine also has a simple ObjectPtr<T> class that you can use.
ObjectPtr is a container for pointers to instances of Object of subclasses of Object (the base class of Actors, Components, etc.). This is a simple smartpointer that can be used when an Object does not have one single owner, and it's also safe to use to reference Actors and Components.
## Features:
- When an Object is destroyed, all ObjectPtr instances referencing it will return null. This will be the case, even when the Object is destroyed by calling destroy(rawPtr);
- ObjectPtr<T> is a shared pointer. When no ObjectPtr instances are referencing an Object, the Object will be destroyed.
TODO: WE NEED TO MAKE A WEAKPTR TOO!!!

## Usage
- Creating an empty ObjectPtr: `ObjectPtr<Actor> myActorPtr;`
- Assigning from a raw pointer: `ObjectPtr<Actor> myActorPtr = myRawPointer;`
- Nullcheck: `if(myActorPtr == nullptr)`
- Getting the raw pointer: `myActorPtr.Get()`

<br>

# Resource loading

The engine has a resource manager that can be used for loading resources, both sync and async.
You can load resources both sync and async.
Loaded resources can be accessedd through a ResPtr<T>, which is an ObjPtr.

## How to load a resource (sync load)

1. Create a subclass of Resource, for the resource type you want to load. For examples, see TextureRes and FontRes, used by UI rendering. Override Resource::LoadResource(path), and do the actual loading there.
2. Call `GGameEngine->GetResourceManager()->LoadResource<ResType>(ResPath)`, where ResType is a childclass of Resource (see step 1), and ResPath is the path of the file you want to load.
3. Assign the result of LoadResource() to a ResPtr. <br>
Example: `ResPtr<FontRes> font = GGameEngine->GetResourceManager()->LoadResource<FontRes>("resources//fonts//FreeSans.ttf");`
4. To see if the resource was loaded, you can call `ResPtr<T>::IsValid()`, or simply do a nullcheck.
5. To access the loaded resource, you can use the ResPtr just as a normal pointer (myResPtr->DoSomething())