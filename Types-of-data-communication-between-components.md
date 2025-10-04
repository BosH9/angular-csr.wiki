Angular offers various methods for data sharing between components, categorized by the relationship between the components:

### 1. Parent-Child Communication:
**@Input Decorator**: Used to pass data from a parent component to its child component. The child component declares a property decorated with @Input(), which the parent component then binds to. 
TypeScript

```
    // Child Component
    import { Component, Input } from '@angular/core';

    @Component({
      selector: 'app-child',
      template: `<h2>{{ messageFromParent }}</h2>`
    })
    export class ChildComponent {
      @Input() messageFromParent: string;
    }
Code

    <!-- Parent Component -->
    <app-child [messageFromParent]="'Hello from Parent!'"></app-child>
```

**@Output Decorator and EventEmitter**: Used to pass data from a child component to its parent component. The child component emits events using an EventEmitter decorated with @Output(), and the parent component listens to these events. 
```

    // Child Component
    import { Component, Output, EventEmitter } from '@angular/core';

    @Component({
      selector: 'app-child',
      template: `<button (click)="sendMessage()">Send Message</button>`
    })
    export class ChildComponent {
      @Output() messageEvent = new EventEmitter<string>();

      sendMessage() {
        this.messageEvent.emit('Message from Child!');
      }
    }
Code

    <!-- Parent Component -->
    <app-child (messageEvent)="receiveMessage($event)"></app-child>
```

**@ViewChild Decorator**: Allows a parent component to directly access a child component's instance, including its properties and methods. This is typically used when the parent needs to invoke methods on the child or access its internal state directly.

### 2. Unrelated Components Communication:

**Shared Services**: A service acts as a central data store and communication channel between components that don't have a direct parent-child relationship. Components inject the service and can subscribe to observables or call methods to share and update data.
TypeScript

```
    // Shared Service
    import { Injectable } from '@angular/core';
    import { BehaviorSubject } from 'rxjs';

    @Injectable({ providedIn: 'root' })
    export class DataService {
      private messageSource = new BehaviorSubject<string>('Default message');
      currentMessage = this.messageSource.asObservable();

      changeMessage(message: string) {
        this.messageSource.next(message);
      }
    }
```

**Route Parameters**: Data can be passed between components during navigation by including parameters in the route URL. The receiving component can then access these parameters using ActivatedRoute.

**Local Storage/Session Storage**: For persistent data storage across browser sessions or tabs, local storage or session storage can be used to store and retrieve data that components need to share.

**State Management Libraries** (e.g., NgRx): For complex applications with extensive data sharing requirements, state management libraries provide a centralized store for managing application state and facilitate data flow between components.