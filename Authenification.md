# Authenification

**/auth/register [POST]**

```json
{
	"username":"str",
	"password": "str",
	"email": "str"
}
```

```json
{
	"success":true 
}
{
	"error": "error_message"
}
```
Possible Errors:
* "not_secure_passphrase"
* "username_already_exists"
* "email_already_exists"
	

**/auth/login [POST]**

```json
{
	"username":"str",
	"password":"str"
}
```
```json
{
	"success":"bool",
	"token": "str"
}
```
Only Returns token if success is true.

**/auth/logout [POST]**
```json
{
	"token":"str"
}
```
```json
{
	"success":"true"
}
```
Is always true because we dont want to leak any information

