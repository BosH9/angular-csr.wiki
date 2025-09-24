## ngOnInit

Once Angular sets the component’s inputs, it triggers ngOnInit. This hook is used for initialization tasks that only need to run once when the component is created, such as fetching data from an API or setting up initial configurations

For example

Let’s consider a dashboard component that loads user data when it’s first initialized. Here’s how ngOnInit helps you ensure data fetching occurs at the right moment:

```
export class DashboardComponent implements OnInit {  
  userData: any;  

  ngOnInit() {  
	console.log('Component initialized!');  
	this.fetchUserData();  
  }  

  fetchUserData() {  
	// Logic to fetch user data from an API  
  }  
}  
```
By placing the API call in ngOnInit, you ensure that the data fetching logic runs once, right after the component has been fully initialized. It’s a good idea to use ngOnInit for tasks such as fetching data, setting default values, or preparing resources.

Just be cautious not to put long-running operations here, as that could delay the component's rendering.

## ngOnChanges
This lifecycle hooks runs whenever the component input values are changed.

Imagine you have a product detail component in an e-commerce app, where the parent component passes a product object as an input. If the user switches to a different product, you need the child component to immediately reflect the new product data.

```
export class ProductComponent implements OnChanges {
  @Input() product: any;

  ngOnChanges(changes: SimpleChanges) {
	if (changes['product']) {
  	console.log('Product changed to: ', changes['product'].currentValue);
  	this.updateProductDetails();
	}
  }

  updateProductDetails() {
	// Logic to update product details based on the new product input
  }
}
```

In this example, ngOnChanges detects changes to the product input and triggers logic to update the component accordingly.
