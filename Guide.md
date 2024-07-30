**This page is a dump for backup purposes, I recommend viewing the guide here instead: https://hub.sp-tarkov.com/doc/entry-edit/89-client-modding-quick-start-guide/**
<p><span style="font-size: 14pt;"><br></span></p>

<p><span>In order to write client mods for SPT (or any other Unity game with BepInEx) you will need to know how to program in C#. See the resources section to get started if you are new to programming.</span></p>

<p><span><span style="font-size: 15pt;"><u>Resources:</u></span></p>
<ul>
	<li><span>C# Learning resource:</span><a href="https://dotnet.microsoft.com/en-us/learn/csharp"><span> </span><span>https://dotnet.microsoft.com/en-us/learn/csharp</span></a><span> </span></li>
	<li><span>BepInEx docs:</span><a href="https://docs.bepinex.dev/"><span> </span><span>https://docs.bepinex.dev/</span></a><span> </span></li>
	<li><span>Harmony 2 docs:</span><a href="https://harmony.pardeike.net/articles/intro.html"><span> </span><span>https://harmony.pardeike.net/articles/intro.html</span></a></li>
	<li><span>Client mod examples repo: </span><a href="https://github.com/Jehree/SPT-Client-Mod-Examples"><span>https://github.com/Jehree/SPT-Client-Mod-Examples</span></a><span> </span></li>
</ul>
<p><br></p>
<p><span><span style="font-size: 15pt;"><u>Step 0, Installing needed programs:</u></span></p>
<ol>
	<li><span>Install Visual Studio: </span><a href="https://visualstudio.microsoft.com/"><span>https://visualstudio.microsoft.com/</span></a>
	<ul>
		<li><span>Click </span><strong><span>Download Visual Studio</span></strong><span>.</span></li>
		<li><span>Once the installer is downloaded, run it. Click </span><strong><span>Available</span></strong><span> at the top, then click </span><strong><span>Install</span></strong><span> under </span><strong><span>Visual Studio Community 2022</span></strong><span>.</span></li>
		<li><span>Scroll down under the </span><strong><span>Workloads</span></strong><span> tab until you see </span><strong><span>Game development with Unity</span></strong><span>. Check the box next to that workload, and click </span><strong><span>Install</span></strong><span> in the bottom right.</span></li>
	</ul>
	</li>
	<li><span>Install .NET 8.0 SDK: </span><a href="https://dotnet.microsoft.com/en-us/download/dotnet/8.0"><span>https://dotnet.microsoft.com/en-us/download/dotnet/8.0</span></a><span> </span></li>
	<li><span>Install dnSpy: </span><a href="https://github.com/dnSpyEx/dnSpy/releases"><span>https://github.com/dnSpyEx/dnSpy/releases</span></a><span> </span>
	<ul>
		<li><span>Choose the latest stable release (should be at the top of the page linked above)</span></li>
		<li><span>Scroll to the bottom of that release to the </span><strong><span>Assets</span></strong><span> section, and select either </span><strong><span>dn-spy-net-win32.zip</span></strong><span> or </span><strong><span>dn-spy-net-win64.zip</span></strong><span> depending on your system.</span></li>
		<li><span>Create a folder on your C:Drive called dnSpy, then drag the contents of the zip you downloaded into that folder.</span></li>
		<li><span>Optionally, right click </span><strong><span>dnSpy.exe</span></strong><span> and create a shortcut, then place it on your desktop.</span></li>
	</ul>
	</li>
</ol>
<p><br></p>
<p><span><span style="font-size: 15pt;"><u>Step 1, SPT development install setup:</u></span></p>
<ol>
	<li><span>Create a fresh SPT install to use for development.</span>
	<ul>
		<li><span>SPT installer page: </span><a href="https://hub.sp-tarkov.com/files/file/672-spt-installer/">SPT-INSTALLER</a></li>
	</ul>
	</li>
	<li><span>Create a Development folder to hold your mod projects in the root directory of your new SPT install (Ex: [your development SPT install]/Development).</span>
	<ul>
		<li><span>Doing this is nice because when it is time to update your mod to a new SPT version, you can just paste the whole Development folder into that install and get to work without needing to update reference paths, etc. (thank Drakia for the idea!)</span></li>
	</ul>
	</li>
	<li><span>Install Unity Explorer, head to this link: </span><a href="https://github.com/sinai-dev/UnityExplorer"><span>https://github.com/sinai-dev/UnityExplorer</span></a><span> and download the </span><strong><span>Mono</span></strong><span> version of </span><strong><span>BIE 5.X</span></strong><span>. Install it like any other client mod.</span></li>
	<li><span>Navigate to </span><strong><span>[your development SPT install]/BepInEx/config</span></strong><span> and open </span><strong><span>BepInEx.cfg</span></strong><span>, set </span><strong><span>LogChannels = all</span></strong><span> and </span><strong><span>Enabled = true</span></strong><span>. This will cause the BepInEx console to launch when you launch SPT. All logging done in your mod will appear in this console.</span></li>
