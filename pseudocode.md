**Runtime changes between 2 different version of the same API**

# Relocate parameter
The parameter was changed of location, query param to body for example

**guard:**
```
Exist (M1, M2) AND
M1.API.Paths[x].RelativePath== M2.API.Paths[y].RelativePath AND
M1.API.Paths[x].Operation == M2.API.Paths[y].Operation AND
0 <= x < M1.API.Paths.Length AND
0 <= Y < M2.API.Paths.Length
```
**action:**
```
//Get all parameters that were removed in the new version
removedParameters = M1.API.Paths[x].Operation.Parameters NOT EXISTS M2.API.Paths[y].Operation.Parameters

//Get all parameters that were added in the new version
addedParameters = M2.API.Paths[y].Operation.Parameters NOT EXISTS M1.API.Paths[x].Operation.Parameters

canBeRelocatedParameter = false
while i < removedParameters.Length do
    oldLocation = removedParameters[i].location
    //at least one parameter removed has different location of at least one of the new parameters
    while j < addedParameters.Length && !canBeRelocatedParameter do
            if oldLocation != addedParameters[j].location then
                canBeRelocatedParameter = true
            endif
    endwhile
endwhile
```

# Change Type of Parameter
Change the type of parameter or update the definition of the current type.

**guard:**
```
Exist (M1, M2) AND
M1.API.Paths[x].RelativePath== M2.API.Paths[y].RelativePath AND
M1.API.Paths[x].Operation == M2.API.Paths[y].Operation AND
M1, M2 have same parameter name AND
M1Param.type !=  M2Param.type AND
0 <= x < M1.API.Paths.Length AND
0 <= Y < M2.API.Paths.Length
```
**action:**
```
atLeastOneParamChangeType = false
while i < M1.API.Paths[x].Operation.Parameters.Legth do
	while j < M2.API.Paths[y].Operation.Parameters.Length do
		if M1.API.Paths[x].Operation.Parameters[i].name == M2.API.Paths[y].Operation.Parameters[j].name AND  
		   M1.API.Paths[x].Operation.Parameters[i].type != M2.API.Paths[y].Operation.Parameters[j].type		then
			atLeastOneParamChangeType = true;
		endif
	endwhile
endwhile
```

# Increase Number of Parameters
The number of parameters required could change. Normally they increased because more functionality has beed added

**guard:**
```
Exist (M1, M2) AND
M1.API.Paths[x].RelativePath== M2.API.Paths[y].RelativePath AND
M1.API.Paths[x].Operation == M2.API.Paths[y].Operation AND
0 <= x < M1.API.Paths.Length AND
0 <= Y < M2.API.Paths.Length
```
**action:**
```
hasNewParams = false

//new version has at least n+1 parameters than old version
if M1.API.Paths[x].Operation.Parameters.Legth < M2.API.Paths[y].Operation.Parameters.Legth then
	//validate parameters in old version exist in new version
	hasNewParams = M1.API.Paths[x].Operation.Parameters.forEach(paramM1 => M2.API.Paths[y].Operation.Parameters.Exist(paramM1) == true)
endif
```

# Decrease Number of Parameters
The number of parameters required could change. Normally decreased because old features has been deactivated.

**guard:**
```
Exist (M1, M2) AND
M1.API.Paths[x].RelativePath== M2.API.Paths[y].RelativePath AND
M1.API.Paths[x].Operation == M2.API.Paths[y].Operation AND
0 <= x < M1.API.Paths.Length AND
0 <= Y < M2.API.Paths.Length
```
**action:**
```
hasLessParams = false

//new version has at most n-1 parameters than old version
if M1.API.Paths[x].Operation.Parameters.Legth > M2.API.Paths[y].Operation.Parameters.Legth then
	//validate parameters in new version exist in old version
	hasLessParams = M2.API.Paths[y].Operation.Parameters.forEach(paramM2 => M1.API.Paths[x].Operation.Parameters.Exist(paramM2) == true)
endif
```
# Rename Parameter

