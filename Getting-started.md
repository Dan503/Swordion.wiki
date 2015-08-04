##In this section

* <a href="#download">Download</a>
* <a href="#dependencies">Dependencies</a>
* <a href="#local-php-server">Local PHP server</a>
  * [[Installing the Easy PHP local server (PC only)|https://github.com/Dan503/Swordion/wiki/Getting-started#installing-the-easy-php-local-server-pc-only]]
  * [[Setting up a new project with EasyPHP|https://github.com/Dan503/Swordion/wiki/Getting-started#setting-up-a-new-project-with-easyphp]]
* <a href="#installing-image-magik">Installing Image Magik</a>
* <a href="#getting-grunt-and-sass-working">Getting Grunt and SASS working</a>
  * [[First time use|https://github.com/Dan503/Swordion/wiki/Getting-started#first-time-use]]
  * [[When starting work on someone elses project|https://github.com/Dan503/Swordion/wiki/Getting-started#when-starting-work-on-someone-elses-project]]
  * [[When returning to a project you have been working on|https://github.com/Dan503/Swordion/wiki/Getting-started#when-returning-to-a-project-you-have-been-working-on]]

## Download

Step one is to clone `https://github.com/Dan503/Swordion.git` or [[download|https://github.com/Dan503/Swordion/archive/master.zip]] a copy of Swordion onto your computer so you have a master copy that you can use in all future projects. You need the whole thing. After that, copy the Swordion files into the folder you want to build the site in. Use that copy as a base for your project.

---------------

## Dependencies

- Grunt
- SASS
- Local PHP server
- <a href="http://www.imagemagick.org/script/binary-releases.php">Image Magik</a> (for autospriting)

---------------

##Local PHP server

Install a local php server on your computer.

I use <a href="http://www.easyphp.org/">EasyPHP Devserver</a> with the <a href="http://www.easyphp.org/save-module-virtualhostsmanager-vc9-latest.php">Virtual Host Manager</a> plugin. Once you've got it working it's great... but it uses port 80 by default which can make the initial install difficult. You need to manually change it to a different port (I use port 8080) in the appache file. Right click easyPHP icon in bottom right corner of screen > Configuration > Apache. Then find/replace all occurances of ":80" with ":8080".

###Installing the Easy PHP local server (PC only)

1. Download it from <a href="http://www.easyphp.org/">The easy PHP website</a> (vc11 is preferable)
2. Open the program and right click the icon that appears in the bottom right corner of the screen.
3. Select configuration > apache
4. Replace all instances of `127.0.0.1:80` with `127.0.0.1:8080` then save the file
5. Download the <a href="http://www.easyphp.org/save-module-virtualhostsmanager-vc11-latest.php">virtual hosts manager</a> add on
6. I'd recomend dragging the program into your task bar for quick and easy access

###Setting up a new project with EasyPHP

1. right click the little EasyPHP icon in the bottom right of the screen again
2. click "administration"
3. click "add virtual host"
4. In the first text box that appears (under point 2) write the name of the projects (The name can only contain alpha-numeric characters, dots, underscores and hyphens. The name should all be in lowercase lettters)
5. Paste the path to the root folder of the project
6. Press "ok" (this action requires the program to have access to your hosts file, this may cause problems for you if your security settings don't allow this)
7. Click on the name of the project to take you to the localy hosted version of the site
8. Book mark the site for easy access

If you are on mac or you can't get EasyPHP to work, just Google "local php server" and you should find something that works for you pretty quick.

... lol "just google" are words that I probably shouldn't be putting in documentation :P

---------------

##Installing Image Magik

This is needed for the auto-sprite functionality. You will need to install Image Magic before doing the npm install into your project folder (don't worry I'm going through that next).

The instructions found on the <a href="http://www.imagemagick.org/script/binary-releases.php">Image Magik website</a> are pretty clear.

---------------

##Getting Grunt and SASS working

###First time use

0. Download and install <a href="http://rubyinstaller.org/">rubyinstaller</a> *if you are on PC*.
0. Download and Install <a href="http://nodejs.org/">Node.js</a>
0. Open Start menu
0. Run as administrator: "start command prompt with ruby"
5. set the project directory:
  0. Type `cd ` in the console
  0. Paste the project folder directory into the console (using right click menu)
    - eg: `cd C:\Users\username\Documents\projects\PROJECT_NAME\website`
  0. Press `enter/return`
0. Paste this into the console (including the line break at the end):

````````````
gem install sass
npm install -g grunt-cli
npm install
grunt

````````````

###When starting work on someone elses project

The grunt node_module files should never be placed in source control. It hinders the process of committing and updating if those files are in the repository. Instead the files should be downloaded and installed using npm:

First set the current directory to your project root folder as stated in point 5

```````
cd C:\Path\To\Your\Project\Root\Folder
```````

Then paste this into a ruby and nodeJS enabled console window:

```````
npm install -g grunt-cli
npm install
grunt

```````

###When returning to a project you have been working on

All you need to do is set the project directory (as stated in point 5) then paste this into the ruby enabled console:

```````
grunt

```````

For this I recommend creating a "grunt-start-up.txt" file that you keep in your root folder and *out of source control* (It would be different for everyone). This is an example of what you would put in it:

```````
cd C:\Users\username\Documents\projects\PROJECT_NAME\website
grunt

``````

Ensure that it has a line break at the end.

Now when you are returning to a project, all you need to do is a select-all, copy, then paste it into the console. It will instantly start running grunt for you :)