</ol>
<p><br></p>
<p><span><span style="font-size: 15pt;"><u>Step 2, Export Assembly-CSharp.dll file to view Tarkov’s decompiled source:<p><span>We do this so we can study the Tarkov source code to see what we may want to change, as well as where to change it. I suggest creating a Visual Studio project to contain the decompiled source. Fortunately, dnSpy has the ability to do this for us!</span></p>
<p><br></p>
<ol>
	<li><span>Create a folder to store your decompiled source. I suggest naming it after the SPT version the source is for, to differentiate it from future assemblies you decompile when SPT updates to a new EFT client version. (Ex: SPT380_assembly)</span></li>
	<li><span>Open dnSpy with the shortcut we created earlier.</span></li>
	<li><span>Go to </span><strong><span>File &gt; Open</span></strong><span> and navigate to this path: </span><strong><em><span>[your development SPT install]/EscapeFromTarkov_Data/Managed</span></em></strong><span>,</span><strong><span> </span></strong><span>select the </span><strong><span>Assembly-CSharp.dll </span></strong><span>file and click </span><strong><span>Open</span></strong><span>.</span></li>
	<li><span>Once the Assembly-CSharp.dll file is open, you should see it in dnSpy. You can look through the code inside dnSpy if you prefer, but I suggest creating a Visual Studio project to hold it. You can do so by going to </span><strong><span>File &gt; Export to Project…</span></strong><span> then selecting the folder we created in step 1.</span></li>
	<li><span>Open the project! Run </span><strong><span>Assembly-CSharp.sln</span></strong><span> in the project folder dnSpy created to do so.</span></li>
</ol>
<p><br></p>
<p><span>You can use </span><strong><span>CTRL + Shift + F</span></strong><span> to search the entire solution for code. Go ahead and try and search for something like “Jump” or “Door” to see what you can dig up!</span></p>
<p><br></p>
<p><span><span style="font-size: 15pt;"><u>Step 3, Visual Studio mod project setup:</u></span></p>
<ol>
	<li><span>Open Visual Studio, head to </span><strong><span>File &gt; New &gt; Project</span></strong><span>.</span></li>
	<li><span>Select </span><strong><span>Class Library (.NET Framework)</span></strong><span>. Make sure it is the one for </span><strong><span>C# development</span></strong><span>.</span></li>
	<li><span>Set the </span><strong><span>Project name</span></strong><span> to the name of your mod (this can be a little annoying to change later, FYI).</span></li>
	<li><span>Set the </span><strong><span>Location</span></strong><span> to the path to the Development folder you just created.</span></li>
	<li><span>Check the </span><strong><span>Place solution and project in same directory</span></strong><span> box.</span></li>
	<li><span>Set the </span><strong><span>Framework</span></strong><span> to </span><strong><span>.NET Framework 4.7.1</span></strong><span>, click </span><strong><span>Create</span></strong><span> in the bottom right.</span></li>
	<li><span>Rename the single </span><strong><span>.cs</span></strong><span> file in your project to </span><strong><span>Plugin.cs</span></strong><span>, and create a </span><strong><span>Patches</span></strong><span> folder.</span></li>
	<li><span>Double click </span><strong><span>Properties</span></strong><span> on the left in the </span><strong><span>Solution Explorer</span></strong><span> area, and click on </span><strong><span>Build Events</span></strong><span>.</span></li>
	<li><span>Paste the command below into the </span><strong><span>Post-build event command line: </span></strong><span>box, and set </span><strong><span>Run the post build event:</span></strong><span> to </span><strong><span>Always</span></strong><span>.</span>
	<ul>
		<li><span>Command: </span><em><span>copy "$(TargetPath)" "$(ProjectDir)\..\..\BepInEx\plugins\$(TargetFileName)"</span></em></li>
		<li><span>Why do this?: This will automatically copy your mod’s .dll file into BepInEx/plugins when you build it with </span><strong><span>Build &gt; Build Solution</span></strong><span>, so you don’t have to manually place it there.</span></li>
		<li><span>NOTE: If you build your mod without making any changes to the code, the copy will not happen. If you want to force it to copy, manually delete your mod’s .dll file from </span><em><span>BepInEx/plugins</span></em><span>, make a small change to your code like adding a comment, then build it.</span></li>
	</ul>
	</li>
