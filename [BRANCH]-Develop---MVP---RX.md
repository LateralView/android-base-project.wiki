This branch was build using MVP (Model View Presenter) to have Views (Activities/Fragmments) dummies as possible and Repository Pattern to abstract the different data sources.

The most importan libraries in this architecture are:
- Dagger2 for Dependency Injection. The idea is to use Dependency Inversion to abstrac the diferents clases and prevent changes in the usage of them. Also using DI we are force to build a testeable code in case we want to do Unit Testing.
- RxAndroid for Background Processing. The idea is to have an application with fluid UI and for that hard work should be done in the background, thats mean, not in the UI Thread. We try to have RX in our Repositories and Presenters but not in the Views (Activities/Fragments).
- Retrofit2 for networking using a few of interceptors which allow us to use RX in the networking layer, logs with Stheto, and we made a few configurations on the HTTP cache to support offline mode in our Applications (See RetrofitManger.java).
- Butterknife for View Binding.
- Glide for Image Loading.
- Leak Canary for memory leaks detection.
- Firebase Analytics and Crashlytics. 
