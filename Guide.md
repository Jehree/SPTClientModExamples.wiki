**This page is a dump for backup purposes, I recommend viewing the guide here instead: https://hub.sp-tarkov.com/doc/entry-edit/89-client-modding-quick-start-guide/**
<p><span style="font-size: 14pt;"><br></span></p>

<p><span style="sans-serif;"><span style="">In order to write client mods for SPT (or any other Unity game with BepInEx) you will need to know how to program in C#. See the resources section to get started if you are new to programming.</span></span></p>

<p><span style="sans-serif;"><span style="font-size: 15pt;"><u>Resources:</u></span></span></p>
<ul>
	<li><span style="sans-serif;"><span style="">C# Learning resource:</span></span><a href="https://dotnet.microsoft.com/en-us/learn/csharp"><span style="sans-serif;"><span style=""> </span></span><span style="sans-serif;"><span style="">https://dotnet.microsoft.com/en-us/learn/csharp</span></span></a><span style="sans-serif;"><span style=""> </span></span></li>
	<li><span style="sans-serif;"><span style="">BepInEx docs:</span></span><a href="https://docs.bepinex.dev/"><span style="sans-serif;"><span style=""> </span></span><span style="sans-serif;"><span style="">https://docs.bepinex.dev/</span></span></a><span style="sans-serif;"><span style=""> </span></span></li>
	<li><span style="sans-serif;"><span style="">Harmony 2 docs:</span></span><a href="https://harmony.pardeike.net/articles/intro.html"><span style="sans-serif;"><span style=""> </span></span><span style="sans-serif;"><span style="">https://harmony.pardeike.net/articles/intro.html</span></span></a></li>
	<li><span style="sans-serif;"><span style="">Client mod examples repo: </span></span><a href="https://github.com/Jehree/SPT-Client-Mod-Examples"><span style="sans-serif;"><span style="">https://github.com/Jehree/SPT-Client-Mod-Examples</span></span></a><span style="sans-serif;"><span style=""> </span></span></li>
</ul>
<p><br></p>
<p><span style="sans-serif;"><span style="font-size: 15pt;"><u>Step 0, Installing needed programs:</u></span></span></p>
<ol>
	<li><span style="sans-serif;"><span style="">Install Visual Studio: </span></span><a href="https://visualstudio.microsoft.com/"><span style="sans-serif;"><span style="">https://visualstudio.microsoft.com/</span></span></a>
	<ul>
		<li><span style="sans-serif;"><span style="">Click </span></span><strong><span style="sans-serif;"><span style="">Download Visual Studio</span></span></strong><span style="sans-serif;"><span style="">.</span></span></li>
		<li><span style="sans-serif;"><span style="">Once the installer is downloaded, run it. Click </span></span><strong><span style="sans-serif;"><span style="">Available</span></span></strong><span style="sans-serif;"><span style=""> at the top, then click </span></span><strong><span style="sans-serif;"><span style="">Install</span></span></strong><span style="sans-serif;"><span style=""> under </span></span><strong><span style="sans-serif;"><span style="">Visual Studio Community 2022</span></span></strong><span style="sans-serif;"><span style="">.</span></span></li>
		<li><span style="sans-serif;"><span style="">Scroll down under the </span></span><strong><span style="sans-serif;"><span style="">Workloads</span></span></strong><span style="sans-serif;"><span style=""> tab until you see </span></span><strong><span style="sans-serif;"><span style="">Game development with Unity</span></span></strong><span style="sans-serif;"><span style="">. Check the box next to that workload, and click </span></span><strong><span style="sans-serif;"><span style="">Install</span></span></strong><span style="sans-serif;"><span style=""> in the bottom right.</span></span></li>
	</ul>
	</li>
	<li><span style="sans-serif;"><span style="">Install .NET 8.0 SDK: </span></span><a href="https://dotnet.microsoft.com/en-us/download/dotnet/8.0"><span style="sans-serif;"><span style="">https://dotnet.microsoft.com/en-us/download/dotnet/8.0</span></span></a><span style="sans-serif;"><span style=""> </span></span></li>
	<li><span style="sans-serif;"><span style="">Install dnSpy: </span></span><a href="https://github.com/dnSpyEx/dnSpy/releases"><span style="sans-serif;"><span style="">https://github.com/dnSpyEx/dnSpy/releases</span></span></a><span style="sans-serif;"><span style=""> </span></span>
	<ul>
		<li><span style="sans-serif;"><span style="">Choose the latest stable release (should be at the top of the page linked above)</span></span></li>
		<li><span style="sans-serif;"><span style="">Scroll to the bottom of that release to the </span></span><strong><span style="sans-serif;"><span style="">Assets</span></span></strong><span style="sans-serif;"><span style=""> section, and select either </span></span><strong><span style="sans-serif;"><span style="">dn-spy-net-win32.zip</span></span></strong><span style="sans-serif;"><span style=""> or </span></span><strong><span style="sans-serif;"><span style="">dn-spy-net-win64.zip</span></span></strong><span style="sans-serif;"><span style=""> depending on your system.</span></span></li>
		<li><span style="sans-serif;"><span style="">Create a folder on your C:Drive called dnSpy, then drag the contents of the zip you downloaded into that folder.</span></span></li>
		<li><span style="sans-serif;"><span style="">Optionally, right click </span></span><strong><span style="sans-serif;"><span style="">dnSpy.exe</span></span></strong><span style="sans-serif;"><span style=""> and create a shortcut, then place it on your desktop.</span></span></li>
	</ul>
	</li>
