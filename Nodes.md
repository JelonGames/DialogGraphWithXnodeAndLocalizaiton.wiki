# More information about nodes
## DialogRootNode
This is the class from which all the nodes used in the graph dialogue inherit.
```csharp
using UnityEngine;
using UnityEngine.Localization.Settings;
using XNode;

namespace DialogGraphWithXnodeAndLocalization.Nodes
{
    public abstract class DialogRootNode : Node
    {
        [Input(ShowBackingValue.Never)] public DialogRootNode Input;
        [Output(connectionType: ConnectionType.Override)] public DialogRootNode DefaultOutput;

        abstract internal void Execute();

        internal virtual void NextNode(int? index = null)
        {
            NodePort port = GetOutputPort(nameof(DefaultOutput)) as NodePort;
            if (port == null || !port.IsConnected)
            {
                (graph as DialogGraph).currentNode = null;
                return;
            }

            (port.Connection.node as DialogRootNode).Execute();
        }

        public override object GetValue(NodePort port)
        {
            return null;
        }
    }
}
```

### Properties
- Input - default input port
- DefaultOutput - default output port with is not used in every node

### Methods
- Execute - method called when the next node is retrieved
- NextNode(int? index = null) - Method calling the ‘Execute’ method in the next node

## StartNode
A StartNode is always created and can neither be deleted nor a new one created. This node is used to indicate the start of the graph. This node is used in the graph's StartDialog method. [More about graph](/Graph.md)
StartNode executes only one of the inherited methods.
```csharp
using XNode;

namespace DialogGraphWithXnodeAndLocalization.Nodes
{
    [NodeTint("#7a8700")]
    [NodeWidth(300)]
    public class StartDialogNode : DialogRootNode
    {
        internal override void Execute() { }
    }
}
```

## EndNode
This is a node that can be used to call events and in the dialogue system you can define how it should behave at the end of a dialogue.
This node inherits from the root variable default output, which is null and no value can be assigned to it.
```csharp
namespace DialogGraphWithXnodeAndLocalization.Nodes
{
    [NodeTint("#7a0800")]
    [NodeWidth(300)]
    [CreateNodeMenu("Nodes/End Node")]
    public class EndDialogNode : DialogRootNode
    {
        public bool HasEvent;
        public SerializableEvent[] EndEvents;

        internal override void Execute()
        {
            if (HasEvent)
            {
                for (int i = 0; i < EndEvents.Length; i++)
                {
                    EndEvents[i].Invoke();
                }
            }

            (graph as DialogGraph).currentNode = this;
        }

        internal override void NextNode(int? index = null) 
        {
            (graph as DialogGraph).currentNode = null;
        }
    }
}
```

### Properties
- HasEvent - Has end event node
- EndEvents - Serializable events with invoke in 'Execute' methods if 'HasEvent' is true

## DialogueNode
The node dialogue is prepared to display text from the location table. In addition, it allows, for example, to display the speaker icon of a given text.

```csharp
namespace DialogGraphWithXnodeAndLocalization.Nodes
{
    [NodeTint("#002e11")]
    [NodeWidth(300)]
    [CreateNodeMenu("Nodes/Chat Node")]
    public class DialogueNode : DialogRootNode
    {
        public string DialogText;

        public bool IsInterlocutorImage;
        public Sprite InterlocurotImage;

        internal override void Execute()
        {
            (graph as DialogGraph).currentNode = this;
        }
    }
}
```

### Properties
- IsInterlocutorImage - value stores a value of type bool and determines whether the node should have a caller sprite
- InterlocutorImage - Stores interlocutor sprite

## AnswerNode
This node allows you to define possible responses and conditions, such as when the option should be available

