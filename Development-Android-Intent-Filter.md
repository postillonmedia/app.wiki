##### Steady #####
Filter: `postillon://steady-auth`

Command: `adb shell am start -W -a android.intent.action.VIEW -d "postillon://steady-auth" com.postillon`  

##### Article #####
Filter: `postillon://article`

Command: `adb shell am start -W -a android.intent.action.VIEW -d "postillon://article" com.postillon`  

##### Web #####
Filter:
* `http(s)://der-postillon.com`
* `http(s)://www.der-postillon.com`
* `http(s)://the-postillon.com`
* `http(s)://www.the-postillon.com`

Command: `adb shell am start -W -a android.intent.action.VIEW -d "http://der-postillon.com/2018/02/milliardenboni.html" com.postillon`  