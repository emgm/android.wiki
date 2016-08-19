#  Guia de comandos generales

## Hacer que el menu del navigation drawer ocupe toda la pantalla

 Se añade esta linea 
**android:fitsSystemWindows="true"**   en la etiqueta <android.support.v4.widget.DrawerLayout

## Para colocar los iconos de la toolbar en negro se elimina la etiqueta

 app:theme="@style/ThemeOverlay.AppCompat.Dark"

## Para cambiar el color de las letras del menu de opciones 

//

<style name="mystyle">

        <item name="android:textColor">#FF0000</item>
    </style>

app:theme="@style/myStyle"

