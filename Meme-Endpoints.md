# Meme Endpoints

**/api/meme/upload_link [GET]**
```json
{	
	 "token": "str",
	 "tags": ["str"],
 	 "link": "str",
        "name": "str"
}
```
```json
{
	"success": true,
	"meme_id": "str"
}
{
	"error": "error_message"
}
```
Possible Error Messages:
* "invalid_link"
* "already_exists"
* "invalid_tag"

**/api/meme/upload_file [GET]**
```json
{	
	"token": "str",
	"tags": ["str"],
       "name": "str",
	"image": "file"
}
```
```json
{
	"success": true,
	"meme_id": "int"
}
{
	"error": "error_message"
}
```
Possible Error Messages:
* "invalid_file" 
Checks validity of file.
* "already_exists"
* "invalid_tag"	

**/api/meme/delete [GET]**
```json
{	
	"token": "str",
	"meme_id": "int"
}
```
```json
{
	"success": true
}
{
	"error": "error_message"
}
```
Possible Error Messages:
	
* "permission_denied"
* "no_meme_with_this_id"

Only Persons with Mod or Admin status are allowed to use this end point.

**/api/meme/add_tag [GET]**

```json
{
	"meme_id":"str",
       "tag":"str"
}
```
```json
{
	"success":"bool"
}
{
	"error":"error_message"
}
```
Possible Error Messages:
* "meme_already_has_this_tag"
* "no_meme_with_this_id"
* "tag_not_found"


**/api/meme/remove_tag [GET]**

```json
{
	"meme_id":"str",
       "tag":"str"
}
```
```json
{
	"success":"bool"
}
{
	"error":"error_message"
}
```
Possible Error Messages:
* "meme_does_not_have_this_tag"
* "no_meme_with_this_id"
* "tag_not_found"





