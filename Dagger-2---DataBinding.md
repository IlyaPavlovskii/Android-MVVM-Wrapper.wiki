Everyone who use ``Dagger 2`` and `Databinding` faced a problem - inject dependency in `@BindingAdapter` method.
This problem is explained that `Dagger 2` couldn't inject dependency in `static` method. In the same time I didn't find no one solution on [developer android documentation](https://developer.android.com/reference/android/databinding/BindingAdapter). Is it possible? Yes, now we discuss, how to unite `Dagger 2` and `Databinding`.

# Problem
Abstract dependency `RecyclerView.Adapter` the popular case when we may need `Dagger` injection in static method.
For example:
```
@BindingAdapter("bindSampleAdapter")
public static void bindAdapter(@NonNull RecyclerView recyclerView, @Nullable List<SampleItem> list) {
        if (list != null) {
            if (recyclerView.getAdapter() == null) {
                // Injection problem
                RecyclerView.Adapter adapter = new SampleItemAdapter();
                recyclerView.setAdapter(adapter);
            }
        if (recyclerView.getAdapter() instanceof UpdateAdapter) {
           ((UpdateAdapter) recyclerView.getAdapter())
                .update(list);
        }
    }
}
```
This is classic solution for bind `RecyclerView.Adapter` and data to widget. 
In this case the biggest problem - injection android `RecyclerView.Adapter`. Solution from above is wrong. We are violating [SOLID](https://en.wikipedia.org/wiki/SOLID) `D` principle. This problem must resolve our DI framework, in our case - `Dagger 2`. But `Dagger 2` have no permission to injection into static methods. 
# Solutions
## 1. Static Dagger component link
You may store global(singleton) static link on the Dagger component which resolve `RecyclerView.Adapter` dependency. 

```
@BindingAdapter("bindSampleAdapter")
public static void bindAdapter(@NonNull RecyclerView recyclerView, @Nullable List<SampleItem> list) {
       //... Code from above 
       RecyclerView.Adapter adapter = Injector
                 // Main application component
                .getApplicationComponent()
                 // Subcomponent which resolve all `RecyclerView.Adapter` dependencies
                .getRecyclerViewAdapterSubcomponent()
                .inject();
       //...
}
```
Dagger injector.
```
public class Injector {
    private Injector() {
    }

    private static ApplicationComponent sApplicationComponent;

    public static void init(App app) {
        sApplicationComponent = DaggerApplicationComponent.builder()
                .application(app)
                .build();
        sApplicationComponent.inject(app);
    }

    public static ApplicationComponent getApplicationComponent() {
        return sApplicationComponent;
    }
}
```
## 2. Dispose of static `@BindingAdapter` method
Based on Google documentation `DataBindingUtil` have very interesting method - [setDefaultComponent](https://developer.android.com/reference/android/databinding/DataBindingUtil#setdefaultcomponent)
When instance method `BindingAdapters` are used, the class instance for the binding adapter is retrieved from the `DataBindingComponent`. All we need to do it's create `DataBindingComponent` (subcomponent) and connect it to main android component. If we create another Component (not subcomponent) we must include all the necessary modules with provide methods to this component. But now we use the Dagger 2 DI framework and we can connect subcomponent which can bring all dependencies from top level component. 
```
@Subcomponent
public interface DaggerBindingComponent extends android.databinding.DataBindingComponent {
    @Subcomponent.Builder
    interface Builder {
        DaggerBindingComponent build();
    }
}
```
Set `DataBindingComponent` during the initialization DI phase.
```
public class Injector {
    private Injector() {
    }

    private static ApplicationComponent sApplicationComponent;

    public static void init(App app) {
        // Build main android component
        sApplicationComponent = DaggerApplicationComponent.builder()
                .application(app)
                .build();
        sApplicationComponent.inject(app);

        // Build dagger binding subcomponent and set it like default databinding component 
        DataBindingUtil.setDefaultComponent(sApplicationComponent
                .daggerBindingComponentBuilder()
                .build());
    }

    public static ApplicationComponent getApplicationComponent() {
        return sApplicationComponent;
    }
}
```
Now we can create `@BindingAdapter` without static `signature`. 
```
// Make singleton instance. Each time when `@BindingAdapter` calls resolver method, Dagger must provide it. 
// Dagger 2 have limitation of constructor injection: object may have only @Singleton scope either no scopes.
// You can also create your Dagger Module and include it to DaggerBindingComponent. 
// Unfortunately you mustn't create DaggerBindingComponent in another than ApplicationScope(root dagger scope), 
//proceeding from this I suggest use only constructor injection. 
@Singleton
public class ColorsBindingAdapter {
    // RecyclerView.Adapter provider
    @NonNull
    private final Provider<? extends RecyclerView.Adapter> mAdapterProvider;

    // Mark constructor injection with requesting an injection of ColorAdapter instance provider
    @Inject
    public ColorsBindingAdapter(@NonNull Provider<ColorAdapter> adapterProvider) {
        mAdapterProvider = adapterProvider;
    }

    // NON STATIC BindingAdapter
    @BindingAdapter("bindColorAdapter")
    public void bindColorAdapter(@NonNull RecyclerView recyclerView, @Nullable List<String> list) {
        if (list != null) {
            if (recyclerView.getAdapter() == null) {
                // If RecyclerView adapter is empty we make request to create new instance of RecyclerView.Adapter
                RecyclerView.Adapter adapter = adapterProvider.get();
                recyclerView.setAdapter(adapter);
            }
            if (recyclerView.getAdapter() instanceof UpdateAdapter) {
                ((UpdateAdapter) recyclerView.getAdapter())
                        .update(list);
            }
        }
        // You can use this solution
        //RootBindingAdapter.bindAdapter(mAdapterProvider, recyclerView, list);
    }
}
```
The main limitation of this solution - lack of opportunity to use other than root application scope. 
But now you can make your routine work faster. 
I hope you will make more solutions to this project.