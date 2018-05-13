Everyone who use ``Dagger 2`` and `Databinding` faced a problem - inject dependency in `@BindingAdapter` method.
This problem is explained that `Dagger 2` couldn't inject dependency in `static` method. In the same time I didn't find no one solution on [developer android documentation](https://developer.android.com/reference/android/databinding/BindingAdapter). Is it possible? Yes, now we discuss, how to unite `Dagger 2` and `Databinding`.

# Problem
The popular case when we may need `Dagger` injection in static method - is abstract dependency.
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