Developing apps usually we feed it with data from a BackEnd o BaaS, probably want to keep it working without internet so we need to store information in a Database or SharedPreferences and if we want to improve the performance we will need to implement a cache strategic.

So, we can have multiple sources of data and the true is that our views don't need to know that. For that we use the Repository Pattern to abstract the data source from the UI (our Activities/Fragments) or in case you use MVP from our Presenters.

![](http://hannesdorfmann.com/images/repository_pattern.png)

