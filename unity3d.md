# Unity Resources
## [Unity Manual](http://docs.unity3d.com/Manual/index.html)
[Execution Order of Event Functions](http://docs.unity3d.com/Manual/ExecutionOrder.html)  
[The Definitive .gitignore for Unity](http://kleber-swf.com/the-definitive-gitignore-for-unity-projects/)  

### Lesson: WallBreaker 
**Unity Editor**  
[GameObject](http://docs.unity3d.com/Manual/class-GameObject.html)  
[Component](http://docs.unity3d.com/Manual/Components.html)  
[Prefab](http://docs.unity3d.com/Manual/Prefabs.html)  
[RigidBody](http://docs.unity3d.com/Manual/class-Rigidbody.html)  
[Materials](http://docs.unity3d.com/Manual/class-Material.html)  
[Physic Materials](http://docs.unity3d.com/Manual/class-PhysicMaterial.html)  
  
**Scripting**  
[Variables and the Inspector](http://docs.unity3d.com/Manual/VariablesAndTheInspector.html)  
[Instantiating Prefabs](http://docs.unity3d.com/Manual/InstantiatingPrefabs.html)  
[Coroutines](http://docs.unity3d.com/Manual/Coroutines.html)  

### Lesson: MarbleGame  
**Unity Editor**  
[Asset Packages](http://docs.unity3d.com/Manual/AssetPackages.html)  
[Tags](http://docs.unity3d.com/Manual/Tags.html)  
[UI System](http://docs.unity3d.com/Manual/UISystem.html)  
  
**Scripting**  
[FixedUpdate](http://docs.unity3d.com/ScriptReference/MonoBehaviour.FixedUpdate.html)  
[Time.deltaTime](http://docs.unity3d.com/ScriptReference/Time-deltaTime.html)  
[Normalize Vector](http://docs.unity3d.com/ScriptReference/Vector3-normalized.html)  
[Trigger Colliders](http://docs.unity3d.com/ScriptReference/Collider-isTrigger.html)  
[SceneManager](http://docs.unity3d.com/ScriptReference/SceneManagement.SceneManager.html)  
[Simple Singleton](http://clearcutgames.net/home/?p=437)  
  
### Lesson: Top-Down Shooter
**Unity Editor**  
[2D Game Creation (tutorial videos)](https://unity3d.com/learn/tutorials/topics/2d-game-creation)  
[Animation (tutorial videos)](https://unity3d.com/learn/tutorials/topics/animation)  
  
**Scripting**  
[Object Pooling](http://catlikecoding.com/unity/tutorials/object-pools/)  
[Object Pooling (tutorial video)](https://unity3d.com/learn/tutorials/modules/beginner/live-training-archive/object-pooling)  
  
### Lesson: Navigation
**Unity Editor**  
[Navigation and Pathfinding](http://docs.unity3d.com/Manual/Navigation.html)  
  
**A* Pathfinding Project**  
[Homepage](http://arongranberg.com/astar/front)  
[Unity Asset Store](https://www.assetstore.unity3d.com/en/#!/content/1876)  
  
For pro licences, ask more about them from Paavo Nelimarkka.  
*Note: There are also other alternative pathfinding assets, both for free and for sale, in Unity Asset Store.*  
  
### Random Stuff:
**Utility script for raycast collision detection**  
[DetectCollisionDirection.cs](https://www.dropbox.com/s/124xfbbnzomgogw/DetectCollisionDirection.cs?dl=0)    
  
Example use in ground check for player:  
Follow instructions in the beginning of the script file. Name the game object under Player game object as GroundCheck and put the script inside it.  
Check collision in another script that is inside Player game object (GroundCheck is child object of Player as defined above) with these instructions:  
Initialize in Awake() or Start() with:
```
groundCheck = transform.FindChild("GroundCheck").GetComponent<DetectCollisionDirection>();
```
Check if collision happens with:
```
groundCheck.collisionDown;
```
This returns true or false depending if ray hits any layer defined in the Unity inspector.  
  
Another way, which is a lot more simpler, is to use this method for example:  
[Ray cast downward for ground collision](http://answers.unity3d.com/questions/373796/ray-cast-downward-for-ground-collision.html)