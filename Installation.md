## Installation

Copy the `addons/` directory to your project. This plugin requires some .dll dependencies which are delivered in the `addons/YarnDonut/Runtime/DLLs` directory. In order to compile your project with YarnDonut, add the following line to your Godot Mono project's `.csproj` file somewhere inside the `<Project>` tag (but not inside an ItemGroup or PropertyGroup) 

`  <Import Project="addons\YarnDonut\YarnDonut.props" />`

This will add references to all of YarnDonut's dependencies to your C# project. 

Build your Godot project's C# solution, and then enable the plugin in Project > Project Settings > Plugins, checking Enabled next to YarnDonut. One aspect to be aware of in Godot is that if the C# code for a plugin is not built when you open the Godot editor, the plugin in question will be automatically disabled, and you must re-enable it manually after building. 