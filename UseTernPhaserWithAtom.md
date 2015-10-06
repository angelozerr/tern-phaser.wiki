# Use tern-phaser with Atom

This little guide will show you how to use the tern-phaser plugin with Atom.
 
# Installing tern
 
The first thing that you need to ensure is that you have [Node.js](https://nodejs.org/) installed on your computer. You can download it on [Node.js](https://nodejs.org/) page.
 
This will give you access to npm as well, a handy package manager for js libraries and plugins. It allows you to download install all sorts of packages from the command prompt.
 
Once Node.js has finished installing, we have a few commands to call from the command prompt. On windows, you can access the command line need to press the Windows R key combination, type `cmd` and press enter.
 
![Open cmd](images/UseTernPhaserWithAtomOpenCmd.png)
 
Then we need to install a few packages. First, there is tern, the JS analyzer that the tern-phaser plugin uses. In the command line tool, type `npm install tern` and press enter. Npm will take care of the install for you, it will just take a moment.
 
![npm install](images/UseTernPhaserWithAtomNpmInstallTern.png)
 
We then need the tern-phaser plugin to be installed where the tern package has been put. You can let windows find the folder for you by typing `npm install -g tern-phaser` in the command prompt and pressing enter.
 
![npm install](images/UseTernPhaserWithAtomNpmInstallTernG.png)
 
# The manual route
 
If the automatic install doesn't work, you'll have to go navigate to the tern install folder manually from the command prompt. To change the folder the command prompt is in, you need to type cd (current directory) followed by the path you want to reach. By default, tern should be installed to `C:\Users\YourName\AppData\Roaming\npm\node_modules`.
 
In the command prompt, you then have to enter `cd C:\Users\YourName\AppData\Roaming\npm\node_modules`. Note that you can copy the path from windows and paste it in the command prompt using the right mouse button (Ctrl V doesn't work by default).
 
![copy path](images/UseTernPhaserWithAtomCopyPath.png)
 
![paste path](images/UseTernPhaserWithAtomPastePath.png)
 
Once you got to the right folder, just type npm `install tern-phaser` and press enter.
 
![npm install tern-phaser](images/UseTernPhaserWithAtomNpmInstallTernPhaser.png)
 
# Using tern-phaser with Atom
 
Now, you have both tern and tern-phaser installed on your computer. Let's move to setting up atom to work with tern. There is no native integration of tern in atom. However, there is a plugin called atom-ternjs that works like a charm. We can install the package from the command line as well.
 
Either close and reopen the command prompt or navigate back to your root folder with the following command: `cd C:\Users\YourName`.
 
Then, to call the `Atom Package Manager`, you need to use the apm command. Type `apm install atom-ternjs` and press enter. This will add this package to atom for you. To use tern with your project, you just need to have a tern configuration file. [Atom-ternjs](https://github.com/tststs/atom-ternjs) can create a basic config file for you. In Atom, you first need to have at least one javascript file loaded. Then, go to `Packages -> Atom ternjs -> Configure project`
 
![Atom - Configure project](images/UseTernPhaserWithAtomConfigureProject.png)
 
You can set some parameters in the newly opened tab and click on save and restart server. This will create a new `.tern-project` file in your project folder. We still need to tell it to use the phaser plugin. You just have to add `phaser` in the plugins section. Here's the content of my .tern-project file:

```json
{
  "ecmaVersion": 5,
  "libs": ["browser"],
  "plugins": {
    "phaser": {}
  }
}
```
 
![.tern-project](images/UseTernPhaserWithAtomTernProject.png)
 
Just go to `Packages -> Atom Ternjs -> Restart server`. If you don't get any error, you're good to go! Note that having a phaser.js file next to your `.tern-project` file can prevent tern from working.
 
![Tern phaser completion](images/UseTernPhaserWithAtomCompletion.png)
 
And voila, you can now enjoy full auto completion for Phaser in Atom!