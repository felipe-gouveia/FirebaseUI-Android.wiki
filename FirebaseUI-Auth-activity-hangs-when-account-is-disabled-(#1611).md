# The issue
The issue can be found at [#1611](https://github.com/firebase/FirebaseUI-Android/issues/1611). 
When you have a disabled account in Firebase console and try to login through FirebaseUI using that account then the user gets stuck with an animation that never finishes.

The solution proposed to solve this issue, was show a message that tells the user the account is disabled and can not be used to log in. 

The issue was reported informing the following steps to reproduce the problem:

1. Disable test account in Firebase Console
2. Attempt to log in using that account through Firebase UI pre-made activity
3. Wait animation begins at the top of the screen, a translucent overlay appears
4. Activity hangs and never completes. No output or errors of any kind.

# Requirements

* Target platforms: Android API 16+ devices. <br>

**Given* the User tries to sign in with a disabled user account
**And* the User has internet connection
**When* the Facebook sign-in flow starts
**Then* the User sees a loading animation for a few moments
**And* the loading animation stops
**And* a Toast message with the text “Account is disabled by the administrator” is shown. 

![Diagram of Sequence](https://i.imgur.com/7cWqnuU.png)

# Design of the fix

Looking into the problem we understood that the animation was perpetually being shown because of one of this situations:

* Facebook Auth would'nt provide a callback when the sign in failed because of disabled account issues;
* The failed response was not being handled properly

We started by debugging the application sign in process with disabled accounts to understand what was the flow through the implementation. Analyzing the **SocialProviderResponseHandler.java** file we understood that the problem was that we were handled a response callback, but the type of exception being thrown was not being properly handled.

The source files modified on this issue were:
* Addition of a new error message to the user
   * _**app/src/main/res/values/strings.xml**_ - this file contains string values for different texts.

* Addition of a new error code named ERROR_USER_DISABLED
   * _**com.firebase.ui.auth.ErrorCodes.java**_ - this file contains error codes and friendly messages regarding those codes.

* Changes in the implementation of onFailure() callback response
   * _**com.firebase.ui.auth.viewmodel.idp.SocialProviderResponseHandler.java**_ - this files contains the some implementation logic to handle response from the sign in providers and bring the credentials activity up.

* Addition of check for our ERROR_USER_DISABLED code in handleSignInResponse()
   * _**com.firebase.uidemo.auth.AuthUiActivity.java**_ - this files constructs the view for the auth picker screen where the User chooses the provider.

# Fix source code

We added a new value to strings.xml that is meant to be used to display a message to the user when the an error related with sign in of disabled accounts occur.

![strings.xml](https://i.imgur.com/vWhtezq.png)

We created a new error code in _ErrorCodes.java_ named "**ERROR_USER_DISABLED**" with a corresponding details message targetting the developers log.

![ErrorCodes.java](https://i.imgur.com/3P67Vjb.png)

When the User chooses only Facebook as possible provider, the failure fallback will send it to the provider picker screen, then we must add a verification here if we have received our newly created ERROR_USER_DISABLED to display a our strings.xml created message to the user.

![AuthUiActivity.java](https://i.imgur.com/IWEIioc.png)

The onFailure() listener was missing a check if the Exception was an instance of FirebaseAuthInvalidUserException which is the exception thrown when the user tries to sign in with a disabled account. We added this check and handled the exception properly.

![SocialProviderResponseHandler.java](https://i.imgur.com/6N2y4in.png)

***

# Design of the fix

The solve this issue was necessary to add a new test condition on the failure handler to verify if the current error is a FirebaseAuthInvalidUserException. When the error is of the expected type, adds a message to the UI to inform the user about the inactive account problem. 

# Submit the fix

Before submitting the pull request, we need to comply with two requirements of quality standards.

* The first one is the Travis CI build, all changes must comply with the project guidelines and build should pass. 
* The second on is the acceptance of a Contributor License Agreement that states that we own the intellectual property that is being PR'ed.

A Pull Request on the FirebaseUI-Android project's Github with our fix to this issue can be found at https://github.com/firebase/FirebaseUI-Android/pull/1632. **We are happy to say that our Pull Request has been accepted and merged into FirebaseUI's source code**.