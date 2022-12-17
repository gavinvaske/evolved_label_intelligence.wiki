# Description

### Fixing issue on Windows
Two things cause this issue
  1) Python is not installed and/or the python command is not set set
  2) the Visual Studio Build Tools are not installed which some npm dependencies rely on

The fix for this issue is to install python, make sure it set so running `python -v` in a terminal works. As well as installing Visual Studio Build Tools.

All of these steps can be done automatically for you, during the installation of NodeJs V16+. After downloading the nodeJs installer from their website and opening it, one of the steps during the installation asked if you want to `Automatically install the necessary Tools. Note4 that this will also install Chocolatey. The script will pop-up in a new window after the installation completes.` - this option IS NOT selected by default, you MUST check this box! Selecting this box will result in Python and Visual Studio Build tools being installed for you and IS HIGHLY RECOMMENDED. This will fix that issue.


### Fixing issue on MacOS
On a brand new mac computer running MacOS 13.0.1 (Ventura), an issue with running this project was encountered.

This issue occurred when attempting to run the command `npm install`. This command would throw an error complaining about commands which failed within a `node-gyp` library. The errors would also specify `python: command not found`.

The issue is as stated, python is not a command that is recognized in your terminal, you need to **(1)** install python (version 3.7+) and **(2)** point the `python` command to that installed version.

An easy step-by-step guide for doing this can be found here: https://dev.to/malwarebo/how-to-set-python3-as-a-default-python-version-on-mac-4jjf

After following that guide, closing ALL terminal windows, and opening a new one, you should now see a version of python after running the command `python -v`. If you see a version, you're done 🎊. If not, you may have missed a step somewhere.

Now you can now safely uninstall your `node_modules/` and `package-lock.json` in your project and run the command `npm install` again, it should work just fine now (hopefully 😉)

### Bonus Info

The library `xml2json` found in this repos `package.json` uses `node-gyp` as a dependency and so that is why we see this node-gyp issue even though this repo doesn't directly rely upon it.