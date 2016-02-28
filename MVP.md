
### Android Model-View-Presenter(MVP)
MVP is a architectural pattern, and is to used mostly for front end. It has three main parts:
* The **model** should be a simple Java object, is used to store data to present to user.
* The **View** is used to display data to user. It should be a [passive view](http://martinfowler.com/eaaDev/PassiveScreen.html).
* The **presenter** acts upon the model and the view. It retrieves data from repositories (the model), and formats it for display in the view.

There are some other definitions which specifics for Android (Thanks [Christian](https://twitter.com/panavtec) for his great [article](http://panavtec.me/modeling-presentation-layer/)):
* **Android view**: Just an Android component, something that extends from android.view.View
* **View**: The view interface to communicate from your presenter to your view implementation, it can be implemented in your preferred Android component, sometimes is better to use an Activity others a Fragment or maybe a Custom View.
* **Screen**: A screen is more a user concept, the user gets the feeling that the phone is navigating between windows, but we can represent this in Android with Activities or replacing fragments/views in the same Activity. So it depends on the perception that the user gets and usually represents all the content that you can see in the view.

More details soon...