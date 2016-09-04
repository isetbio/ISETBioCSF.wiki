The easiest way to install this project is to use the ToolboxToolbox.  To do that, see the instructions here: https://github.com/ToolboxHub/ToolboxToolbox.

Then you will need to copy the the local hook template file contained in the IBIOColorDetect project (it's in the configuration subfolder, called IBIOColorDetectLocalHookTemplate.m into your ToolboxToolbox local hooks folder (this is typically in a subdirectory of whatever Matlab returns from the userpath command, called localToolboxHooks).  Rename the template file IBIOColorDetect, and then rename the outputBaseDir variable to point to where you'd like project output to get written on your system.  This should be outside of the IBIOColorDetect repository.

Once you have the ToolboxToolbox installed and have copied and edited the local hook, you should be able to type
```
tbUse('IBIOColorDetect');
```
at the Matlab prompt, and everything you need will just happen.

If you do not want to load the ToolboxToolbox, you'll need to get and install a set of Matlab toolboxes that are available on gitHub, and then set the path and preferences appropriately.  You can look the file configuration/IBIOColorDetect.json file to get a list of the toolboxes you need, and then at the local hook template described above for what else you need to set up.  We recommend the ToolboxToolbox approach, but if you want to do it manually and get stuck, let us know and we'll try to help.  