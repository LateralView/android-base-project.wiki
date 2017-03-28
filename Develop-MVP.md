This brach contains the base files for MVP and an example application for the `MainActivity`. 

Considerations:

In this architecture inject methods for `BaseActivity` and `BaseFragment` are no longer necessary. Also a `PresenterModule` it's been added under the `ui.presenter` package. 

```
@Singleton
@Component(
      modules = {
            AppModule.class,
	    NetModule.class,
	    RepositoryModule.class,
            PresenterModule.class
      }
)
public interface AppComponent
{
   void inject(MainActivity activity);
}
```

`PresenterModule` contains all presenter providers.

```
@Module
public class PresenterModule
{
	@Provides
	public MainPresenter providesMainPresenter()
	{
		return new MainPresenter();
	}
}
```

`BaseActivity` and `BaseFragment` injects the Presenter witch type is defined by the class that is extending from it. Also the `initDependences` abstract method it's been added to let the Activity or the Fragment do this operation.

```
public abstract class BaseActivity<T extends BasePresenter> extends AppCompatActivity
{
   ...

   @Inject
   protected T mPresenter;

   @Override
   protected void onCreate(Bundle savedInstanceState)
   {
      super.onCreate(savedInstanceState);
      
      initDependencies(MyApp.getAppComponent());
   }

   protected abstract void initDependencies(AppComponent appComponent); 

   @Override
   public View onCreateView(View parent, String name, Context context, AttributeSet attrs)
   {
      if (mPresenter != null)
      {
         mPresenter.attachView(this);
      }

      return super.onCreateView(parent, name, context, attrs);
   }

   @Override
   protected void onDestroy()
   {
     if (mPresenter != null)
     {
        mPresenter.detachView();
     }

     super.onDestroy();
   }
   ...
}
```

`BasePresenter` it's been added witch be extended by our Presenters. View interface type should be specified.

```
public class MainPresenter extends BasePresenter<MainView>
{
    ...
}
```