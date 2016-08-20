

## Hacer que el menu del navigation drawer ocupe toda la pantalla

 Se añade esta linea 
**android:fitsSystemWindows="true"**   en la etiqueta <android.support.v4.widget.DrawerLayout

## Para colocar los iconos de la toolbar en negro se elimina la etiqueta

 app:theme="@style/ThemeOverlay.AppCompat.Dark"

## Para cambiar el color de las letras del menu de opciones 

<style name="mystyle">

        <item name="android:textColor">#FF0000</item>

</style>

app:theme="@style/myStyle"

## Metodo para bloquiara boton hacia atras

@Override
    public void onBackPressed() { }
       


**Nota:** 
Si se quiere que al hacer en boton hacia atras se salga de la aplicacion utilizamos la siguiente linea de codigo

moveTaskToBack(true);

## Comunicacion entre actividades

1) Se crea el en el xml **android:onClic="submitOrder"**

2) Se instancia la clase de la actividad **setContentView(R.layout.activity_main2);**

3) Se crea el metodo 

 public void submitOrder(View view){

        Intent ListSong = new Intent(getApplicationContext(), Main2Activity.class);

        startActivity(ListSong);
    }

**Nota** Para esto se necesitan las librerias

import android.content.Intent;

import android.view.View;

## Librerias

import android.widget.Toast;

import android.support.design.widget.NavigationView;

import android.support.v4.view.GravityCompat;

import android.view.View;

import android.widget.TextView;

import android.content.Intent;