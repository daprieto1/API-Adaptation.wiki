# Simple changes 
| Name 								| Identification time 	|	 								 Description 																	| additional information |		
|-----------------------------------|-----------------------|-------------------------------------------------------------------------------------------------------------------|------------------------|
|Change Type of Parameter			|compile-time			|change the type of parameter or update the definition of the current type											||
|Rename Parameter					|compile-time			|The main reason is to give self-explanatory names to parameters.													||
|Increase Number of Parameters		|compile-time			|The number of parameters required could change. Normally they increased because more functionality has beed added	||
|Decrease Number of Parameters		|compile-time			|The number of parameters required could change. Decresed because old features has been deactivared.				||
|Change Type of Return Value (class)|compile-time			|Change the response structure																						||
|Delete Method						|compile-time			|The method is completely deleted or the functionallity is subsumed by other methods								||
|Modify parameter Schema Type		|runtime				|A parameter type of a method is the same class but the definition of it was updated								||
|Relocate Same Parameter			|compile-time			|The parameter was changed of location, query param to body for example												||
|Unsupport Request Method			|runtime				|That happends when a supported HTTP verb was supported but not now.												||
|Change Default Value of Parameter	|runtime				|Default upper bound parameter is adder or updated																	||
|Change Upper Bound of Parameter	|runtime				|Update the maximum value  that a paramater can take																||
|Change lower Bound of Parameter	|runtime				|Update the minimum value  that a paramater can take																||
|Modify return Schema Type			|compile-time			|The return type of a method is the same class but the definition of it was updated									||
|Modify Content Type				|runtime				|Update the content type that the application produce																||
|Modify Content Type consumes		|runtime				|Update the content type that the application consumes																||
|Add Status Code					|runtime				|Add new status code as response 																					||
|Remove Status Code					|runtime				|remove status code as response 																					|Can be idenfide as Content Type + Change Type of Return value. For instance, xml -> JSON string -> JSON|


# Complex changes 
| Name 											| Identification time 	|	 								 Description 																											| additional information |		
|-----------------------------------------------|-----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------|
Relocate Multiple Parameters in One Parameter	|runtime				|The parameters were relocated in different object and in diferent location.																				||
Expose Data										|runtime				|Similar to change Schema																																	||
remove restricted access to the API				|runtime				|Remove a restriction in the API (using the HTTP status code)																								||
add restricted access to the API				|runtime				|Add new restriction in the API (using the HTTP status code)																								||
Change Format of Return Value					|runtime				|That means that the format of the return value changes, for example before the string response was encoded using SHA1, but now it is encoded using SHA 2.	||
Rename Method									|compile-time			|The main reason is to give self-explanatory names to methods.																								|Complex: remove and add method but to conclude this require % of similarity between methods|
Combine Methods									|compile-time			|Secreal methods are combined into one method																												|Complex: remove and add/update method
Split Method									|compile-time			|One method was replaced by different methods in different conditons																						|Complex: remove and add method