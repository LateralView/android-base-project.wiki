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