**Identify the variable and invariable aspects of the application, and separate them.**
* Components or modules liable to change frequently should be in a separate part of the code from the stable ones, so that they can be modified or extended without impacting the stable code. 
> > “Variable” in this context means code that may change over time due to a change in requirements. 
* This can be achieved through interfaces and classes.
> Example: 
> > * An online shopping application needs to add a calculated sales tax, but that sales tax varies based on location. 
> > * The addition of a sales tax is stable, but the calculation of the sales tax is variable based on the customer’s delivery address. 
> > > * The Interface: TaxCalculator.
> > > * The abstract method: calculateSalesTax(pre tax total).
> > > * Concrete classes that implement the TaxCalculator interface: OHTaxCalculator, GATaxCalculator, etc. 
> > * In use: 
> > > * TaxCalculator taxCalculator  = new OHTaxCalculator();
> > > * taxCalculator.calculateSalesTax(‘32.00’);
> > * If changes needed to be made to the variable concrete OHTaxCalculator() method, then it can be modified where its encapsulated without having to change where it's used stably elsewhere in the code:
> > > > * TaxCalculator taxCalculator  = new OHTaxCalculator();
> > > > * taxCalculator.calculateSalesTax(‘32.00’);
* When changes must be made to the code, the encapsulated parts can be modified without affecting the rest of the code. 
