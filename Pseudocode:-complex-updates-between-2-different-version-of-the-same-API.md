# Relocate Parameters
The parameters were relocated. This update can be identify in two different ways:
* Relocate Multiple Parameters in One Parameter:The parameters were relocated in different object and in diferent location.
* Relocate Same Parameter: The parameter was changed of location, query param to body for example. Same name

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
/********Relocate Multiple Parameters in One Parameter******/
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

/********Relocate Same Parameter******/
parameterRelocated = false
while i < M1.API.Paths[x].Operation.Parameters.Legth do
	while j < M2.API.Paths[y].Operation.Parameters.Length do
		if M1.API.Paths[x].Operation.Parameters[i].name == M2.API.Paths[y].Operation.Parameters[j].name AND  
		   M1.API.Paths[x].Operation.Parameters[i].type == M2.API.Paths[y].Operation.Parameters[j].type	AND
		   M1.API.Paths[x].Operation.Parameters[i].location != M2.API.Paths[y].Operation.Parameters[j].location then
			parameterRelocated = true;
		endif
	endwhile
endwhile
```

# Add Restricted Access to the API
Add new restriction in the API (using the [HTTP status codes](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes)). For this change we validate the following codes:

401 Unauthorized

403 Forbidden


**guard:**
```
Exist (M1, M2) AND
M1.API.Paths[x].RelativePath== M2.API.Paths[y].RelativePath AND
M1.API.Paths[x].Operation == M2.API.Paths[y].Operation AND
0 <= x < M1.API.Paths.Length AND
0 <= y < M2.API.Paths.Length
```
**action:**
```
restrictionAdded = false

//all the responses (get all by response.code) added in the new version
newResponses = M2.API.Paths[y].Operation.Responses NOT EXIST M1.API.Paths[x].Operation.Responses

//validate if one of the new responses return a security code
if newResponses.Find(resp => resp.code == 401 || resp.code == 403) then
    restrictionAdded = true
endif
```
# Remove Restricted Access to the API
Remove a restriction in the API (using the [HTTP status codes](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes)). For this change we validate the following codes:

401 Unauthorized
403 Forbidden
**guard:**
```
Exist (M1, M2) AND
M1.API.Paths[x].RelativePath== M2.API.Paths[y].RelativePath AND
M1.API.Paths[x].Operation == M2.API.Paths[y].Operation AND
0 <= x < M1.API.Paths.Length AND
0 <= y < M2.API.Paths.Length
```
**action:**
```
restrictionRemoved = false

//all the responses (get all by response.code) removed in the new version 
removedResponses = M1.API.Paths[x].Operation.Responses NOT EXIST M2.API.Paths[y].Operation.Responses 

//validate if one of the removed responses return a security code
if removedResponses.Find(resp => resp.code == 401 || resp.code == 403) then 
	restrictionRemoved = true
endif
```
# Expose Data
It can be identified if a method has the [Content Type](https://github.com/daprieto1/API-Adaptation/wiki/Pseudocode:-simple-updates-between-2-different-version-of-the-same-API#modify-content-type) and [Type of Return value](https://github.com/daprieto1/API-Adaptation/wiki/Pseudocode:-simple-updates-between-2-different-version-of-the-same-API#change-type-of-return-value) changes at the same time 

**guard:**
```
Exist (M1, M2) AND
M1.API.Paths[x].RelativePath== M2.API.Paths[y].RelativePath AND
M1.API.Paths[x].Operation == M2.API.Paths[y].Operation AND
M1.API.Paths[x].Operation.Responses[i].code == M2.API.Paths[y].Operation.Responses[j].code AND 
0 <= x < M1.API.Paths.Length AND
0 <= y < M2.API.Paths.Length AND 
0 <= i < M1.API.Paths[x].Operation.Responses AND
0 <= j < M2.API.Paths[y].Operation.Responses
```
**action:**
```
exposeDataChange = false
if   M1.API.Paths[x].Operation.Responses[i].schema != M2.API.Paths[y].Operation.Responses[j].schema AND
    M1.API.Paths[x].Operation.produces != M2.API.Paths[y].Operation.produces then
    exposeDataChange = true
end
```