</ol>
<p><br></p>
<p><span style="sans-serif;"><span style="font-size: 15pt;"><u>Step 1, SPT development install setup:</u></span></span></p>
<ol>
	<li><span style="sans-serif;"><span style="">Create a fresh SPT install to use for development.</span></span>
	<ul>
		<li><span style="sans-serif;"><span style="">SPT installer page: </span></span><a href="https://hub.sp-tarkov.com/files/file/672-spt-installer/">SPT-INSTALLER</a></li>
	</ul>
	</li>
	<li><span style="sans-serif;"><span style="">Create a Development folder to hold your mod projects in the root directory of your new SPT install (Ex: [your development SPT install]/Development).</span></span>
	<ul>
		<li><span style="sans-serif;"><span style="">Doing this is nice because when it is time to update your mod to a new SPT version, you can just paste the whole Development folder into that install and get to work without needing to update reference paths, etc. (thank Drakia for the idea!)</span></span></li>
	</ul>
	</li>
	<li><span style="sans-serif;"><span style="">Install Unity Explorer, head to this link: </span></span><a href="https://github.com/sinai-dev/UnityExplorer"><span style="sans-serif;"><span style="">https://github.com/sinai-dev/UnityExplorer</span></span></a><span style="sans-serif;"><span style=""> and download the </span></span><strong><span style="sans-serif;"><span style="">Mono</span></span></strong><span style="sans-serif;"><span style=""> version of </span></span><strong><span style="sans-serif;"><span style="">BIE 5.X</span></span></strong><span style="sans-serif;"><span style="">. Install it like any other client mod.</span></span></li>
	<li><span style="sans-serif;"><span style="">Navigate to </span></span><strong><span style="sans-serif;"><span style="">[your development SPT install]/BepInEx/config</span></span></strong><span style="sans-serif;"><span style=""> and open </span></span><strong><span style="sans-serif;"><span style="">BepInEx.cfg</span></span></strong><span style="sans-serif;"><span style="">, set </span></span><strong><span style="sans-serif;"><span style="">LogChannels = all</span></span></strong><span style="sans-serif;"><span style=""> and </span></span><strong><span style="sans-serif;"><span style="">Enabled = true</span></span></strong><span style="sans-serif;"><span style="">. This will cause the BepInEx console to launch when you launch SPT. All logging done in your mod will appear in this console.</span></span></li>
