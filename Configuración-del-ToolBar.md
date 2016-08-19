# Guia de Configuración 


**1) Modificamos el archivo styles.xml**

Cambiamos DarkActionBar por NoActionBar

**2) Creamos el layout toolbar.xml**

<?xml version="1.0" encoding="utf-8"?>

<android.support.v7.widget.Toolbar xmlns:android="http://schemas.android.com/apk/res/android"

    xmlns:app="http://schemas.android.com/apk/res-auto"

    android:orientation="vertical"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:background="@color/colorPrimary"

    app:theme="@style/ThemeOverlay.AppCompat.Dark"
    app:popupTheme="@style/ThemeOverlay.AppCompat.Light"
    >

</android.support.v7.widget.Toolbar>

**3) incluimos el layout toolbar**


 <include layout="@layout/toolbar"

        android:id="@+id/myToolBar"
        />


**4) Creamos el archivo del menu**

Archivo menu_toolbar.xml

<?xml version="1.0" encoding="utf-8"?>
<menu xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    >

    <item

        android:id="@+id/opcion1"
        android:title="@string/opcion1"

        />

    <item

        android:id="@+id/opcion2"
        android:title="@string/opcion2"

        />

    <item

        android:id="@+id/opcion3"
        android:title="@string/opcion3"

        />

    


</menu>

**5) Modificamos el archivo .java**

Debemos tener en cuenta los siguientes aspecto

### 5.1) Incluir librerías necesarias

import android.support.v7.widget.Toolbar;

import android.view.Menu;

import android.view.MenuItem;

### 5.2)  Crear objeto

 Toolbar my_ToolBar = (Toolbar) findViewById(R.id.myToolBar);
 
setSupportActionBar(my_ToolBar); // se da soporte para todas las versiones

### 5.3) Crear metodos


**5.3.1) Con este metodo se instancian los elementos de la toolbar**

 @Override
    public boolean onCreateOptionsMenu(Menu menu){

        getMenuInflater().inflate(R.menu.menu_toolbar, menu);



        return super.onCreateOptionsMenu(menu);

    }

**5.3.2) Con este metodo se definen las acciones de los elementos de la toolbar**

    @Override
    public boolean onOptionsItemSelected(MenuItem item){

        switch(item.getItemId()){

            case R.id.opcion1:

                Toast.makeText(this, "option update account selected", Toast.LENGTH_SHORT).show();
                break;

            case R.id.opcion2:

                Toast.makeText(this, "option about selected", Toast.LENGTH_SHORT).show();
                break;

            case R.id.opcion3:

                finish();
                break;


        }

        return super.onOptionsItemSelected(item);

    }

**Nota:** la libreria Toast se requiere si se va hacer pruebas mostrando un mensaje emergente al hacer clic en las opciones del menu

import android.widget.Toast;


### 5.3) Añadir action search al toolbar

Para añadir esta opcion hacemos los siguentes pasos en el archivo menu_toolbar.xml:

**5.3.1) añadimos el icono en el directorio drawable y creamos la variable en el archivo string**

**5.3.2) añadimos la siguiente linea  en el encabezado**

 xmlns:app="http://schemas.android.com/apk/res-auto"

**5.3.3) añadimos**

<item

        android:id="@+id/menu_search"
        android:title="@string/menu_search"
        android:icon="@drawable/ic_search"
        app:showAsAction="ifRoom|collapseActionView"
        app:actionViewClass="android.support.v7.widget.SearchView"

        />
