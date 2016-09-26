
To use ParallexViewPagerAndroid , Add it as a module in your Project in Android Studio. 




### Initial Steps

At first, let extend Activity with BaseActivity provided by library (this activity using the AppCompatActivity from android support library) and implement ScrollTabHolder interface & ViewPager.OnPageChangeListener.


### Creating Layout 

After extending the activity, let’s write the layout file for this activity.

<RelativeLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content">

    <android.support.v7.widget.Toolbar
        android:id="@+id/toolbar"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:background="#f00"
        android:minHeight="?attr/actionBarSize">
    </android.support.v7.widget.Toolbar>

    <FrameLayout
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:layout_below="@id/toolbar"
    >

        <android.support.v4.view.ViewPager
            android:id="@+id/view_pager"
            android:layout_width="match_parent"
            android:layout_height="match_parent"
        />

        <RelativeLayout
            android:id="@+id/ activity_proxie_header "
            android:layout_width="match_parent"
            android:layout_height="@dimen/parallax_header_height">

            <ImageView
                android:id="@+id/image_view"
                android:layout_width="match_parent"
                android:layout_height="match_parent"
                android:background="#0f0"
            />
            <com.careers.parallaxeffectdemo.SlidingTabLayout
                android:id="@+id/sliding_tabs"
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:layout_alignParentBottom="true"
                android:background="@android:color/white"/>
        </RelativeLayout>
    </FrameLayout>

</RelativeLayout>


### Create Viewpager with Tabs and Set Adapter

Here I use the SlidingTabLayout library for creating the tabs. And also assign a height to parallaxHeader.

    // Now in activity onCreate() initialize values 
    parallaxHeader=(RelativeLayout) findViewById(R.id.activity_proxie_header);
    headerHeight=getResources().getDimensionPixelSize(R.dimen.parallax_header_height);
    
    // where mMinHeaderTranslation define in BaseActivity.   
    mMinHeaderTranslation = -getResources().getDimensionPixelSize(R.dimen.min_header_translation);   
   
    // Also create the adapter for ViewPager (see below) and set the adapter to ViewPager;
    ViewPager pager = (ViewPager) findViewById(R.id.view_pager);
    adapter = new PagerAdapter(getSupportFragmentManager());
    adapter.setTabHolderScrollingContent(this);
    pager.setAdapter(adapter);
 
Create Adapter for  View Pager

Let’s write the adapter for View Pager , Here I am assuming that you are using the FragmentPagerAdapter;

    //Now declare the fields in Adapter :

    private SparseArrayCompat<ScrollTabHolder> mScrollTabHolders;
    private ScrollTabHolder mListener;

    // Initialize mScrollTabHolder in constructor of Adapter and create a method to set the ScrollTabHolder listener.

    public void setTabHolderScrollingContent(ScrollTabHolder listener) {
      mListener = listener;
    }

    // And a method to get the tab holder

    public SparseArrayCompat<ScrollTabHolder> getScrollTabHolders() {
      return mScrollTabHolders;
    }

    // Now let’s override and write adapter’s getItem(int position) method which return the Fragment for each position.

    ScrollViewTab fragment = new ScrollViewTab();
    Bundle bundle = new Bundle();
    bundle.putInt(Constant.ARG_POSITION, position);
    bundle.putInt(Constant.SCROLL_HEADER_HEIGHT, getResources().getDimensionPixelSize(R.dimen.parallax_header_height));
    fragment.setArguments(bundle);

    mScrollTabHolders.put(position, fragment);
    if (mListener != null) {
      fragment.setScrollTabHolder(mListener);
    }

Here we are setting the bundle for fragment which have the position of fragment and header height (both of the fields     
are necessary) both keys 'ARG_POSITION' & 'SCROLL_HEADER_HEIGHT' defined in Constant interface.
Also we are putting each fragment in mScrollTabHolder and setting the listener to each fragment.

### Handle the transition Animation

After creating and setting the Adapter for View Pager, Let’s handle the translation Animation in activity.

    // In onPageSelected(int position)method write 

    SparseArrayCompat<ScrollTabHolder> scrollTabHolders = adapter.getScrollTabHolders();
    ScrollTabHolder currentHolder = scrollTabHolders.valueAt(position);
    currentHolder.adjustScroll((int) (parallaxHeader.getHeight() + ViewHelper.getTranslationY(parallaxHeader)), (int)     
    (headerHeight));

    And now in onScroll(View view, int pagePosition)method, write
 
    if (pager.getCurrentItem() == pagePosition) {
    if (view instanceof AbsListView){
    // for ListView
    int scrollY = Utils.getScrollY((AbsListView) view, headerHeight);
    ViewHelper.setTranslationY(parallaxHeader, Math.max(-scrollY, mMinHeaderTranslation));
    } else {
     // for NotifyingScrollView
     parallaxHeader.setTranslationY(Math.max(-view.getScrollY(), mMinHeaderTranslation));
     }
    }

Also Override the getMinActionBarHeight() method defined in BaseActivity.
Method by default return the ActionBarHeight ,override this method and return toolbar + tabLayout height .
