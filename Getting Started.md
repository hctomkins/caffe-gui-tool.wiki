Assuming you have finished the installation and setup instructions, your network is now ready to to be created. 

**Saving**
The first thing to do is to save a new blender file that contains your network-to-be. Hit file --> save, and drop it in the folder you want. CGT handles training and logging of multiple networks/experiments inside a single .blend file, so generally speaking I use one .blend file for every project.

**Creating a network**
Firstly, make sure you are on the correct node type(Left hand arrow), Then hit the New button. You can rename the node tree this creates if you wish by clicking on its name. **Make sure you click the 'F' toggle** don't ask, but do it! Otherwise you may lose your network next time you open the .blend file.
![Treeinfo](https://dl.dropboxusercontent.com/u/10860244/CGT/Selection_028.png)

**Essentials**
* It's a good idea to run blender from the terminal rather than double clicking. You will see any errors better, and it's pretty important if you plan on using the CGT-caffe plotting tools.
* To add a new node to your network hit Shift+A
* Hit Shift+D to duplicate a node
* Hit B, and you can box select multiple nodes
* All networks need a Solver node, and at least one Data node. What you put in between them is up to you.
* Make sure you fill out the configuration data path in the solver node - this is where your .prototxt(s) will get saved.
* Make sure you fill out the caffe tools folder in the solver node. This is the path to your caffe executable, and is needed for generating the .sh script
* Data nodes have an include_in parameter - Keep this at BOTH unless you want to get wacky. You can have both a train path and a test path in a single node if you use BOTH.
* A lot of Nodes have an 'Extra Parameters' checkbox. This allows you to change the learning rate and decay multipliers for the weights and biases. Generally speaking you only need this for Convolutional and Fully connected nodes. Its set to a pretty standard value by default.

When you have drawn your network, and want to make it into a protoxt hit spacebar and start typing 'Create protoxt only'. Click create prototxt only. For more info on usage, plotting, and integration see [[IO and Integration|IO and Integration]]