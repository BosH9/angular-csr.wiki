Code: https://github.com/BosH9/angular-csr/blob/818c153e681b56bee1216207aef70bbd2b78bbd7/src/app/features/product-details/product-details.ts#L26

Ensures the isolation of styles defined within a component and prevents styles defined in one component from affecting or being affected by styles in other components.

* Emulated View Encapsulation: Dynamically generates unique attributes to isolate styles within a component, ensuring they don’t affect or get affected by styles in other components.
* Shadow DOM View Encapsulation: Utilizes the Browser’s built-in Shadow DOM API to encapsulate styles, creating a boundary between the component and the rest of the document.
* None View Encapsulation: Disables view encapsulation, Styles defined in a component can affect the entire application.

<img width="4064" height="2226" alt="Screenshot 2025-09-27 at 6 05 11 PM" src="https://github.com/user-attachments/assets/59d990bf-f124-4084-8777-32d94b43e68f" />
<img width="4064" height="2226" alt="Screenshot 2025-09-27 at 6 05 41 PM" src="https://github.com/user-attachments/assets/d8a0db56-289a-40bd-98d7-0b567d76379c" />
<img width="4064" height="2226" alt="Screenshot 2025-09-27 at 6 04 44 PM" src="https://github.com/user-attachments/assets/f52c8bde-cb5d-4b78-85c6-d1fde8097398" />
