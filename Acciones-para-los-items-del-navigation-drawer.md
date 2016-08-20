# Descripción 

## Creamos un ID para el navigationView

Añadimos la siguiente linea en el archivo .xml


android:id="@+id/myNavigationView"

## Creamos el objeto de navigationView en el archivo .java

NavigationView myNavigationView = (NavigationView) findViewById(R.id.myNavigationView);

myNavigationView.setNavigationItemSelectedListener(this);

## Debemos añadir la siguiente linea al nombre de la clase

implements NavigationView.OnNavigationItemSelectedListener


## Debemos crear un metodo en el que se especificaran las acciones de cada item

 @Override
    
public boolean onNavigationItemSelected(MenuItem item){


        switch(item.getItemId()){

            case R.id.opcion_nav1:

                Toast.makeText(this, "option 1 navigation selected", Toast.LENGTH_SHORT).show();

                break;
        }

        return false;

    }

**Nota** Importamos la siguiente libreria

import android.support.design.widget.NavigationView;


## Cerrando el navigationView al hacer clic en el item

import android.support.v4.view.GravityCompat;