# User Guide

This User Guide will describe in detail the functionalities of the Food Process App.
The App follows the pipeline principle where processes, ingredients, and products are declared as nodes. These nodes are connected via edges demonstrating the flow from the beginning as ingredient, to its processing and the output as a product.

## Structure of the User Interface
The food process app consists of three parts, on the left side is the main menu, in the middle is the canvas area to create food processes. 
On the right side is the settings view for nodes, which is changing according to the specific nodes you choose.  


![Screenshot 2023-01-25 134647](https://user-images.githubusercontent.com/10764035/214567197-9c00dcd7-6c02-4dbc-8e3e-f7b4380f0f37.jpg)

_Figure 1_ Start screen of the food process lab app


## Main Menu
The Main menu has the following features: 
- Description of Metadata
- Settings
- Node repository 
- Send to API
- Save
- Load

### Metadata menu 

Users can provide within the metadata menu detailed information such as:
- Workflow Name
- Author
- Reference
- Process detailed description   

![Screenshot 2023-01-25 135842](https://user-images.githubusercontent.com/10764035/214569646-d3b54fc7-01c6-4f45-9930-ed585fa119ce.jpg)


### Settings

In Settings, users can upload custom ingredients files, which then can use to add new ingredients.
![Screenshot 2023-01-25 135903](https://user-images.githubusercontent.com/10764035/214572234-4c4a4bb5-61fd-4e12-b79b-bb8193a3613a.jpg)

### Nodes 
Nodes can be dragged and dropped on the canvas. The nodes can then be connected via edges to demonstrate the relation between each node.   
![Screenshot 2023-01-25 135903](https://user-images.githubusercontent.com/10764035/214572234-4c4a4bb5-61fd-4e12-b79b-bb8193a3613a.jpg)

#### Ingredients Node

In the Ingredients Node, multiple ingredients can be defined by the user. The ingredients can be selected via our default set of ingredients or FoodOn Terms. The purpose of the ingredient node is to specify the start amount or fraction of each ingredient ending up in the food product.

![Screenshot 2023-01-25 135157](https://user-images.githubusercontent.com/10764035/214568174-d45ac3ca-d631-460e-86fb-109ad09bef0a.jpg)

#### Product Node
The Product Node is automatically filled out and has the same description as the workflow name. 

![Screenshot 2023-01-25 135137](https://user-images.githubusercontent.com/10764035/214568171-4689af83-f036-441c-a329-9f1c7fd2d47d.jpg)


#### Process Nodes
These Nodes can be used to describe a Food Process, such as mixing or heating with its physical parameters. The User can add additional input and outputs to each of the nodes.
  
Within the Node the following metadata can be entered: 

Name:
- Predefined list for Processes 
Duration: 
- Time of the process (sec, min, h)

Parameter:
- Physical Process parameter which can be relevant for the 

Further Parameter:
- Provide the user the possibility to add additional parameters which can be relevant for the processing step

![grafik](https://user-images.githubusercontent.com/10764035/214569061-e5c1f564-0631-43cc-883f-d6ea4105d747.png)


#### Sub Workflow Node

Some processes in a production cycle can be the same for various food products. Users can add connections to repetitive process workflows with this node. 
To do that, it is necessary that the user creates their subprocess with the app. Download the JSON and upload the subprocess in the workflow.

![Screenshot 2023-01-25 135118](https://user-images.githubusercontent.com/10764035/214568169-55cc7978-b862-4f86-83ef-66d473e4e492.jpg)

