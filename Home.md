
![](https://upload.wikimedia.org/wikipedia/pt/2/2b/Feuporto.png)


**Students:**<br>
Erica Lima - up201802163@fe.up.pt<br>
Felipe Gouveia – up201802164@fe.up.pt <br>
José Ustra - up201708895@fe.up.pt


# The Issue 1
The issue can be found at https://github.com/firebase/FirebaseUI-Android/issues/1572. 
It is a request to solve a bug that was occurring when the user is trying to sing in via firebase auth UI by using facebook or twitter provider. During the sign in process if the user press android back the system will show the toast message "Provider error". 

# Requirements

All android devices. <br>

**Give** the user tries to sign in with _<Access Interface>_<br>
**When** the sign in flow<br>
**And** the user press back<br>
**Then** FirebaseUI displays “The sign in process was canceled” <br>
_<Access Interface>_<br>
| Facebook |<br>
| Twitter  |<br>

