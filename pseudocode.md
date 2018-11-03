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

	while j < M2.API.Paths[y].Operation.Parameters.Legth do
		if M1.API.Paths[x].Operation.Parameters[i].name == M2.API.Paths[y].Operation.Parameters[j].name AND  
		   M1.API.Paths[x].Operation.Parameters[i].type != M2.API.Paths[y].Operation.Parameters[j].type		then
			atLeastOneParamChangeType = true;
		endif
	endwhile
endwhile```

