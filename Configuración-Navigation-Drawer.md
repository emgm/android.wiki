# Configuración Navigation Drawer

## 1) Incluir dependencias

Debemos incluir la dependencia design en el archivo build.gradle(Module.app)

compile 'com.android.support:design:23.4.0'

**Nota:**

Se recomienda utilizar una versión mayor o igual a la 23.4.0 para la librería design

## 2) Modificamos el layout principal donde va a estar el navigation drawer

### 2.1) Incluimos la libreria del drawer y el navigation view

<?xml version="1.0" encoding="utf-8"?>

<android.support.v4.widget.DrawerLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent"



    tools:context="emgm.navigationdrawer.MainActivity">

    <LinearLayout

        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:orientation="vertical"

        >

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Hello World!" />


    </LinearLayout>


    <android.support.design.widget.NavigationView

        android:layout_width="wrap_content"
        android:layout_height="match_parent"
        app:menu="@menu/menu_navigation"
        android:layout_gravity="start"
        >


    </android.support.design.widget.NavigationView>



</android.support.v4.widget.DrawerLayout>

### 2.2)








