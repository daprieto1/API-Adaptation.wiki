# Add Restricted Access to the API
Add new restriction in the API (using the [HTTP status codes](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes)). For this change we validate the following codes:

401 Unauthorized
403 Forbidden
405 Method Not Allowed
407 Proxy Authentication Required
410 Gone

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
if newResponses.Find(resp => resp.code == 401 || resp.code == 403 || resp.code == 405 || resp.code == 407 || resp.code ==410) then
    restrictionAdded = true
endif
```
# Remove Restricted Access to the API
Remove a restriction in the API (using the [HTTP status codes](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes)). For this change we validate the following codes:

401 Unauthorized
403 Forbidden
405 Method Not Allowed
407 Proxy Authentication Required
410 Gone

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
if removedResponses.Find(resp => resp.code == 401 || resp.code == 403 || resp.code == 405 || resp.code == 407 || resp.code ==410) then 
	restrictionRemoved = true
endif
```



# 

**guard:**
```

```
**action:**
```

```