# The Issue
The issue can be found at [#1572](https://github.com/firebase/FirebaseUI-Android/issues/1572). 
It is a request to solve a bug that was occurring when the user is trying to sign in via FirebaseUI Auth by using Facebook or Twitter providers. During the sign in process if the user pressed the Android system back button a Toast message with the text "Provider error" would show up.

# Requirements

* Target platforms: Android API 16+ devices. <br>

**Given** the User tries to sign in with _Access Interface_ <br>
**When** the _Access Interface_ sign in flow starts<br>
  **And** the User presses the Android system back button<br>
**Then** the User is prompted back to the FirebaseUI provider choose screen <br>
  **And** a Toast message with the text “Sign in process canceled” is shown. <br>

_Access Interface_ <br>
| Facebook |<br>
| Twitter  |<br>

![User Case of the Issue](https://i.imgur.com/KVIv06l.png)
_Figure 1 - UML Use Case Diagram representing User possible actions in the context of the issue_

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

The source files modified on this issue were:
* Addition of a new error code named CANCELED_BY_USER
   * _**com.firebase.ui.auth.ErrorCodes.java**_ - this file contains error codes and friendly messages regarding those codes

* Changes in the implementation of onCancel() callback response
   * _**com.firebase.ui.auth.data.remote.FacebookSignInHandler.java**_ - this files contains the implementation logic of the facebook login callbacks (failure, cancel, success)

# Fix source code

Our fix was done by first creating a new error code in _ErrorCodes.java_ named "**CANCELED_BY_USER**" with a corresponding details message targetting the developers log.

![ErrorCodes.java](https://i.imgur.com/9KJSUPJ.png)

Then, we corrected the implementation of the _onCancel()_ callback with the new error code and a proper message to the user.

![FacebookSignInHandler.jav](https://i.imgur.com/fy0kQjL.png)

# Submit the fix 

Before submitting the pull request, we need to comply with two requirements of quality standards.

* The first one is the Travis CI build, all changes must comply with the project guidelines and build should pass. 
* The second on is the acceptance of a Contributor License Agreement that states that we own the intellectual property that is being PR'ed.

A Pull Request on the FirebaseUI-Android project's Github with our fix to this issue can be found at https://github.com/firebase/FirebaseUI-Android/pull/1630. Although it hasn't been merged yet, we already passed the necessary checks before the code review.

