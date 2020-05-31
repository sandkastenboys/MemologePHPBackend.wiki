# Tags

**/api/tags/create [POST]**
```json
{
      "tag_name":"str"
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
* "tag_already_exists"

For Mods and Admins only

**/api/tags/remove [POST]**
```json
{
      "tag_name":"str"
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
* "tag_does_not_exists"
