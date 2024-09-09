# Welcome to the DialogGraphWithXnodeAndLocalizaiton wiki!
The tool allows you to create a dialog of nodes using Localization, Xnode, XnodeGroups and SerializableCallback packages.
## Instalation
Install all dependencies before installation.
1. Install [Xnode](https://github.com/Siccity/xNode?tab=readme-ov-file)
2. Install [XnodeGroups](https://github.com/Siccity/xNodeGroups)
3. Install [SerializableCallback](https://github.com/Siccity/SerializableCallback)
4. [optional - it should install itself] Install Localization

Then you can proceed to install the tool:
1. Open Package Manager <br>
![01Instalation](./Images/Instalation/01.Instalation.png)
2. Select “Add package from git URL” options. <br>
![02Instalation](./Images/Instalation/02.Instalation.png)
3. Paste “https://github.com/JelonGames/DialogGraphWithXnodeAndLocalizaiton.git” <br>
![03Instalation](./Images/Instalation/03.Instalation.png)

## Create first dialogue graph
The graph is created just like any other component in unity. Choose Create -> Tools -> Dialog -> Dialog Graph
The default nodes that are created with each graph are ‘StartNode’ and ‘EndNode’. (StartNode is one and cannot be deleted).
![CreateBlankGraph](./Images/CreateGraph/01.CreateBlankGraph.png)

Once the graph has been created, the localization tables need to be prepared and added to the `Dialogue` group. 
[Documentation Localization](https://docs.unity3d.com/Packages/com.unity.localization@1.0/manual/index.html).
Because the `Table Localization Reference` variable retrieves all localization tables from the `Dialogue` group.
`Selected Preview Local` displays the available languages in the localization table used to display the preview in the indicated language. <br>
![CreateLocalizationTable](./Images/CreateGraph/02.CreateLocalizationTable.png) <br>
![CreateLocalizationTable](./Images/CreateGraph/03.CreateLocalizationTable.png)

We are now ready to complete the graph.
![CompleteGraph](./Images/Graph.png) <br>

## What's next?
- [More information about nodes](https://github.com/JelonGames/DialogGraphWithXnodeAndLocalizaiton/wiki/Nodes)
- [More information about graph](https://github.com/JelonGames/DialogGraphWithXnodeAndLocalizaiton/wiki/Graph)
- [Additional elements](https://github.com/JelonGames/DialogGraphWithXnodeAndLocalizaiton/wiki/Additional)