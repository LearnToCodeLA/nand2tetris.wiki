# Test HDL files remotely

* Develop on a chromebook or obscure OS?
* Want to test hdl files like a 1337 hacker?
* Don't want to install java locally?

![](http://i.giphy.com/djV37d8hjkl7a.gif)


**Run the hardware simulator... in the cloud!**

I've been using [cloud9](http://c9.io) for cloud development, and since it has java pre-configured, it's easy to run the nand2tetris software. 

###About cloud9
The first environment is private, but subsequent environments be open to the public unless you pay for a premium account. I don't usually keep any personal data or private keys on there, just to be safe.

Other similar providers like [Koding](https://koding.com/) may work too - I haven't tried.

###What works
* Hardware simulator works, using command line to compare hdl files to test scripts. This doesn't have all the features of the GUI but might be enough debug.
* Other tools are untested

###Get set up
1. Sign up for cloud9 account 
2. Create a workspace. If this is your first, I suggest the "custom" template with a private workspace.
3. In your new workspace, open a new terminal tab (⌥t on a mac)
4. Java should be pre-installed: `java -version`
5. Download & extract software: `wget http://www.nand2tetris.org/software/nand2tetris.zip && unzip nand2tetris.zip`
6. Follow the command-line usage instructions at [nand2tetris.org/software.php](http://www.nand2tetris.org/software.php).

For example, use this syntax to test the "And" gate: 

      sh ~/workspace/nand2tetris/tools/HardwareSimulator.sh ~/workspace/nand2tetris/projects/01/And.tst
