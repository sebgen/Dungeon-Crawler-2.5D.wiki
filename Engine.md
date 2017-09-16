# Resource loading

The engine has a resource manager that can be used for loading resources, both sync and async.
You can load resources both sync and async.
Loaded resources can be accessedd through a ResPtr<T>, which is an ObjPtr.

## How to load a resource (sync load)

1. Create a subclass of Resource, for the resource type you want to load. For examples, see TextureRes and FontRes, used by UI rendering. Override Resource::LoadResource(path), and do the actual loading there.
2. Call `GGameEngine->GetResourceManager()->LoadResource<ResType>(ResPath);`, where ResType is a childclass of Resource (see step 1), and ResPath is the path of the file you want to load.
3. Assign the result of LoadResource() to a ResPtr.
Example: `ResPtr<FontRes> font = GGameEngine->GetResourceManager()->LoadResource<FontRes>("resources//fonts//FreeSans.ttf");`
4. To see if the resource was loaded, you can call ResPtr<T>::IsValid(), or simply do a nullcheck.
5. To access the loaded resource, you can use the ResPtr just as a normal pointer (myResPtr->DoSomething())