**guard:**
```
Exist (M1, M2) AND
M1.API.Paths[x].RelativePath== M2.API.Paths[y].RelativePath AND
M1.API.Paths[x].Operation == M2.API.Paths[y].Operation AND
M1.API.Paths[x].Parameters > 0 AND
M2.API.Paths[y].Parameters > 0 AND
0 <= x < M1.API.Paths.Length AND
0 <= Y < M2.API.Paths.Length
```
**action:**
```
renameParam = false
while i < M1.API.Paths[x].Operation.Parameters.Length AND i < M2.API.Paths[y].Operation.Parameters.Length do
    if  M1.API.Paths[x].Operation.Parameters[i].name != M2.API.Paths[y].Operation.Parameters[i].name    AND
        M1.API.Paths[x].Operation.Parameters[i].type == M2.API.Paths[y].Operation.Parameters[i].type    then
        renameParam = true
    endif
endwhile
```

# Change Type of Return Value
Change the response structure

**guard:**
```
M1.API.Paths[x].RelativePath== M2.API.Paths[y].RelativePath AND
M1.API.Paths[x].Operation == M2.API.Paths[y].Operation AND
0 <= x < M1.API.Paths.Length AND
0 <= Y < M2.API.Paths.Length
```
**action:**
```
returnParamChanged = false
while i < M1.API.Paths[x].Operation.Responses.Length do
    while j < M2.API.Paths[y].Operation.Responses.Length do
        if M1.API.Paths[x].Operation.Responses[i].code == M2.API.Paths[y].Operation.Responses[j].code AND
            M1.API.Paths[x].Operation.Responses[i].schema != M2.API.Paths[y].Operation.Responses[j].schema then
            returnParamChanged = true;
        endif
    endwhile
endwhile
```


# Delete Method
The method is completely deleted or it is subsumed by other methods. In other words, the complete path is removed

**guard:**
```
Exist (M1, M2) AND
M1.API.Paths.Length > 0 AND
M2.API.Paths.Length > 0 
```
**action:**
```
methodWasRemoved = false

while i < M1.API.Paths.Length do
    pathM1 = M1.API.Paths[i].RelativePath
    if NOT M2.API.Paths.Found(pathM2 => pathM2.RelativePath == pathM1) then
        methodWasRemoved = true
    endif
endwhile
```
# Unsupport Request Method
That happends when a supported HTTP verb was supported but not now.

**guard:**
```
Exist (M1, M2) AND
M1.API.Paths[x].RelativePath== M2.API.Paths[y].RelativePath AND
0 <= x < M1.API.Paths.Length AND
0 <= Y < M2.API.Paths.Length
```
**action:**
```
unsupportMethod = false

if M1.API.Paths[x].head != null AND M2.API.Paths[y].head == null then
    unsupportMethod= true
endif

if M1.API.Paths[x].get != null AND M2.API.Paths[y].get == null then
    unsupportMethod= true
endif

if M1.API.Paths[x].patch != null AND M2.API.Paths[y].patch == nullthen
    unsupportMethod= true
endif

if M1.API.Paths[x].options != null AND M2.API.Paths[y].options == nullthen
    unsupportMethod= true
endif

if M1.API.Paths[x].put != null AND M2.API.Paths[y].put == null then
    unsupportMethod= true
endif

if M1.API.Paths[x].delete != null AND M2.API.Paths[y].delete == null then
   unsupportMethod = true
endif

if M1.API.Paths[x].post != null AND M2.API.Paths[y].post == null then
    unsupportMethod = true
endif
```

# Change Default Value of Parameter
Default value parameter is adder or updated

**guard:**
```
Exist (M1, M2) AND
M1.API.Paths[x].RelativePath== M2.API.Paths[y].RelativePath AND
M1.API.Paths[x].Operation == M2.API.Paths[y].Operation AND
M1.API.Paths[x].Parameters > 0 AND
M2.API.Paths[y].Parameters > 0 AND
0 <= x < M1.API.Paths.Length AND
0 <= Y < M2.API.Paths.Length
```
**action:**
```
changeDefaultValue= false
while i < M1.API.Paths[x].Operation.Parameters.Length AND i < M2.API.Paths[y].Operation.Parameters.Length do
    if  M1.API.Paths[x].Operation.Parameters[i].name == M2.API.Paths[y].Operation.Parameters[i].name    AND
        M1.API.Paths[x].Operation.Parameters[i].type == M2.API.Paths[y].Operation.Parameters[i].type AND
        M1.API.Paths[x].Operation.Parameters[i].default != M2.API.Paths[y].Operation.Parameters[i].default then
        changeDefaultValue = true
    endif
endwhile
```
# Change Upper Bound of Parameter
Update the maximum value that a parameter can take

