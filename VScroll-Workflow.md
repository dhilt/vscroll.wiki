The VScroll Workflow is the main part of the logic across the vscroll library. It defines the sequences of the processes that the Scroller super-entity goes through. It's a kind of state machine, where each process could be treated as separate state. The logic of this state machine is implemented completely separate from the other layers and entities: [src/workflow-transducer.ts](https://github.com/dhilt/vscroll/blob/main/src/workflow-transducer.ts).

The following diagram should help to understand the implementation of the VScroll Workflow transducer.

![vscroll v1 4 0 Workflow](https://user-images.githubusercontent.com/4365660/135699253-784468c3-2193-4e66-9800-f6a89513dbee.png)

Below is the details of the VScroll Workflow Inner loop.

![vscroll v1 4 0 Workflow Inner Loop](https://user-images.githubusercontent.com/4365660/135699542-30d8a661-a3e9-46ee-8867-3468823e9ecf.png)