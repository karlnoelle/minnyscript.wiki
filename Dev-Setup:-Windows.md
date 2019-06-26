# Visual Studio Code for Windows
Visit https://code.visualstudio.com/ and click Download for Windows  
Run the installer executable.
* Use the defaults until you get to “Select Additional Tasks”. Here you might find it useful to enable the following options:  
☒ Add “Open with Code” action to Windows Explorer file context menu  
☒ Add “Open with Code” action to Windows Explorer directory context menu

# Git+Bash for Windows
Visit https://git-scm.com/download/win to start the download.  
Run the installer executable.
* Choose the defaults until you get to “**Choosing the default editor used by Git**”. Here you might want to choose “Use Visual Studio Code as Git’s default editor”.
* For “**Adjusting your PATH environment**”, any of the options are fine but the most useful option is “Use Git and optional Unix tools from the Command Prompt”, which also comes with a warning you can safely ignore.
* For “**Choosing HTTPS transport backend**”, use the default.
* For “**Configuring the line editing conventions**”, choose “Checkout as-is, commit Unix-style line endings”.
* The remaining defaults should be sufficient.

When using Git from the command line in Windows, all your git commands need to be typed inside the git-bash shell, not a regular Windows command prompt. The easiest way to do this is to select a folder in Windows Explorer, right click and in the popup context menu choose “Git Bash Here”.

# NodeJS for Windows
Visit https://nodejs.org/en/ and click on the **LTS** download, not the **Current** download.  
Run the installer executable.
* Choose the default options, particularly the option to “Add to PATH”.

After installation, if you open a new git-bash shell or a Windows Command Prompt, both node and npm are in your PATH:  
```
C:\>node --version
v10.16.0
  
C:\>npm --version
6.9.0
```
