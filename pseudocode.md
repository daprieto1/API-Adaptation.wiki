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
posParams = FoundSameParameterByName(M1, M2)
M1Param = M1.API.Paths[x].Operation.Parameters[posParams.M1]
M2Param = M2.API.Paths[y].Operation.Parameters[posParams.M2]
Diff diff = new Diff()
change.new.EObject = M2Param.name
change.old.EObject = M1Param.name
change.oldDefinition.type = M2Param.type
change.newDefinition.type = M1Param.type

if (M1Param.type IS (object OR unspecified) AND M2Param.type IS (object OR unspecified) AND M1Param.Schema != M2Param.Schema)
    change.oldDefinition.SchemaName = Schema
    change.newDefinition.SchemaName = Schema
endif 
```
asdsdsdf