</ol>
<p><br></p>
<p><span style="sans-serif;"><span style="font-size: 15pt;"><u>Step 2, Export Assembly-CSharp.dll file to view Tarkov’s decompiled source:</u></span></span></p>
<p><span style="sans-serif;"><span style="">We do this so we can study the Tarkov source code to see what we may want to change, as well as where to change it. I suggest creating a Visual Studio project to contain the decompiled source. Fortunately, dnSpy has the ability to do this for us!</span></span></p>
<p><br></p>
<ol>
	<li><span style="sans-serif;"><span style="">Create a folder to store your decompiled source. I suggest naming it after the SPT version the source is for, to differentiate it from future assemblies you decompile when SPT updates to a new EFT client version. (Ex: SPT380_assembly)</span></span></li>
	<li><span style="sans-serif;"><span style="">Open dnSpy with the shortcut we created earlier.</span></span></li>
	<li><span style="sans-serif;"><span style="">Go to </span></span><strong><span style="sans-serif;"><span style="">File &gt; Open</span></span></strong><span style="sans-serif;"><span style=""> and navigate to this path: </span></span><strong><em><span style="sans-serif;"><span style="">[your development SPT install]/EscapeFromTarkov_Data/Managed</span></span></em></strong><span style="sans-serif;"><span style="">,</span></span><strong><span style="sans-serif;"><span style=""> </span></span></strong><span style="sans-serif;"><span style="">select the </span></span><strong><span style="sans-serif;"><span style="">Assembly-CSharp.dll </span></span></strong><span style="sans-serif;"><span style="">file and click </span></span><strong><span style="sans-serif;"><span style="">Open</span></span></strong><span style="sans-serif;"><span style="">.</span></span></li>
	<li><span style="sans-serif;"><span style="">Once the Assembly-CSharp.dll file is open, you should see it in dnSpy. You can look through the code inside dnSpy if you prefer, but I suggest creating a Visual Studio project to hold it. You can do so by going to </span></span><strong><span style="sans-serif;"><span style="">File &gt; Export to Project…</span></span></strong><span style="sans-serif;"><span style=""> then selecting the folder we created in step 1.</span></span></li>
	<li><span style="sans-serif;"><span style="">Open the project! Run </span></span><strong><span style="sans-serif;"><span style="">Assembly-CSharp.sln</span></span></strong><span style="sans-serif;"><span style=""> in the project folder dnSpy created to do so.</span></span></li>
</ol>
<p><br></p>
<p><span style="sans-serif;"><span style="">You can use </span></span><strong><span style="sans-serif;"><span style="">CTRL + Shift + F</span></span></strong><span style="sans-serif;"><span style=""> to search the entire solution for code. Go ahead and try and search for something like “Jump” or “Door” to see what you can dig up!</span></span></p>
<p><br></p>
<p><span style="sans-serif;"><span style="font-size: 15pt;"><u>Step 3, Visual Studio mod project setup:</u></span></span></p>
<ol>
	<li><span style="sans-serif;"><span style="">Open Visual Studio, head to </span></span><strong><span style="sans-serif;"><span style="">File &gt; New &gt; Project</span></span></strong><span style="sans-serif;"><span style="">.</span></span></li>
	<li><span style="sans-serif;"><span style="">Select </span></span><strong><span style="sans-serif;"><span style="">Class Library (.NET Framework)</span></span></strong><span style="sans-serif;"><span style="">. Make sure it is the one for </span></span><strong><span style="sans-serif;"><span style="">C# development</span></span></strong><span style="sans-serif;"><span style="">.</span></span></li>
	<li><span style="sans-serif;"><span style="">Set the </span></span><strong><span style="sans-serif;"><span style="">Project name</span></span></strong><span style="sans-serif;"><span style=""> to the name of your mod (this can be a little annoying to change later, FYI).</span></span></li>
	<li><span style="sans-serif;"><span style="">Set the </span></span><strong><span style="sans-serif;"><span style="">Location</span></span></strong><span style="sans-serif;"><span style=""> to the path to the Development folder you just created.</span></span></li>
	<li><span style="sans-serif;"><span style="">Check the </span></span><strong><span style="sans-serif;"><span style="">Place solution and project in same directory</span></span></strong><span style="sans-serif;"><span style=""> box.</span></span></li>
	<li><span style="sans-serif;"><span style="">Set the </span></span><strong><span style="sans-serif;"><span style="">Framework</span></span></strong><span style="sans-serif;"><span style=""> to </span></span><strong><span style="sans-serif;"><span style="">.NET Framework 4.7.1</span></span></strong><span style="sans-serif;"><span style="">, click </span></span><strong><span style="sans-serif;"><span style="">Create</span></span></strong><span style="sans-serif;"><span style=""> in the bottom right.</span></span></li>
	<li><span style="sans-serif;"><span style="">Rename the single </span></span><strong><span style="sans-serif;"><span style="">.cs</span></span></strong><span style="sans-serif;"><span style=""> file in your project to </span></span><strong><span style="sans-serif;"><span style="">Plugin.cs</span></span></strong><span style="sans-serif;"><span style="">, and create a </span></span><strong><span style="sans-serif;"><span style="">Patches</span></span></strong><span style="sans-serif;"><span style=""> folder.</span></span></li>
	<li><span style="sans-serif;"><span style="">Double click </span></span><strong><span style="sans-serif;"><span style="">Properties</span></span></strong><span style="sans-serif;"><span style=""> on the left in the </span></span><strong><span style="sans-serif;"><span style="">Solution Explorer</span></span></strong><span style="sans-serif;"><span style=""> area, and click on </span></span><strong><span style="sans-serif;"><span style="">Build Events</span></span></strong><span style="sans-serif;"><span style="">.</span></span></li>
	<li><span style="sans-serif;"><span style="">Paste the command below into the </span></span><strong><span style="sans-serif;"><span style="">Post-build event command line: </span></span></strong><span style="sans-serif;"><span style="">box, and set </span></span><strong><span style="sans-serif;"><span style="">Run the post build event:</span></span></strong><span style="sans-serif;"><span style=""> to </span></span><strong><span style="sans-serif;"><span style="">Always</span></span></strong><span style="sans-serif;"><span style="">.</span></span>
	<ul>
		<li><span style="sans-serif;"><span style="">Command: </span></span><em><span style="sans-serif;"><span style="">copy "$(TargetPath)" "$(ProjectDir)\..\..\BepInEx\plugins\$(TargetFileName)"</span></span></em></li>
		<li><span style="sans-serif;"><span style="">Why do this?: This will automatically copy your mod’s .dll file into BepInEx/plugins when you build it with </span></span><strong><span style="sans-serif;"><span style="">Build &gt; Build Solution</span></span></strong><span style="sans-serif;"><span style="">, so you don’t have to manually place it there.</span></span></li>
		<li><span style="sans-serif;"><span style="">NOTE: If you build your mod without making any changes to the code, the copy will not happen. If you want to force it to copy, manually delete your mod’s .dll file from </span></span><em><span style="sans-serif;"><span style="">BepInEx/plugins</span></span></em><span style="sans-serif;"><span style="">, make a small change to your code like adding a comment, then build it.</span></span></li>
	</ul>
	</li>
