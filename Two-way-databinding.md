Android databinding library include two way databinding solution. We have 2 types of expression:
* ```@{expression}``` - use only ```get``` fields from model. If you use ```ObservableField``` you will receive all changes after call ```.notify()``` method. But you shouldn't receive changes from widget. 
* ```@={expression}``` - use getter and setter. All changes from widget can be update with [InverseBindingAdapter](https://developer.android.com/reference/android/databinding/InverseBindingAdapter). Android databinding have many InverseBindingAdapter implementations. But can use your custom solution.

This example receive all changes from ```EditText``` and set it to object - ```ObservableField<String>```. Another widget ```TextView``` subscribe to model changes. Simple words, each typed symbol in ```EditText``` will fall to ```TextView```.
```
<LinearLayout
       style="@style/TwoWayChildItem">
       <EditText
             style="@style/TwoWayChildWidget"
             android:text="@={model.text}"/>
       <TextView
             style="@style/TwoWayChildWidget"
             android:hint="@string/two_way_result"
             android:text="@{model.text}"/>
</LinearLayout>
```