# The issue
The issue can be found at [#1572](https://github.com/firebase/FirebaseUI-Android/issues/1611). 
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

Changes to the source code files

***

To fix this issue, was necessary to change 4 files.

Changes made to AuthUiActivity.java:

![AuthUiActivity.java](https://i.imgur.com/IWEIioc.png)

Changes made to strings.xml:

![strings.xml](https://i.imgur.com/vWhtezq.png)

Changes made to ErrorCodes.java:

![ErrorCodes.java](https://i.imgur.com/3P67Vjb.png)

Changes made to SocialProviderResponseHandler.java:

![SocialProviderResponseHandler.java](https://i.imgur.com/6N2y4in.png)

***

# Design of the fix

The solve this issue was necessary to add a new test condition on the failure handler to verify if the current error is a FirebaseAuthInvalidUserException. When the error is of the expected type, adds a message to the UI to inform the user about the inactive account problem. 

# Submit the fix

Before submitting the pull request, we need to comply with two requirements of quality standards.

* The first one is the Travis CI build, all changes must comply with the project guidelines and build should pass. 
* The second on is the acceptance of a Contributor License Agreement that states that we own the intellectual property that is being PR'ed.

A Pull Request on the FirebaseUI-Android project's Github with our fix to this issue can be found at https://github.com/firebase/FirebaseUI-Android/pull/1632. Although it hasn't been merged yet, we already passed the necessary checks before the code review.