</ol>
<p><span style="sans-serif;"><span style="">               <img src="https://lh7-us.googleusercontent.com/docsz/AD_4nXdooCDFK3_oTqKTOB8agimoQ-JlbjmoBnIWYiWPbnckMvi1rNtN-IAOe9tnYIKAA9z8VebJQ51Aph8Aiqie3MhOIdoMOeStgoqvU68Ud3O-n2ZJNgkHDHy_6GyExCgUAVVDRDZBgBDcJCs_KDst71ZY6BTn?key=ZeeQQF-N6Z5fDy75A55JAA" width="429" height="446" alt="AD_4nXdooCDFK3_oTqKTOB8agimoQ-JlbjmoBnIWYiWPbnckMvi1rNtN-IAOe9tnYIKAA9z8VebJQ51Aph8Aiqie3MhOIdoMOeStgoqvU68Ud3O-n2ZJNgkHDHy_6GyExCgUAVVDRDZBgBDcJCs_KDst71ZY6BTn?key=ZeeQQF-N6Z5fDy75A55JAA"></span></span></p>
<p><br></p>
<p><span style="sans-serif;"><span style="font-size: 15pt;"><u>Step 3.1, Adding references to .csproj file:</u></span></span></p>
<p><span style="sans-serif;"><span style="">We need to add some references so that classes in the EFT source code as well as some helper SPT classes can be referenced in your mod. Drakia has a convenient list of starting references, so we are going to add those. Do note that these are not </span></span><em><span style="sans-serif;"><span style="">all</span></span></em><span style="sans-serif;"><span style=""> the refs that you can use. You can reference any .dll file in </span></span><em><span style="sans-serif;"><span style="">EscapeFromTarkov_Data/Managed</span></span></em><span style="sans-serif;"><span style="">, so feel free to add more if needed!</span></span></p>
<p><br></p>
<ol>
	<li><span style="sans-serif;"><span style="">Make sure your mod project is closed.</span></span></li>
	<li><span style="sans-serif;"><span style="">Navigate to </span></span><strong><em><span style="sans-serif;"><span style="">[your development SPT install]/Development/[your mod name]</span></span></em></strong><span style="sans-serif;"><span style="">, and open the </span></span><strong><span style="sans-serif;"><span style="">.csproj</span></span></strong><span style="sans-serif;"><span style=""> file with a text editor (Notepad is fine).</span></span></li>
	<li><span style="sans-serif;"><span style="">Scroll to the bottom of the file.</span></span></li>
