RecyclerView - it's popular Android widget for list data presentation. MWWM Wrapper propose next solutions for bind [RecyclerView.Adapter](https://developer.android.com/reference/android/support/v7/widget/RecyclerView.Adapter) uses [Android DataBinding](https://developer.android.com/topic/libraries/data-binding/) framework. We advice use DI framework  for soft coupling between components.

# 1. Bind adapter 
Library contains stock binding adapters for bind RecyclerView adapter and data list:
```
<data>
        <variable
                name="dataList"
                type="java.util.List"/>
        <variable
                name="adapter"
                type="android.support.v7.widget.RecyclerView.Adapter"/>
</data>

<android.support.v7.widget.RecyclerView
                xmlns:app="http://schemas.android.com/apk/res-auto"
                android:layout_width="match_parent"
                android:layout_height="match_parent"
                android:orientation="vertical"
                app:layoutManager="android.support.v7.widget.LinearLayoutManager"
                bindAdapter="@{adapter}"
                bindList="@{dataList}"/>
```
**bindAdapter** - attribute for bind RecyclerView.Adapter<br>
**bindList** - attribute for bind data list which should use in _adapter_

Your RecyclerView.Adapter must implement 
```by.mvvmwrapper.adapter.UpdateAdapter``` interface to match list data with adapter and update list after changes. Or you can use ```by.mvvmwrapper.adapter.BaseRecyclerViewAdapter```

Adapter example:
```
public class ColorAdapter extends BaseRecyclerViewAdapter<String, ColorAdapter.ViewHolder> {

    @Inject
    public ColorAdapter() {
    }

    @Override
    protected int getLayoutRes(int viewType) {
        return R.layout.adapter_color;
    }

    @NonNull
    @Override
    protected ColorAdapter.ViewHolder createViewHolder(@NonNull ViewDataBinding binding, int viewType) {
        return new ViewHolder((AdapterColorBinding) binding);
    }

    public class ViewHolder extends BaseRecyclerViewAdapter.ViewHolder<String, AdapterColorBinding> {

        ViewHolder(AdapterColorBinding binding) {
            super(binding);
        }

        @Override
        protected void bind(@NonNull String item) {
            mBinding.setColor(Color.parseColor(item));
        }
    }
}
```
adapter_color.xml
```
<?xml version="1.0" encoding="utf-8"?>
<layout xmlns:android="http://schemas.android.com/apk/res/android">

    <data>
        <variable name="color" type="Integer"/>
    </data>

    <View
            android:layout_width="100dp"
            android:layout_height="100dp"
            android:background="@{color}"/>

</layout>
```


# 2. Custom BindinAdapter solution
You can create custom [BindingAdapter](https://developer.android.com/reference/android/databinding/BindingAdapter)