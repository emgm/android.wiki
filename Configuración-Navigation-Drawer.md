# Configuración Navigation Drawer

## 1) Incluir dependencias

Debemos incluir la dependencia design en el archivo build.gradle(Module.app)

compile 'com.android.support:design:23.4.0'

**Nota:**

Se recomienda utilizar una versión mayor o igual a la 23.4.0 para la librería design

## 2) Modificamos el layout principal donde va a estar el navigation drawer

### 2.1) Creamos el archivo menu_navigation

Este va a contener los item del menu del navigation

 <item

        android:id="@+id/opcion_nav1"
        android:title="@string/opcion_nav1"

        />

    <item

        android:id="@+id/opcion_nav2"
        android:title="@string/opcion_nav2"

        />

### 2.2) Incluimos la libreria del drawer y el navigation view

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
 <include layout="@layout/toolbar"

            android:id="@+id/myToolBar"
            />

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
        />


    </android.support.design.widget.NavigationView>



</android.support.v4.widget.DrawerLayout>

### 2.3) Creacion del boton para el navigation Drawer

**2.3.1) Añadimos el atributo en el encabezado del navigation Drawer Layout**

 android:id="@+id/drawerLayout"

**2.3.2) Importamos las librearias y creamos las variables  con los objetos en el archivo .java**

Librerias ->

import android.support.v4.widget.DrawerLayout;
import android.support.v7.app.ActionBarDrawerToggle;

 Variable -> 

ActionBarDrawerToggle toggle;

Objetos -> 

DrawerLayout myDrawerLayout = (DrawerLayout) findViewById(R.id.drawerLayout);

DrawerLayout myDrawerLayout = (DrawerLayout) findViewById(R.id.drawerLayout);

toggle = new ActionBarDrawerToggle(this, myDrawerLayout, R.string.open, R.string.close);

myDrawerLayout.addDrawerListener(toggle);

toggle.syncState();

**2.3.3) Añadimos las siguientes lineas en el archivo .java para el icon Home**

getSupportActionBar().setDisplayHomeAsUpEnabled(true);


**2.3.4) Añadimos las siguiente linea para definir la accion en el metodo onOptionsItemSelected**

if(toggle.onOptionsItemSelected(item)){

            return true;

        }


**Link del videotutorial**

https://www.youtube.com/watch?v=2Q-5nZVmI2E



