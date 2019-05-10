# The Issue
The issue can be found at https://github.com/firebase/FirebaseUI-Android/issues/1572. 
It is a request to solve a bug that was occurring when the user is trying to sing in via firebase auth UI by using facebook or twitter provider. During the sign in process if the user press android back the system will show the toast message "Provider error". 

[#1572](https://github.com/firebase/FirebaseUI-Android/issues/1572)

# Requirements

All android devices. <br>

**Give** the user tries to sign in with _Access Interface_ <br>
**When** the sign in flow<br>
**And** the user press back<br>
**Then** FirebaseUI displays “The sign in process was canceled” <br>

_Access Interface_ <br>
| Facebook |<br>
| Twitter  |<br>

The result was that the FirebaseUI displays "Provider Error", so we had to fix that. 

# Design of the fix
For the bug in the facebook we changed the onCancel method to this:<br>

`public void onCancel() {                    `<br>
	`setResult(Resource.<IdpResponse>forFailure(new FirebaseUiException(             ` <br>
		`ErrorCodes.SIGNIN_CANCELED, new FacebookException())));            `<br>
`}`

and we had to add SIGNIN_CANCELED to the ErrorCodes.java file. <br><br>


For the twitter we couldn’t be able to fix it because there was other issue that remove part of the code that handle that TwitterSignInHandler.  https://github.com/firebase/FirebaseUI-Android/pull/1627

# Source code files

# Fix source code
Changes in the ErrorCodes.java
![ErrorCodes.java](https://i.imgur.com/9KJSUPJ.png)


Here we change the class FacebookSignInHandler.jav
![FacebookSignInHandler.jav](https://i.imgur.com/fy0kQjL.png)

# Submit the fix 

It was created a Pull Request on the project's Github and can be found at https://github.com/firebase/FirebaseUI-Android/pull/1630. Although it hasn't been merged yet, it has the positive feedback from the core contributor.

