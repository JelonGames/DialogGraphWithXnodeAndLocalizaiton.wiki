# Additional elements

## Addition of an event node that calls methods in the monobehavior
Event nodes and end nodes perform serialised events. In order to execute an event on the stage, a reference to UnityEvent is required in the objects.
The Speaker object and the IListener interface have been prepared for this.
<br>
![UsingListener](./Images/Additionals/02.UsingListener.png) <br>
![EventNodeExecuteMethodsInScene](./Images/Additionals/01.EventNodeExecuteMethodInScene.png)

### Speaker
Speaker is a scriptable object and stores all references to objects inheriting from the IListener interface. Such an object can be assigned to an Event node with a call to the ‘Invoke’ method. This method executes all events in the stored objects.

### IListener
This interface has methods such as:
- Speaker - Object in which to register
- Events - UnityEvent called by the object in which the IListener is registered
- Register - Method in which the registration is shown
- Unregister - Method in which the way to unregister is shown

### Simple component added to the project
The example component was added to show how an event node, branch node or conditions in answer node can be used.

```csharp
using System;
using UnityEngine;
using UnityEngine.Events;

namespace DialogGraphWithXnodeAndLocalization.Addons
{
    public class Listener : MonoBehaviour, IListener
    {
        public Speaker Speaker 
        { 
            get => _speaker; 
            set => _speaker = value;
        }

        public UnityEvent Events 
        { 
            get => _events;
            set => _events = value;
        }

        [SerializeField] private Speaker _speaker;
        [SerializeField] private UnityEvent _events;

        private void OnEnable()
        {
            Register();
        }

        private void OnDisable()
        {
            Unregister();
        }

        public void Register() => Speaker.Listeners.Add(this);

        public void Unregister() => Speaker.Listeners.Remove(this);
    }
}
```