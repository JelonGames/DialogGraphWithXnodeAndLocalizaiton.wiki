# More inforation about graph


```csharp
using DialogGraphWithXnodeAndLocalization.Nodes;
using UnityEngine;
using XNode;

namespace DialogGraphWithXnodeAndLocalization
{
    [CreateAssetMenu(fileName = "New Dialog Graph", menuName = "Tools/Dialog/Dialog Graph")]
    public class DialogGraph : NodeGraph
    {
        [HideInInspector]public string TableLocalizationReference;
        [HideInInspector]public string SelectedPreviewLocal;
        
        public DialogRootNode currentNode { get; internal set; }

        public DialogRootNode StartDialog()
        {
            foreach (Node node in nodes)
            {
                if (node.GetType() == typeof(StartDialogNode))
                {
                    currentNode = node as DialogRootNode;
                }
            }
            return GetNextNode();
        }

        public DialogRootNode GetNextNode()
        {
            currentNode.NextNode();
            return currentNode;
        }

        public DialogRootNode GetNextNode(int answerIndex)
        {
            currentNode.NextNode(answerIndex);
            return currentNode;
        }
    }
}
```

## Properties 
- TableLocalizationReferense - variable I store the name of the location table reference. The drop-down list displays all tables that are in the “Dialogues” group.
- SelectedPreviewLocal - variable used to display the preview in the graph in the indicated language. The drop-down list displays the available languages found in the localization table
- currentNode - variable storing the node currently being executed

## Methods
- StartDialog - this method finds the beginning of the dialogue and retrieves the next node to be executed
- GetNextNode - this method retrieves the next node without the answerIndex parameter
- GetNestNode(int answerIndex) - this method allows you to retrieve the next node with the answerIndex parameter if required (Answer Node example)