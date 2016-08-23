# Descripción

En este archivo encontras una guía para la configuración del menu del navigation drawer

## Abrimos el archivo menu_navigation

Añadimos los atributos de iconos al item

android:icon="@mipmap/ic_notification"

## Para crear grupos

  <item

       android:id="@+id/opcion_nav3"
       android:title="more..."
       >

       <menu>

           <item

               android:id="@+id/verOfertas"
               android:title="@string/verOfertas"
               android:icon="@mipmap/ic_search"

               />

           <item

               android:id="@+id/verPostulaciones"
               android:title="@string/postualaciones"
               android:icon="@mipmap/ic_search"

               />

           <item

               android:id="@+id/curriculum"
               android:title="@string/curriculum"
               android:icon="@mipmap/ic_curriculum"

               />



       </menu>



   </item>