</ol>
<p><em><span style="sans-serif;"><span style="">Above</span></span><strong><span style="sans-serif;"><span style=""> </span></span></strong><span style="sans-serif;"><span style="">the very last </span></span><strong><span style="sans-serif;"><span style="">&lt;/Project&gt;</span></span></strong><span style="sans-serif;"><span style=""> tag, paste the references from the link below. It should end up being the last </span></span><strong><span style="sans-serif;"><span style="">&lt;ItemGroup&gt;</span></span></strong><span style="sans-serif;"><span style=""> tag, and should not be nested in any other tags except the </span></span><strong><span style="sans-serif;"><span style="">&lt;Project&gt;</span></span></strong><span style="sans-serif;"><span style=""> tag itself.</span></span></em></p>
<ol>
	<li><span style="sans-serif;"><span style="">Drakia’s refs: </span></span><a href="https://gist.github.com/DrakiaXYZ/2ad2aff959a70f466d3e1e7506ccdb9f"><span style="sans-serif;"><span style="">https://gist.github.com/DrakiaXYZ/2ad2aff959a70f466d3e1e7506ccdb9f</span></span></a><span style="sans-serif;"><span style=""> </span></span></li>
</ol>
<p><span style="sans-serif;"><span style="">       <img src="https://lh7-us.googleusercontent.com/docsz/AD_4nXeYE7gTgPLGHeaOR2P9SbyzPGInHPu3tEig1-TlwsDjLDZZS7i4k8dNDmBOUcY1Z51yTNL6zryk7sQIRKTe3UgWs-oHS6G1Ug6OarHdq1vQCiqQrKryX6NFy1nz7C9OXGoYz3X-dKndT4mxegbui4ffeUAP?key=ZeeQQF-N6Z5fDy75A55JAA" width="724" height="276" alt="AD_4nXeYE7gTgPLGHeaOR2P9SbyzPGInHPu3tEig1-TlwsDjLDZZS7i4k8dNDmBOUcY1Z51yTNL6zryk7sQIRKTe3UgWs-oHS6G1Ug6OarHdq1vQCiqQrKryX6NFy1nz7C9OXGoYz3X-dKndT4mxegbui4ffeUAP?key=ZeeQQF-N6Z5fDy75A55JAA"></span></span></p>
<p><br></p>

<p><span style="sans-serif;"><span style="font-size: 15pt;"><u>Step 4, Start coding!</u></span></span></p>
<ol>
	<li><span style="sans-serif;"><span style="">Head to this repo </span></span><a href="https://github.com/Jehree/SPT-Client-Mod-Examples"><span style="sans-serif;"><span style="">https://github.com/Jehree/SPT-Client-Mod-Examples</span></span></a><span style="sans-serif;"><span style=""> and use the examples there to get your hands dirty!</span></span></li>
	<li><span style="sans-serif;"><span style="">Once you’re ready to test, go to </span></span><strong><span style="sans-serif;"><span style="">Build &gt; Build Solution</span></span></strong><span style="sans-serif;"><span style=""> or press </span></span><strong><span style="sans-serif;"><span style="">F6</span></span></strong><span style="sans-serif;"><span style=""> to build your mod. It should be automatically copied into</span></span><em><span style="sans-serif;"><span style=""> BepInEx/plugins</span></span></em><span style="sans-serif;"><span style="">, so all you should have to do is build and launch the game to test.</span></span></li>
	<li><span style="sans-serif;"><span style="">Have fun!</span></span></li>
</ol>
<p><br></p>
<p><br></p>
<p><span style="sans-serif;"><span style="font-size: 15pt;"><u>Credit to the cool peeps:</u></span></span></p>
<p><span style="sans-serif;"><span style="">To those who have helped me learn all this shiz and gave me feedback on this doc, you guys ROCK. Thank you so much!</span></span></p>
<ul>
	<li><span style="sans-serif;"><span style="">DrakiaXYZ</span></span></li>
	<li><span style="sans-serif;"><span style="">Cj</span></span></li>
	<li><span style="sans-serif;"><span style="">Arys</span></span></li>
	<li><span style="sans-serif;"><span style="">Kiki</span></span></li>
	<li><span style="sans-serif;"><span style="">mpstark</span></span></li>
	<li><span style="sans-serif;"><span style="">Tyfon</span></span></li>
</ul>