</ol>
<p><span>               <img src="https://lh7-us.googleusercontent.com/docsz/AD_4nXdooCDFK3_oTqKTOB8agimoQ-JlbjmoBnIWYiWPbnckMvi1rNtN-IAOe9tnYIKAA9z8VebJQ51Aph8Aiqie3MhOIdoMOeStgoqvU68Ud3O-n2ZJNgkHDHy_6GyExCgUAVVDRDZBgBDcJCs_KDst71ZY6BTn?key=ZeeQQF-N6Z5fDy75A55JAA" width="429" height="446" alt="AD_4nXdooCDFK3_oTqKTOB8agimoQ-JlbjmoBnIWYiWPbnckMvi1rNtN-IAOe9tnYIKAA9z8VebJQ51Aph8Aiqie3MhOIdoMOeStgoqvU68Ud3O-n2ZJNgkHDHy_6GyExCgUAVVDRDZBgBDcJCs_KDst71ZY6BTn?key=ZeeQQF-N6Z5fDy75A55JAA"></span></p>
<p><br></p>
<p><span><span style="font-size: 15pt;"><u>Step 3.1, Adding references to .csproj file:</u></span></p>
<p><span>We need to add some references so that classes in the EFT source code as well as some helper SPT classes can be referenced in your mod. Drakia has a convenient list of starting references, so we are going to add those. Do note that these are not </span><em><span>all</span></em><span> the refs that you can use. You can reference any .dll file in </span><em><span>EscapeFromTarkov_Data/Managed</span></em><span>, so feel free to add more if needed!</span></p>
<p><br></p>
<ol>
	<li><span>Make sure your mod project is closed.</span></li>
	<li><span>Navigate to </span><strong><em><span>[your development SPT install]/Development/[your mod name]</span></em></strong><span>, and open the </span><strong><span>.csproj</span></strong><span> file with a text editor (Notepad is fine).</span></li>
	<li><span>Scroll to the bottom of the file.</span></li>
</ol>
<p><em><span>Above</span><strong><span> </span></strong><span>the very last </span><strong><span>&lt;/Project&gt;</span></strong><span> tag, paste the references from the link below. It should end up being the last </span><strong><span>&lt;ItemGroup&gt;</span></strong><span> tag, and should not be nested in any other tags except the </span><strong><span>&lt;Project&gt;</span></strong><span> tag itself.</span></em></p>
<ol>
	<li><span>Drakia’s refs: </span><a href="https://gist.github.com/DrakiaXYZ/2ad2aff959a70f466d3e1e7506ccdb9f"><span>https://gist.github.com/DrakiaXYZ/2ad2aff959a70f466d3e1e7506ccdb9f</span></a><span> </span></li>
</ol>
<p><span>       <img src="https://lh7-us.googleusercontent.com/docsz/AD_4nXeYE7gTgPLGHeaOR2P9SbyzPGInHPu3tEig1-TlwsDjLDZZS7i4k8dNDmBOUcY1Z51yTNL6zryk7sQIRKTe3UgWs-oHS6G1Ug6OarHdq1vQCiqQrKryX6NFy1nz7C9OXGoYz3X-dKndT4mxegbui4ffeUAP?key=ZeeQQF-N6Z5fDy75A55JAA" width="724" height="276" alt="AD_4nXeYE7gTgPLGHeaOR2P9SbyzPGInHPu3tEig1-TlwsDjLDZZS7i4k8dNDmBOUcY1Z51yTNL6zryk7sQIRKTe3UgWs-oHS6G1Ug6OarHdq1vQCiqQrKryX6NFy1nz7C9OXGoYz3X-dKndT4mxegbui4ffeUAP?key=ZeeQQF-N6Z5fDy75A55JAA"></span></p>
<p><br></p>

<p><span><span style="font-size: 15pt;"><u>Step 4, Start coding!</u></span></p>
<ol>
	<li><span>Head to this repo </span><a href="https://github.com/Jehree/SPT-Client-Mod-Examples"><span>https://github.com/Jehree/SPT-Client-Mod-Examples</span></a><span> and use the examples there to get your hands dirty!</span></li>
	<li><span>Once you’re ready to test, go to </span><strong><span>Build &gt; Build Solution</span></strong><span> or press </span><strong><span>F6</span></strong><span> to build your mod. It should be automatically copied into</span><em><span> BepInEx/plugins</span></em><span>, so all you should have to do is build and launch the game to test.</span></li>
	<li><span>Have fun!</span></li>
</ol>
<p><br></p>
<p><br></p>
<p><span><span style="font-size: 15pt;"><u>Credit to the cool peeps:</u></span></p>
<p><span>To those who have helped me learn all this shiz and gave me feedback on this doc, you guys ROCK. Thank you so much!</span></p>
<ul>
	<li><span>DrakiaXYZ</span></li>
	<li><span>Cj</span></li>
	<li><span>Arys</span></li>
	<li><span>Kiki</span></li>
	<li><span>mpstark</span></li>
	<li><span>Tyfon</span></li>
</ul>