This page is a dump for backup purposes, I recommend viewing the guide here instead: https://hub.sp-tarkov.com/doc/entry-edit/89-client-modding-quick-start-guide/


In order to write client mods for SPT (or any other Unity game with BepInEx) you will need to know how to program in C#. See the resources section to get started if you are new to programming.





Resources:

C# Learning resource:[ https://dotnet.microsoft.com/en-us/learn/csharp](https://dotnet.microsoft.com/en-us/learn/csharp)
BepInEx docs:[ https://docs.bepinex.dev/](https://docs.bepinex.dev/)
Harmony 2 docs:[ https://harmony.pardeike.net/articles/intro.html](https://harmony.pardeike.net/articles/intro.html)
Client mod examples repo: https://github.com/Jehree/SPT-Client-Mod-Examples





Step 0, Installing needed programs:

Install Visual Studio: https://visualstudio.microsoft.com/
Click Download Visual Studio.
Once the installer is downloaded, run it. Click Available at the top, then click Install under Visual Studio Community 2022.
Scroll down under the Workloads tab until you see Game development with Unity. Check the box next to that workload, and click Install in the bottom right.
Install .NET 8.0 SDK: https://dotnet.microsoft.com/en-us/download/dotnet/8.0
Install dnSpy: https://github.com/dnSpyEx/dnSpy/releases
Choose the latest stable release (should be at the top of the page linked above)
Scroll to the bottom of that release to the Assets section, and select either dn-spy-net-win32.zip or dn-spy-net-win64.zip depending on your system.
Create a folder on your C:Drive called dnSpy, then drag the contents of the zip you downloaded into that folder.
Optionally, right click dnSpy.exe and create a shortcut, then place it on your desktop.






Step 1, SPT development install setup:

Create a fresh SPT install to use for development.
SPT installer page: [SPT-INSTALLER](https://hub.sp-tarkov.com/files/file/672-spt-installer/)
Create a Development folder to hold your mod projects in the root directory of your new SPT install (Ex: [your development SPT install]/Development).
Doing this is nice because when it is time to update your mod to a new SPT version, you can just paste the whole Development folder into that install and get to work without needing to update reference paths, etc. (thank Drakia for the idea!)
Install Unity Explorer, head to this link: https://github.com/sinai-dev/UnityExplorer and download the Mono version of BIE 5.X. Install it like any other client mod.
Navigate to [your development SPT install]/BepInEx/config and open BepInEx.cfg, set LogChannels = all and Enabled = true. This will cause the BepInEx console to launch when you launch SPT. All logging done in your mod will appear in this console.






Step 2, Export Assembly-CSharp.dll file to view Tarkov’s decompiled source:

We do this so we can study the Tarkov source code to see what we may want to change, as well as where to change it. I suggest creating a Visual Studio project to contain the decompiled source. Fortunately, dnSpy has the ability to do this for us!



Create a folder to store your decompiled source. I suggest naming it after the SPT version the source is for, to differentiate it from future assemblies you decompile when SPT updates to a new EFT client version. (Ex: SPT380_assembly)
Open dnSpy with the shortcut we created earlier.
Go to File > Open and navigate to this path: [your development SPT install]/EscapeFromTarkov_Data/Managed, select the Assembly-CSharp.dll file and click Open.
Once the Assembly-CSharp.dll file is open, you should see it in dnSpy. You can look through the code inside dnSpy if you prefer, but I suggest creating a Visual Studio project to hold it. You can do so by going to File > Export to Project… then selecting the folder we created in step 1.
Open the project! Run Assembly-CSharp.sln in the project folder dnSpy created to do so.


You can use CTRL + Shift + F to search the entire solution for code. Go ahead and try and search for something like “Jump” or “Door” to see what you can dig up!







Step 3, Visual Studio mod project setup:

Open Visual Studio, head to File > New > Project.
Select Class Library (.NET Framework). Make sure it is the one for C# development.
Set the Project name to the name of your mod (this can be a little annoying to change later, FYI).
Set the Location to the path to the Development folder you just created.
Check the Place solution and project in same directory box.
Set the Framework to .NET Framework 4.7.1, click Create in the bottom right.
Rename the single .cs file in your project to Plugin.cs, and create a Patches folder.
Double click Properties on the left in the Solution Explorer area, and click on Build Events.
Paste the command below into the Post-build event command line: box, and set Run the post build event: to Always.
Command: copy "$(TargetPath)" "$(ProjectDir)\..\..\BepInEx\plugins\$(TargetFileName)"
Why do this?: This will automatically copy your mod’s .dll file into BepInEx/plugins when you build it with Build > Build Solution, so you don’t have to manually place it there.
NOTE: If you build your mod without making any changes to the code, the copy will not happen. If you want to force it to copy, manually delete your mod’s .dll file from BepInEx/plugins, make a small change to your code like adding a comment, then build it.
               AD_4nXdooCDFK3_oTqKTOB8agimoQ-JlbjmoBnIWYiWPbnckMvi1rNtN-IAOe9tnYIKAA9z8VebJQ51Aph8Aiqie3MhOIdoMOeStgoqvU68Ud3O-n2ZJNgkHDHy_6GyExCgUAVVDRDZBgBDcJCs_KDst71ZY6BTn?key=ZeeQQF-N6Z5fDy75A55JAA







Step 3.1, Adding references to .csproj file:

We need to add some references so that classes in the EFT source code as well as some helper SPT classes can be referenced in your mod. Drakia has a convenient list of starting references, so we are going to add those. Do note that these are not all the refs that you can use. You can reference any .dll file in EscapeFromTarkov_Data/Managed, so feel free to add more if needed!



Make sure your mod project is closed.
Navigate to [your development SPT install]/Development/[your mod name], and open the .csproj file with a text editor (Notepad is fine).
Scroll to the bottom of the file.
Above the very last </Project> tag, paste the references from the link below. It should end up being the last <ItemGroup> tag, and should not be nested in any other tags except the <Project> tag itself.

Drakia’s refs: https://gist.github.com/DrakiaXYZ/2ad2aff959a70f466d3e1e7506ccdb9f
       AD_4nXeYE7gTgPLGHeaOR2P9SbyzPGInHPu3tEig1-TlwsDjLDZZS7i4k8dNDmBOUcY1Z51yTNL6zryk7sQIRKTe3UgWs-oHS6G1Ug6OarHdq1vQCiqQrKryX6NFy1nz7C9OXGoYz3X-dKndT4mxegbui4ffeUAP?key=ZeeQQF-N6Z5fDy75A55JAA







Step 4, Start coding!

Head to this repo https://github.com/Jehree/SPT-Client-Mod-Examples and use the examples there to get your hands dirty!
Once you’re ready to test, go to Build > Build Solution or press F6 to build your mod. It should be automatically copied into BepInEx/plugins, so all you should have to do is build and launch the game to test.
Have fun!




Credit to the cool peeps:

To those who have helped me learn all this shiz and gave me feedback on this doc, you guys ROCK. Thank you so much!

DrakiaXYZ
Cj
Arys
Kiki
mpstark
Tyfon