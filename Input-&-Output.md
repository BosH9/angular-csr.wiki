code: https://github.com/BosH9/angular-csr/blob/782b9ed354571433bf82837f407d7cee89c425eb/src/app/features/change-detection/child-two/child-two-subchild-one/child-two-subchild-one.ts#L16

A common pattern in Angular is sharing data between a parent component and one or more child components. Implement this pattern with the **@Input()** and **@Output()** decorators.

### Sending data to a child component
The @Input() decorator in a child component or directive signifies that the property can receive its value from its parent component.

```
import { Component, Input } from '@angular/core'; // First, import Input
export class ItemDetailComponent {
  @Input() item = ''; // decorate the property with @Input()
}
```

@Output() marks a property in a child component as a doorway through which data can travel from the child to the parent.

The child component uses the @Output() property to raise an event to notify the parent of the change. To raise an event, an @Output() must have the type of [EventEmitter](https://v17.angular.io/api/core/EventEmitter), which is a class in @angular/core that you use to emit custom events.

```
export class ItemOutputComponent {

  @Output() newItemEvent = new EventEmitter<string>();

  addNewItem(value: string) {
    this.newItemEvent.emit(value);
  }
}
```

