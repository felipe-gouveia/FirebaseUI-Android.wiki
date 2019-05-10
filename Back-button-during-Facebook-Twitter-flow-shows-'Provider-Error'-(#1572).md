# The Issue
The issue can be found at [#1572](https://github.com/firebase/FirebaseUI-Android/issues/1572). 
It is a request to solve a bug that was occurring when the user is trying to sign in via FirebaseUI Auth by using Facebook or Twitter providers. During the sign in process if the user pressed the Android system back button a Toast message with the text "Provider error" would show up.

# Requirements

* Target platforms: Android API 16+ devices. <br>

**Given** the User tries to sign in with _Access Interface_ <br>
**When** the Facebook sign in flow starts<br>
  **And** the User presses the Android system back button<br>
**Then** the User is prompted back to the FirebaseUI provider choose screen <br>
  **And** a Toast message with the text “Sign in process canceled” is shown. <br>

_Access Interface_ <br>
| Facebook |<br>
| Twitter  |<br>

# Design of the fix

In order to fix the issue we implemented the facebook we changed the onCancel method to this:<br>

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

