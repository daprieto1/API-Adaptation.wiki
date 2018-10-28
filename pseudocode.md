# Change Type of Parameter
Change the type of parameter or update the definition of the current type.

**guard:**
```
Exist (M1, M2) AND
M1.API.Paths[x].Pattern == M2.API.Paths[y].Pattern AND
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