**guard:**
```
Exist (M1, M2) AND
M1.API.Paths[x].RelativePath== M2.API.Paths[y].RelativePath AND
M1.API.Paths[x].Operation == M2.API.Paths[y].Operation AND
M1.API.Paths[x].Parameters > 0 AND
M2.API.Paths[y].Parameters > 0 AND
0 <= x < M1.API.Paths.Length AND
0 <= Y < M2.API.Paths.Length
```
**action:**
```
changeUpperValue= false
while i < M1.API.Paths[x].Operation.Parameters.Length AND i < M2.API.Paths[y].Operation.Parameters.Length do
    if M1.API.Paths[x].Operation.Parameters[i].name == M2.API.Paths[y].Operation.Parameters[i].name AND
       M1.API.Paths[x].Operation.Parameters[i].type == M2.API.Paths[y].Operation.Parameters[i].type AND
       M1.API.Paths[x].Operation.Parameters[i].maximum != M2.API.Paths[y].Operation.Parameters[i].maximum then
        changeUpperValue= true
    endif
endwhile
```
# Change lower Bound of Parameter
Update the minimum value that a parameter can take

**guard:**
```
Exist (M1, M2) AND
M1.API.Paths[x].RelativePath== M2.API.Paths[y].RelativePath AND
M1.API.Paths[x].Operation == M2.API.Paths[y].Operation AND
M1.API.Paths[x].Parameters > 0 AND
M2.API.Paths[y].Parameters > 0 AND
0 <= x < M1.API.Paths.Length AND
0 <= Y < M2.API.Paths.Length
```
**action:**
```
changeLowerValue= false
while i < M1.API.Paths[x].Operation.Parameters.Length AND i < M2.API.Paths[y].Operation.Parameters.Length do
    if M1.API.Paths[x].Operation.Parameters[i].name == M2.API.Paths[y].Operation.Parameters[i].name AND
       M1.API.Paths[x].Operation.Parameters[i].type == M2.API.Paths[y].Operation.Parameters[i].type AND
       M1.API.Paths[x].Operation.Parameters[i].minimum != M2.API.Paths[y].Operation.Parameters[i].minimum then
        changeLowerValue = true
    endif
endwhile
```

# Modify Content Type
Update the content type that the application produce

**guard:**
```
Exist (M1, M2) AND
M1.API.Paths[x].RelativePath== M2.API.Paths[y].RelativePath AND
M1.API.Paths[x].Operation == M2.API.Paths[y].Operation AND
0 < x < M1.API.Paths.Length AND
0 < Y < M2.API.Paths.Length
```
**action:**
```
contentTypeUpdated= false
//content type deleted
while i < M1.API.Paths[x].Operation.produces do
    if  NOT M2.API.Paths[y].Operation.produces.Found(produceM2 => produceM2 == M1.API.Paths[x].Operation.produces[i]) then
        contentTypeUpdated = true
    endif
endwhile

//content type added
while i < M2.API.Paths[y].Operation.produces do
    if  NOT M1.API.Paths[x].Operation.produces.Found(produceM1 => produceM1 == M2.API.Paths[y].Operation.produces[i]) then
	contentTypeUpdated = true
    endif
endwhile
```


# Modify Content Type consumes
Update the content type that the application consumes

**guard:**
```
Exist (M1, M2) AND
M1.API.Paths[x].RelativePath== M2.API.Paths[y].RelativePath AND
M1.API.Paths[x].Operation == M2.API.Paths[y].Operation AND
0 < x < M1.API.Paths.Length AND
0 < Y < M2.API.Paths.Length
```
**action:**
```
contentTypeConsumeUpdated= false
//Content type deleted
while i < M1.API.Paths[x].Operation.consumes do
    if  NOT M2.API.Paths[y].Operation.consumes.Found(consumeM2 => consumeM2== M1.API.Paths[x].Operation.consumes[i]) then
        contentTypeConsumeUpdated= true
    endif
endwhile

//Content type added
while i < M2.API.Paths[y].Operation.consumes do
    if  NOT M1.API.Paths[x].Operation.consumes.Found(consumeM1 => consumeM1== M2.API.Paths[y].Operation.consumes[i]) then
        contentTypeConsumeUpdated= true
    endif
endwhile
```


