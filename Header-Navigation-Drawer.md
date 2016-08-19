# Creamos el archivo header_navigation_drawer.xml

<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"

    android:orientation="vertical"
    android:layout_width="match_parent"
    android:layout_height="120sp"
    android:background="@color/colorPrimary"
    android:padding="@dimen/activity_horizontal_margin"
    android:gravity="bottom"
    >

   <ImageView

       android:layout_width="wrap_content"
       android:layout_height="wrap_content"

       android:src="@drawable/ic_logo"

       />

    <TextView

        android:layout_width="wrap_content"
        android:layout_height="wrap_content"

        android:text="My Profile"
        android:textColor="@android:color/white"

        />

</LinearLayout>

# incluimos el archivo header_navigation_drawer.xml 

Se incluye en el layout principal del navigation drawable

app:headerLayout="@layout/header_navigation_drawer"
