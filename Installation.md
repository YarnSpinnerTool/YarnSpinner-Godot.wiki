## Installation

Copy the `addons/` directorys to your project. This plugin requires some .dll dependencies which are delivered in the `addons/YarnDonut/Runtime/DLLs` directory. In order to compile your project with YarnDonut, add the package references from [this project's csproj file](https://github.com/dogboydog/YarnDonut/blob/develop/YarnDonut.csproj#L18) to your Godot Mono project's `.csproj` file.

Build your Godot project's C# solution, and then enable the plugin in Project > Project Settings > Plugins, checking Enabled next to YarnDonut. One aspect to be aware of in the Godot plugin system design is that if the C# code for a plugin is not built when you open the Godot editor, the plugin in question will be automatically disabled, and you must re-enable it manually after building. 