### What is Nimble?

Nimble is a small, quick and flexible [MVP](https://github.com/lenguyenthanh/nimble/wiki/MVP) library for Android.

### Why Nimble?

* Nimble provides simple base classes to implement [MVP](https://github.com/lenguyenthanh/nimble/wiki/MVP) simple.
* Nimble is simple has less than 500 lines of code. So it is easy to read and understand. You cat get familiar with it in just 30 minutes.
* Nimble has well tested code (more than 85% code [coverage](https://codecov.io/github/lenguyenthanh/nimble?branch=master)) so you can confident when using it.
* Nimble is designed to be flexible. So you can use it any way you. It can be used perfectly with Dagger or you can manage it manually.
* Nimble provides mechanism to manage the life cycle of the view for you.
* Nimble provides mechanism to save data when activity/fragment/view is recreated throws Bundle class.

### Usage
Nimble has two basic interfaces [NimbleView](https://github.com/lenguyenthanh/nimble/blob/master/nimble-core/src/main/java/com/lenguyenthanh/nimble/NimbleView.java) and [NimblePresenter](https://github.com/lenguyenthanh/nimble/blob/master/nimble-core/src/main/java/com/lenguyenthanh/nimble/NimblePresenter.java). They are base interfaces for ant views and presenters.

You should follow these steps to create a MVP component in your application:

1. Create a View interface which must extents NimbleView:

  ```java
  public interface MainView extends NimbleView {
      void showUser(User user);
  }
  ```
2. Create a Presenter interface which must extent [NimblePresenter](https://github.com/lenguyenthanh/nimble/blob/master/nimble%2Fsrc%2Fmain%2Fjava%2Fcom%2Flenguyenthanh%2Fnimble%2FNimblePresenter.java) with View generic like:

  ```java
  public interface MainPresenter extends NimblePresenter<MainView> {
      void getUser();
  }
  ```
3. Implement your Presenter which should extent [BasePresenter](https://github.com/lenguyenthanh/nimble/blob/master/nimble-core/src/main/java/com/lenguyenthanh/nimble/BasePresenter.java):

  ```java
  public class MainPresenterImpl extends BasePresenter<MainView> implements MainPresenter {
      public void getUser(){
          User user = new User();
          getView().showUser(user);
      }
  }
  ```
4. Implement your View which should extent base a Nimble Views such as [NimbleActivity](https://github.com/lenguyenthanh/nimble/blob/master/nimble-core/src/main/java/com/lenguyenthanh/nimble/view/NimbleActivity.java) and implments your View interface:

  ```java
  public class MainActivity extends NimbleActivity<MainView> implements MainView {
      private MainPresenter presenter;

      @Override
      protected MainPresenter presenter() {
          if(presenter == null){
              presenter = new MainPresenter();
          }
          return presenter;
      }

      void onButtonClicked(){
          presenter().getUser();
      }
  }
  ```

### Example
* [Simple Example](https://github.com/lenguyenthanh/nimble/tree/master/nimble-example)
* [Dagger 2 Example](https://github.com/lenguyenthanh/nimble/tree/master/nimble-dagger2)