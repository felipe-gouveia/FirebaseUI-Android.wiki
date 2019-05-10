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

Looking into the problem we understood that the error information was being shown wrongly and the cause of that could be:

* No implementation of code logic to handle error code when error code was "canceled";
* No response from Facebook/Twitter Auth library callbacks when user cancelled the sign in process;
* Call to wrong method when sign in "canceled" was received.

We started by debugging the application sign in process in order to better understand its implementation. Analyzing the **FacebookSignInHandler.java** file we understood that the problem was that the callback for when the User canceled the sign in process was wrongly implemented.

```
@Override
        public void onCancel() {
            onError(new FacebookException());
        }

        @Override
        public void onError(FacebookException e) {
            setResult(Resource.<IdpResponse>forFailure(new FirebaseUiException(
                    ErrorCodes.PROVIDER_ERROR, e)));
}
```

After that we went on to analyze the Twitter sign in situation. But we discovered that in 31 Oct 2018 forward Twitter Kit SDK was abandoned and that means that the **TwitterSignInHandler.java ** is in removal process. There is an issue regarding that process: [Remove TwitterSignInHandler because its dependency TwitterKit is deprecated (#1626)](https://github.com/firebase/FirebaseUI-Android/issues/1626)

# Source code files

# Fix source code

The source files modified on this issue were:
* Addition of a new error code named CANCELED_BY_USER
* * com.firebase.ui.auth.ErrorCodes.java - this file contains error codes and friendly messages regarding those codes

![ErrorCodes.java](https://i.imgur.com/9KJSUPJ.png)


Here we change the class FacebookSignInHandler.jav
![FacebookSignInHandler.jav](https://i.imgur.com/fy0kQjL.png)

# Submit the fix 

It was created a Pull Request on the project's Github and can be found at https://github.com/firebase/FirebaseUI-Android/pull/1630. Although it hasn't been merged yet, it has the positive feedback from the core contributor.

