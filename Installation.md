The easiest way to install this project is to use the ToolboxToolbox.  To do that, first get the ToolboxToolbox set up on your system. Instructions are here: https://github.com/ToolboxHub/ToolboxToolbox.

Then check out this repository and put it somewhere on your system.

Then you will need to copy the the local hook template file contained in the IBIOColorDetect project (it's in the configuration subfolder, called `IBIOColorDetectLocalHookTemplate.m` into your ToolboxToolbox local hooks folder (this is typically in a subdirectory of whatever Matlab returns from the userpath command, called localToolboxHooks).  Rename the template file `IBIOColorDetectLocalHook.m`, and edit.  You need to change the variable projectBaseDir to point to where you have put the IBIOColorDetect directory on your computer, and change the `outputBaseDir` variable to point to where you'd like project output to get written on your system.  The latter should be outside of the folder that contains the IBIOColorDetect repository.

Once you have the ToolboxToolbox installed and have copied and edited the local hook, you should be able to type
```
tbUseProject('IBIOColorDetect');
```
at the Matlab prompt, and everything you need should just happen.

If you do not want to install the ToolboxToolbox, you'll need to get and install a set of Matlab toolboxes that are available on gitHub, and then set the path and preferences appropriately.  You can look the file in this respository, `configuration/IBIOColorDetect.json`, to get a list of the toolboxes you need, and then look at the local hook template described above for what else you need to set up.  We recommend the ToolboxToolbox approach, but if you want to do it manually and get stuck, let us know and we'll try to help.

As a test, once you think you have the project installed, try running `t_colorGaborScene`.  It should run and produce various images of a color Gabor patch as well as the cone isomerizations that the patch results in.   