# Add Status Code
Add new status code as response

**guard:**
```
Exist (M1, M2) AND
M1.API.Paths[x].RelativePath== M2.API.Paths[y].RelativePath AND
M1.API.Paths[x].Operation == M2.API.Paths[y].Operation AND
0 < x < M1.API.Paths.Length AND
0 < Y < M2.API.Paths.Length
```
**action:**
```
statusCodeAdded = false
while i < M2.API.Paths[y].Operation.Responses.Length do
    if  NOT M1.API.Paths[x].Operation.Responses.Find(responseM1 => reponseM1.code == M2.API.Paths[y].Operation.Responses[i].code)  then
        statusCodeAdded = true;
    endif
endwhile
```

# Remove Status Code
remove status code as response

**guard:**
```
Exist (M1, M2) AND
M1.API.Paths[x].RelativePath== M2.API.Paths[y].RelativePath AND
M1.API.Paths[x].Operation == M2.API.Paths[y].Operation AND
0 < x < M1.API.Paths.Length AND
0 < Y < M2.API.Paths.Length
```
**action:**
```
statusCodeRemoved = false
while i < M1.API.Paths[x].Operation.Responses.Length do
    if  NOT M2.API.Paths[y].Operation.Responses.Find(responseM2 => reponseM2.code == M1.API.Paths[x].Operation.Responses[i].code) then
        statusCodeRemoved = true
    endif
endwhile
```

# Modify return Schema Type
The return type of a method is the same class but the definition of it was updated

**guard:**
```
Exist (M1, M2) AND
M1.API.definitions[x].name == M2.API.definitions[y].name AND
0 < x < M1.API.definitions.Length AND
0 < Y < M2.API.definitions.Length
```
**action:**
```
propertyAdded = false
propertyRemoved = false
returnSchemaUpdated = false
while i < M1.API.definitions.Length do
    schemaM1 = M1.API.definitions[i]
    
    //Validate if the schemaM1 is used as return type in the version N+1
    if M2.API.responses.Find(resM2 => resM2.schema.name  == schemaM1.name) then     
        //find the schema in the version n+1
        schemaM2 = M2.API.definitions.Get(schemaM2 => schemaM2.name  == M1.API.definitions[i].name)
        
        //the schema has a new property
        while j < schemaM2.properties.Length do
            if NOT schemaM1.properties.Find(prop1 => prop1.name == schemaM2.properties[j].name) then
                propertyAdded = true
            endif
        endwhile
        
        //the schema has a new property
        while j < schemaM1.properties.Length do
            if NOT schemaM2.properties.Find(prop2 => prop2.name == schemaM1.properties[j].name) then
                propertyRemoved = true
            endif
        endwhile
    endif
endwhile

returnSchemaUpdated = propertyAdded || propertyRemoved
```

# Modify parameter Schema Type
A parameter type of a method is the same class but the definition of it was updated

**guard:**
```
Exist (M1, M2) AND
M1.API.definitions[x].name == M2.API.definitions[y].name AND
0 < x < M1.API.definitions.Length AND
0 < Y < M2.API.definitions.Length
```
**action:**
```
propertyAdded = false
propertyRemoved = false
paramSchemaUpdated = false
while i < M1.API.definitions.Length do
    schemaM1 = M1.API.definitions[i]
    
    //Validate if the schemaM1 is used as parameter type in the version N+1
    if M2.API.parameters.Find(param2=> param2.schema.name  == schemaM1.name) then     
        //find the schema in the version n+1
        schemaM2 = M2.API.definitions.Get(schemaM2 => schemaM2.name  == M1.API.definitions[i].name)
        
        //the schema has a new property
        while j < schemaM2.properties.Length do
            if NOT schemaM1.properties.Find(prop1 => prop1.name == schemaM2.properties[j].name) then
                propertyAdded = true
            endif
        endwhile
        
        //the schema has a new property
        while j < schemaM1.properties.Length do
            if NOT schemaM2.properties.Find(prop2 => prop2.name == schemaM1.properties[j].name) then
                propertyRemoved = true
            endif
        endwhile
    endif
endwhile

paramSchemaUpdated= propertyAdded || propertyRemoved
```