```csharp
namespace DialogGraphWithXnodeAndLocalization.Nodes
{
    [NodeTint("#002e11")]
    [NodeWidth(450)]
    [CreateNodeMenu("Nodes/Answer Node")]
    public class AnswerNode : DialogRootNode
    {
        [Output(connectionType = ConnectionType.Override, dynamicPortList = true)] public List<Answer> Answers = new List<Answer>();

        internal override void Execute()
        {
            (graph as DialogGraph).currentNode = this;
        }
        
        internal override void NextNode(int? index = null)
        {
            if(index == null)
            {
                (graph as DialogGraph).currentNode = null;
                return;
            }

            NodePort port = null;
            if (Answers.Count > index)
                port = GetOutputPort($"{nameof(Answers)} {index}");

            if(!port.IsConnected || port == null)
            {
                (graph as DialogGraph).currentNode = null;
                return;
            }

            (port.Connection.node as DialogRootNode).Execute();
        }
    }

    [Serializable]
    public class Answer
    {
        public string TableEntryReference;
        public bool HasConditions;
        public Condition[] Conditions;

        public bool IsAvaliable
        {
            get
            {
                return CheckConditions();
            }
        }

        private bool CheckConditions()
        {
            bool success = true;

            if (Conditions.Length > 0)
                for (int i = 0; i < Conditions.Length; i++)
                {
                    if (!Conditions[i].Invoke())
                    {
                        success = false;
                        break;
                    }
                }

            return success;
        }
    }
}
```

### Preporties
- Answers - an array storing the responses and their conditions 

### Answer Class
Class that stores the text to display for the response and the conditions and if they are met.

#### Preporties answer class
- TableEntryReferense - is a key in the location array storing the text to be displayed
- Conditions - list of conditions to be met
- IsAvaliable - value whether the conditions are met 

## BranchNode
This node executes all conditions.
If all conditions pass, it passes to the node connected to the ‘pass’ port.
Otherwise, it passes to the node connected to the ‘fail’ port.

If the node has no conditions assigned, its default output is the ‘pass’ port.
```csharp
using XNode;

namespace DialogGraphWithXnodeAndLocalization.Nodes
{
    [NodeTint("#9c6a00")]
    [NodeWidth(300)]
    [CreateNodeMenu("Nodes/Branch Node")]
    public class BranchNode : DialogRootNode
    {
        public Condition[] Conditions;
        [Output(connectionType = ConnectionType.Override)] public DialogRootNode Pass;
        [Output(connectionType = ConnectionType.Override)] public DialogRootNode Fail;

        internal override void Execute()
        {
            bool success = true;

            if(Conditions.Length > 0)
                for (int i = 0; i < Conditions.Length; i++)
                {
                    if (!Conditions[i].Invoke())
                    {
                        success = false;
                        break;
                    }
                }

            //Trigger next nodes
            NodePort port;
            if (success) port = GetOutputPort(nameof(Pass));
            else port = GetOutputPort(nameof(Fail));


            if (port == null || !port.IsConnected)
            {
                (graph as DialogGraph).currentNode = null;
                return;
            }
            for (int i = 0; i < port.ConnectionCount; i++)
            {
                NodePort connection = port.GetConnection(i);
                (connection.node as DialogRootNode).Execute();
            }
        }

        internal override void NextNode(int? index = null) { }
    }
}
```

### Properties
- Conditions - Conditions that must be met. Accepts scriptable objects that have methods that return bool.
- Pass - Output when conditions are met.
- Fail - Output when conditions are not met.

## EventNode
This node executes all events and then moves on to the next node.
```csharp
using XNode;

namespace DialogGraphWithXnodeAndLocalization.Nodes
{
    [NodeTint("#26005c")]
    [NodeWidth(300)]
    [CreateNodeMenu("Nodes/Event Node")]
    public class EventNode : DialogRootNode
    {
        public SerializableEvent[] Events;

        internal override void Execute()
        {
            for (int i = 0; i < Events.Length; i++)
            {
                Events[i].Invoke();
            }

            NextNode();
        }
    }
}
```

### Properties
- Events - events to invoke in 'Execute' methods

## How to add more node?
To add additional nodes, add a new class inheriting from DialogRootNode
```csharp
[CreateNodeMenu("node name")]
public class EventNode : DialogRootNode
{
    public SerializableEvent[] Events;

    internal override void Execute()
    {
        
    }
}
```