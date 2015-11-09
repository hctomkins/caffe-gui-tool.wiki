Assuming you have read the getting started and installation, you have now had a stab at adding some nodes, and building them into an appropriate network. The location of CGT's controls isn't immediately obvious - they are hiding in the properties bar of the node editor, and the graph editor. If it isn't visible hit 'N' while in either editor to bring them up.

 Collapse all the menus by clicking the little arrows next to them until you can see the caffe specific ones. The main set of controls are in the node editor, however graph related controls are in the graph editor panel.

![A](https://dl.dropboxusercontent.com/u/10860244/CGT/Selection_030.png)
![B](https://dl.dropboxusercontent.com/u/10860244/CGT/Selection_031.png)


# Node editor
These are all the caffe tools available in blender's node editor. For the graph-related tools, scroll down to the graph editor section.

## Run Caffe menu
This is the main set of tools for using CGT. Once you have built a network, assuming it is all connected up, hit 'Create Prototxt Only', and CGT will splurge out all the correctly formatted .prototxts to the Configuration directory in your solver node, along with the .sh script for running the solver.
All of the following options are designed for CGT's close caffe integration. These enable you to plot the loss of multiple networks inside blender, and save and load node trees from their performance data.
### Log folder
This is the folder in which all your experiment data will be stored. It is different from the solver configuration path in that every time you train a network with the CGT-caffe integration, it will store a *.cexp file in this directory. This file contains the performance graphs of the network, and a copy of the network itself.
### Filename
This will be appended to the beginning of the .cexp file stored when you run a current experiment with the caffe integration. It allows you to identify it when loading it in in future.
### Comment
This comment will be stored inside the .cexp file. When viewing the performance graphs of your network, this comment will be shown in the right-hand panel. It allows you to write detailed notes on a particular network, and keep track of what has been improved/changed.
### Train Solution
N.B. If you can help it run the blender executable from the terminal. It will let you monitor the caffe training process as it happens.
This will create the .prototxts for the solution, (I.E. Do the same thing as the create protoxt button), but also begin to train the solution on your computer. While doing this, it will constantly capture the networks performance data from stdout and write it into the .cexp file. At the same time, and most importantly, it will **plot the train and test loss in the graph editor.** If for some reason it won't let you click this button, make sure you hit the cancel training button first. Check the graph editor section for how to view these plots
### Cancel Training
Make sure you hit this button if you want to stop the network training - don't just hit ctrl+c! Otherwise you'll have multiple caffe processes hogging your computer. Be aware this will kill **all** currently running caffe processes.

## Load prototxt menu
This is pretty self explanatory. Fill in the path to the train/test prototxt, and the solver prototxt. If you want the data dimensions to be automatically loaded, fill in the path deploy prototxt too. The deploy path is optional. If not, just dial the dimensions into the data node manually, and dimensions will be automatically calculated for all the layers, layer-wise, from there. 

**Note** __*While the node tree selector says that the 'Loaded' tree is being displayed, it is not. You must still Manually select 'Loaded' from the trees for it to appear, despite the word loaded appearing in the tree name box.*__

The newly loaded prototxt node tree will appear under a tree named 'Loaded'. If you load a new tree in, any old tree named 'Loaded' will be renamed 'Loaded.00x'.

## Load experiment menu
Again pretty self explanatory, put the path to a .cexp file from a few experiments ago in here, and it will plot the experiments train/test error in the graph editor, along with loading the network into the node editor with the name you specify.
__**Note** If an error is thrown on clicking the load .cexp button, you may need to toggle and untoggle both the Load node tree button and the Load loss graphs button.__

# Graph editor
In the right hand panel of the graph editor, the comment entered for the currently trained network will be displayed. There is also a handy button to load the node tree that produced that particular loss curve into the node editor. This will reproduce a new node tree, identical to that which produced the curve, irrelevant of whether that tree has since been edited.
To select curves, you must click on one of them in the right-hand-side of the editor