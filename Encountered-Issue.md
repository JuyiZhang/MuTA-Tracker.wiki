Because Microsoft writes total shit in their documentation, and hololens debug system is basically garbage. Many efforts are taken to fix the bug. To record the effort, tsukoming microsoft, and ensure future smooth development, I will record my adversaries over here

As an former Apple employee, I have to say that microsoft is developing their product not for everyone, but for some nerds like microsoft people. They even name the company by their own dk so who can complain more

### Issue 3: No debugger log in Hololens
Resolution: For most log I created a debugger in Unity project asset folder which could be suffice. If not, go to User Files\LocalAppData
\yourAppName\TempState -> UnityPlayer.log where all the debug.log is located. However, as we all know that microsoft is developing its stupid product for nerd, expect the log to be verbose, lengthy and mostly useless ;)
The principle: Microsoft created good IDE like VSCode but fails significantly in integrating Hololens with VSCode and Unity. To use Debug.Log in unity we can use delegate event Application.logMessageReceived and handle log over there. 

### Issue 3.1: Azure Spatial Anchor Manager unable to initiate
Resolution: Add AR Session Origin and AR Anchor Manager to Mixed Reality Playspace (Again something that microsoft never mentioned to prevent you from developing successful hardware that compete with their own s**t

### Issue 3.14: Azure Spatial Anchor crashes when creating anchor
Resolution: Not exactly sure how issue happens but when I uses ASA 2.12.0 along with 2.7.2 and reimporting tutorial version 2.12.0 the issue got resolved. So my best answer is to follow these version and humiliate microsoft for its stupid versioning

### Issue 3.141: DllNotFoundException: Unable to load DLL 'WindowsMRXRSDK': The specified module could not be found.
This is due to window's confusing and frustrating strategy of XR plug-in. Disable OpenXR plugin and enable WindowsMR plugin should solve the issue (Remember to switch back as we only need dll file and stupid microsoft also decided to use OpenXR in Spatial Anchor)

### Issue 3.1415: After modifying the plugin by adding functions, error InvalidCastException: Specified cast is not valid is thrown
Relax, this is not at all due to the invalid cast and is not related to any of the functions mentioned. Turned out that stupid microsoft designed it failure plugin as native, which means it will only refresh after you restart the unity project. So the solution is simple, just restart unity. But I will rant loudly on the incompetance and stupidity of microsoft to design their software this way. Definitely choose vision pro over hololens unless your life is tied to this big chunk of garbage

