# Sistema de Rastreo de Transporte (BusTracker)
Este proyecto consiste en una aplicación Android nativa desarrollada en Java que permite la gestión y rastreo de transporte escolar en tiempo real. El sistema conecta tres roles principales:
* **1.	Administrador:** Gestiona conductores, alumnos y rutas.
* **2.	Conductor:** Comparte su ubicación en tiempo real y envía reportes de incidencias.
* **3.	Pasajero (Estudiante/Padre):** Visualiza la ubicación del autobús y recibe notificaciones.

## Requisitos Previos
* **Android Studio:** Versión Igual o superior (recomendado).
* **JDK:** Java Development Kit 1.8 (Java 8).
* **Cuenta de Firebase:** Para base de datos en tiempo real y autenticación.
* **Cuenta de Google Cloud Console:** Para obtener la API Key de Google Maps.

## Capítulo 1: Configuración del Entorno y Gradle
Estos archivos son los cimientos del proyecto. Definen las reglas de construcción y las conexiones externas.

**1.1 Configuración de Nivel Proyecto**
* **Archivo:** `build.gradle` (Project: Bustracker1)
* **Ubicación:** `build.gradle` (Raíz del proyecto)
* **Función:** Define los repositorios globales (Google, Maven) y las versiones de los plugins de Android y Kotlin para todo el proyecto.

### Código Fuente:

```Gradle

buildscript {
    dependencies {
        classpath 'com.google.gms:google-services:4.4.1'
    }
}
// Top-level build file where you can add configuration options common to all sub-projects/modules.
plugins {
    id 'com.android.application' version '8.3.0' apply false
    id 'com.android.library' version '8.3.0' apply false
    id 'com.google.android.libraries.mapsplatform.secrets-gradle-plugin' version '2.0.0' apply false
    id("com.google.gms.google-services") version "4.4.4" apply false
}
task clean(type: Delete) {
    delete rootProject.buildDir
}
```

**1.2 Configuración del Módulo App**

* **Archivo: `build.gradle`** (Module: app)
* **Ubicación:** `app/build.gradle`
* **Función:** Especifica el SDK de Android, el ID de la aplicación (applicationId), y todas las dependencias (Librerías de Firebase, Google Maps, Diseño Material).
* **Importancia:** Aquí es donde se "instalan" las herramientas externas necesarias para que funcione el mapa y la base de datos.

### Código Fuente:

```Gradle

plugins {
    id("com.android.application")
    id("com.google.gms.google-services")
    id 'com.google.android.libraries.mapsplatform.secrets-gradle-plugin'
}
android {
    namespace 'bustracker1'
    compileSdk 34
    defaultConfig {
        applicationId "com.example.bustracker1"
        minSdk 23
        targetSdk 34
        versionCode 1
        versionName "1.0"
        testInstrumentationRunner "androidx.test.runner.AndroidJUnitRunner"
    }
    buildTypes {
        release {
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
        }
    }
    compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }
    buildFeatures {
        viewBinding true
    }
}
dependencies {
    implementation(platform("com.google.firebase:firebase-bom:34.6.0"))
    implementation("com.google.firebase:firebase-analytics")
    implementation 'androidx.appcompat:appcompat:1.4.2'
    implementation 'com.google.android.material:material:1.6.1'
    implementation 'androidx.constraintlayout:constraintlayout:2.1.4'
    implementation 'com.google.firebase:firebase-auth:21.0.6'
    implementation 'com.google.firebase:firebase-database:20.0.5'
    implementation 'com.google.android.gms:play-services-maps:18.1.0'
    implementation 'com.google.android.gms:play-services-location:20.0.0'
    testImplementation 'junit:junit:4.13.2'
    androidTestImplementation 'androidx.test.ext:junit:1.1.3'
    androidTestImplementation 'androidx.test.espresso:espresso-core:3.4.0'
}
```

**1.3 Configuración Global**
* **Archivo:** `settings.gradle`
* **Ubicación:** `settings.gradle (Raíz)`
* **Función:** Indica qué módulos incluye la aplicación (en este caso, solo :app) y el nombre del proyecto raíz.
* **Importancia:** Organiza la estructura de carpetas del proyecto.

### Código Fuente:

```Gradle

pluginManagement {
    repositories {
        gradlePluginPortal()
        google()
        mavenCentral()
    }
}
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
    }
}
rootProject.name = "Bustracker1"
include ':app'
```

**1.4 Conexión a Servicios Google**
* **Archivo:** `google-services.json`
* **Ubicación:** `app/google-services.json`
* **Función:** Contiene las claves de API y la URL de tu base de datos Firebase Realtime Database.
* **Importancia:** Es la "llave" que permite a tu app hablar con la nube de Google. Sin esto, el login y el mapa no funcionan.

### Código Fuente:

```JSON

{
  "project_info": {
    "project_number": "714362180042",
    "firebase_url": "https://mitransporteapp-88eaf-default-rtdb.firebaseio.com",
    "project_id": "mitransporteapp-88eaf",
    "storage_bucket": "mitransporteapp-88eaf.firebasestorage.app"
  },
  "client": [
    {
      "client_info": {
        "mobilesdk_app_id": "1:714362180042:android:c9942a08ec5866864b3f33",
        "android_client_info": {
          "package_name": "com.example.bustracker1"
        }
      },
      "oauth_client": [],
      "api_key": [
        {
          "current_key": "AIzaSyC7fzRLHhT6cQ3Hc5EVChdy2bqvKTfZvCI" // La llave de la API
        }
      ],
      "services": {
        "appinvite_service": {
          "other_platform_oauth_client": []
        }
      }
    }
  ],
  "configuration_version": "1"
}
```

**1.5 El Manifiesto**
* **Archivo:** `AndroidManifest.xml`
* **Ubicación:** `app/src/main/AndroidManifest.xml`
* **Función:** Declara los permisos (Internet, GPS, Notificaciones), registra todas las Activities (pantallas) y configura el icono de la app.
* **Importancia:** Es el DNI de la aplicación. El sistema Android lo consulta para saber qué puede y qué no puede hacer la app.

### Código Fuente:

```XML

<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
    <uses-permission android:name="android.permission.VIBRATE" />
    <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
    <application
        android:allowBackup="true"
        android:dataExtractionRules="@xml/data_extraction_rules"
        android:fullBackupContent="@xml/backup_rules"
        android:icon="@drawable/schoolbus"
        android:label="@string/app_name"
        android:roundIcon="@drawable/schoolbus"
        android:supportsRtl="true"
        android:theme="@style/Theme.Bustracker1"
        tools:targetApi="31">
        <activity
            android:name="com.example.bustracker1.editPasajerodetails"
            android:exported="false" />
        <activity
            android:name="com.example.bustracker1.createadminacc"
            android:exported="false" />
        <activity
            android:name="com.example.bustracker1.adminlogin"
            android:exported="false" />
        <activity
            android:name="com.example.bustracker1.AdminChooseDriverActivity"
            android:exported="false" />
        <activity
            android:name="com.example.bustracker1.adminPasajeropage"
            android:exported="false" />
        <activity
            android:name="com.example.bustracker1.DriverReportActivity"
            android:exported="false" />
        <activity
            android:name="com.example.bustracker1.NotificationsListActivity"
            android:exported="false" />
        <activity
            android:name="com.example.bustracker1.Admin_add_driver"
            android:exported="false" />
        <activity
            android:name="com.example.bustracker1.admindriverpage"
            android:exported="false" />
        <activity
            android:name="com.example.bustracker1.admin"
            android:exported="false" />
        <meta-data
            android:name="com.google.android.geo.API_KEY"
            android:value="AIzaSyAUdfxCL1xKk66Ai8GcMET6fS1dyUH9pOk" />
        <activity
            android:name="com.example.bustracker1.drivermap"
            android:exported="false"
            android:label="@string/title_activity_drivermap" />
        <activity
            android:name="com.example.bustracker1.DriverLocation"
            android:exported="false" />
        <activity
            android:name="com.example.bustracker1.driverpage"
            android:exported="false" />
        <activity
            android:name="com.example.bustracker1.DriverLogin"
            android:exported="false" />
        <activity
            android:name="com.example.bustracker1.PassengerBusSelectActivity"
            android:exported="false" />
        <activity
            android:name="com.example.bustracker1.setuppage"
            android:exported="false" />
        <activity
            android:name="com.example.bustracker1.createacc"
            android:exported="false" />
        <activity
            android:name="com.example.bustracker1.login"
            android:exported="false" />
        <activity
            android:name="com.example.bustracker1.AdminAddStopActivity" />
        <activity
            android:name="com.example.bustracker1.MainActivity"
            android:exported="false" />
        <activity
            android:name="com.example.bustracker1.splashscreen"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
        <meta-data
            android:name="preloaded_fonts"
            android:resource="@array/preloaded_fonts" />
    </application>
</manifest>
```

## Capítulo 2: Recursos Visuales y Valores
Aquí definimos la apariencia, colores y textos para mantener un diseño consistente.

**2.1 Colores del Tema**
* **Archivo:** `colors.xml`
* **Ubicación:** `app/src/main/res/values/colors.xml`
* **Función:** Define la paleta de colores hexadecimales usados en la app (Negro, Blanco, Morado, Teal).
* **Importancia:** Centraliza los colores para cambiarlos fácilmente en toda la app desde un solo lugar.

### Código Fuente:

```XML

<?xml version="1.0" encoding="utf-8"?>
<resources>
    <color name="purple_200">#FFBB86FC</color>
    <color name="purple_500">#FF6200EE</color>
    <color name="purple_700">#FF3700B3</color>
    <color name="teal_200">#FF03DAC5</color>
    <color name="teal_700">#FF018786</color>
    <color name="black">#FF000000</color>
    <color name="white">#FFFFFFFF</color>
</resources>
```

**2.2 Textos y Cadenas**
* **Archivo:** `strings.xml`
* **Ubicación:** `app/src/main/res/values/strings.xml`
* **Función:** Contiene todos los textos visibles, como el nombre de la app y arrays de opciones.
* **Importancia:** Facilita la traducción y evita tener texto "duro" en el código Java.

### Código Fuente:

```XML

<resources>
    <string name="app_name">Bustracker1</string>
    <string-array name="driverbusno">
        <item>1</item>
        <item>2</item>
        <item>3</item>
        <item>4</item>
        <item>5</item>
        <item>6</item>
        <item>7</item>
        <item>8</item>
    </string-array>
    <string name="title_activity_drivermap">drivermap</string>
</resources>
```

**2.3 Estilos y Temas**
* **Archivo:** `themes.xml`
* **Ubicación:** `app/src/main/res/values/themes.xml`
* **Función:** Configura el estilo global, quitando la barra de acción por defecto (NoActionBar) y aplicando los colores definidos.
* **Importancia:** Da la identidad visual y coherencia a todas las pantallas.

### Código Fuente:

```XML

<resources xmlns:tools="http://schemas.android.com/tools">
    <style name="Theme.Bustracker1" parent="Theme.MaterialComponents.DayNight.NoActionBar">
        <item name="colorPrimary">@color/black</item>
        <item name="colorPrimaryVariant">@color/purple_700</item>
        <item name="colorOnPrimary">@color/white</item>
        <item name="colorSecondary">@color/teal_200</item>
        <item name="colorSecondaryVariant">@color/teal_700</item>
        <item name="colorOnSecondary">@color/black</item>
        <item name="android:statusBarColor" tools:targetApi="l">@color/black</item>
        </style>
</resources>
```

**2.4 Identificadores**
* **Archivo:** `ids.xml`
* **Ubicación:** `app/src/main/res/values/ids.xml`
* **Función:** Reserva identificadores únicos para recursos específicos.
* **Importancia:** Previene conflictos de nombres en la compilación.

### Código Fuente:

```XML

<?xml version="1.0" encoding="utf-8"?>
<resources>
    <item name="etphonenoedit" type="id" />
    <item name="etrollnoedit" type="id" />
    <item name="etPasajeronameedit" type="id" />
    <item name="etparentsnameedit" type="id" />
    <item name="etbusnoedit" type="id" />
    <item name="btndoneedit" type="id" />
</resources>
```

**2.5 Animación: Entrada Superior**
* **Archivo:** `top_animation.xml` 
* **Ubicación:** app/src/main/res/anim/top_animation.xml
* **Función:** Define el movimiento del logo bajando desde arriba en la pantalla de carga.
* **Importancia:** Aporta dinamismo y profesionalismo al inicio.

### Código Fuente:

```XML

<?xml version="1.0" encoding="utf-8"?>
<set xmlns:android="http://schemas.android.com/apk/res/android">
    <translate
        android:fromYDelta="-200%"
        android:toYDelta="0%"
        android:duration="1000"/>
    <alpha
        android:fromAlpha="0.0"
        android:toAlpha="1.0"
        android:duration="1000"/>
</set>
```

**2.6 Animación: Entrada Inferior**
* **Archivo:** `bottom_animation.xml`
* **Ubicación:** `app/src/main/res/anim/bottom_animation.xml`
* **Función:** Define el movimiento de los textos subiendo desde abajo en la pantalla de carga.
* **mportancia:** Complementa la animación del logo.

### Código Fuente:

```XML

<?xml version="1.0" encoding="utf-8"?>
<set xmlns:android="http://schemas.android.com/apk/res/android">
    <translate
        android:fromYDelta="200%"
        android:toYDelta="0%"
        android:duration="1000"/>
    <alpha
        android:fromAlpha="0.0"
        android:toAlpha="1.0"
        android:duration="1000"/>
</set>
```

## Capítulo 3: Modelos de Datos (Backend Lógico)
Clases Java que definen la estructura de la información, sin interfaz gráfica.

**3.1 Modelo de Pasajero (Principal)**
* **Archivo:** `Pasajero.java`
* **Ubicación:** `app/src/main/java/com/example/bustracker1/Pasajero.java`
* **Función:** Clase que representa a un alumno con ID, nombre, matrícula, bus y teléfono.
* **Importancia:** Esencial para leer la lista de alumnos en el panel de administrador.

### Código Fuente:

```Java

package com.example.bustracker1;
public class Pasajero {
    String id; // El UID de Firebase
    String nombre;
    String roll;
    String bus;
    String apellidos;
    String telefono;
    public Pasajero() {} // Constructor vacío necesario para Firebase
    public Pasajero(String id, String nombre, String roll, String bus, String apellidos, String telefono) {
        this.id = id;
        this.nombre = nombre;
        this.roll = roll;
        this.bus = bus;
        this.apellidos = apellidos;
        this.telefono = telefono;
    }
    // Getters
    public String getId() { return id; }
    public String getNombre() { return nombre; }
    public String getRoll() { return roll; }
    public String getBus() { return bus; }
    public String getApellidos() { return apellidos; }
    public String getTelefono() { return telefono; }
}
```

**3.2 Datos de Pasajero (Auxiliar)**
* **Archivo:** `getdata.java`
* **Ubicación:** `app/src/main/java/com/example/bustracker1/getdata.java`
* **Función:** Estructura auxiliar utilizada para subir los datos del perfil del usuario a Firebase.
* **Importancia:** Garantiza que los datos se guarden con el formato correcto en la base de datos.

### Código Fuente:

```Java

package com.example.bustracker1;
public class getdata {
    // Variables privadas para proteger los datos (Encapsulamiento)
    private String apellidosP;
    private String nompasajero;
    private String telefono;
    private String roll;
    private String busno;
    private String email;
    // Constructor vacío: OBLIGATORIO para que Firebase lea los datos sin errores
    public getdata(){
    }
    // Constructor completo: Para crear un objeto nuevo con todos los datos de una vez
    public getdata(String apellidosP, String nompasajero, String telefono, String roll, String busno, String email) {
        this.apellidosP = apellidosP;
        this.nompasajero = nompasajero;
        this.telefono = telefono;
        this.roll = roll;
        this.busno = busno;
        this.email = email;
    }
    // --- GETTERS (Para leer) y SETTERS (Para guardar) ---
    public String getBusno() {
        return busno;
    }
    public void setBusno(String busno) {
        this.busno = busno;
    }
    public String getApellidosP() {
        return apellidosP;
    }
    public void setApellidosP(String apellidosP) {
        this.apellidosP = apellidosP;
    }
    // ¡OJO! Cambié 'getPasajero' a 'getNompasajero' para que coincida con la variable.
    // Si no coinciden, Firebase podría no guardar bien el nombre.
    public String getNompasajero() {
        return nompasajero;
    }
    public void setNompasajero(String nompasajero) {
        this.nompasajero = nompasajero;
    }
    public String getTelefono() {
        return telefono;
    }
    public void setTelefono(String telefono) {
        this.telefono = telefono;
    }
    public String getRoll() {
        return roll;
    }
    public void setRoll(String roll) {
        this.roll = roll;
    }
    public String getEmail() {
        return email;
    }
    public void setEmail(String email) {
        this.email = email;
    }
}
```

**3.3 Datos del Conductor**
* **Archivo:** `getbusdriverdata.java`
* **Ubicación:** `app/src/main/java/com/example/bustracker1/getbusdriverdata.java`
* **Función:** Estructura para registrar choferes, incluyendo nombre, email, contraseña y mensajes.
* **Importancia:** Estandariza el alta de empleados en el sistema.

### Código Fuente:

```Java

package com.example.bustracker1;
public class getbusdriverdata {
    // Cambié las variables a minúscula y private para asegurar que Firebase las guarde bien
    private String name;
    private String email;
    private String password;
    private String message;
    // Constructor vacío (Obligatorio)
    public getbusdriverdata(){
    }
    // Constructor con datos
    public getbusdriverdata(String name, String email, String password, String message){
        this.name = name;
        this.email = email;
        this.password = password;
        this.message = message;
    }
    // --- Getters y Setters ---
    public String getName() {
        return name;
    }
    public void setName(String name) {
        this.name = name;
    }
    public String getEmail() {
        return email;
    }
    public void setEmail(String email) {
        this.email = email;
    }
    public String getPassword() {
        return password;
    }
    public void setPassword(String password) {
        this.password = password;
    }
    public String getMessage() {
        return message;
    }
    public void setMessage(String message) {
        this.message = message;
    }
}
```

**3.4 Modelo de Coordenadas**
* **Archivo:** `latlon.java`
* **Ubicación:** `app/src/main/java/com/example/bustracker1/latlon.java`
* **Función:** Objeto simple que almacena Latitud y Longitud.
* **Importancia:** Es el formato estándar para enviar la ubicación GPS a Firebase en tiempo real.

### Código Fuente:

```Java

package com.example.bustracker1;
public class latlon {
    // Variables privadas para proteger los datos
    private Double latitude;
    private Double longitude;
    // Constructor vacío: OBLIGATORIO para que Firebase funcione
    public latlon() {
    }
    // Constructor completo: Para crear el objeto con coordenadas rápidamente
    public latlon(Double latitude, Double longitude){
        this.latitude = latitude;
        this.longitude = longitude;
    }
    // --- GETTERS y SETTERS ---
    public Double getLatitude() {
        return latitude;
    }
    public void setLatitude(Double latitude) {
        this.latitude = latitude;
    }
    public Double getLongitude() {
        return longitude;
    }
    public void setLongitude(Double longitude) {
        this.longitude = longitude;
    }
}
```

**3.5 Modelo de Notificación**
* **Archivo:** `NotificationItem.java`
* **Ubicación:** `app/src/main/java/com/example/bustracker1/NotificationItem.java`
* **Función:** Define la estructura de una alerta (Título, Mensaje).
* **Importancia:** Permite crear la lista de avisos que ven los pasajeros.

### Código Fuente:

```Java

package com.example.bustracker1;
public class NotificationItem {
    // Variables privadas (Mejor práctica en Java)
    private String title;
    private String message;
    // Si quisieras mostrar la hora, deberías agregar aquí: private String time;
    // --- CONSTRUCTOR VACÍO (OBLIGATORIO PARA FIREBASE) ---
    // Sin esto, la app se cierra al intentar leer la lista
    public NotificationItem() {
    }
    // Constructor normal para crear objetos manualmente
    public NotificationItem(String title, String message) {
        this.title = title;
        this.message = message;
    }
    // --- GETTERS (Leer) y SETTERS (Escribir) ---
    public String getTitle() {
        return title;
    }
    public void setTitle(String title) {
        this.title = title;
    }
    public String getMessage() {
        return message;
    }
    public void setMessage(String message) {
        this.message = message;
    }
}
```

## Capítulo 4: Elementos de Lista (Layouts XML)
Diseños reutilizables para las filas de las listas.

**4.1 Fila de Pasajero**
* **Archivo:** `item_pasajero_row.xml`
* **Ubicación:** `app/src/main/res/layout/item_pasajero_row.xml`
* **Función:** Diseño de tarjeta que muestra el nombre, matrícula y bus de un alumno en la lista del admin.
* **Importancia:** Organiza visualmente la información de cada estudiante.

### Código Fuente:

```XML

<?xml version="1.0" encoding="utf-8"?>
<androidx.cardview.widget.CardView xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout_margin="8dp"
    app:cardCornerRadius="12dp"
    app:cardElevation="4dp"
    app:cardBackgroundColor="#FFFFFF">
    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="horizontal"
        android:padding="16dp"
        android:gravity="center_vertical">
        <ImageView
            android:layout_width="50dp"
            android:layout_height="50dp"
            android:src="@android:drawable/ic_menu_myplaces"
            app:tint="#1976D2"
            android:layout_marginRight="16dp"/>
        <LinearLayout
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_weight="1"
            android:orientation="vertical">
            <TextView
                android:id="@+id/row_name"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="Nombre del Alumno"
                android:textSize="18sp"
                android:textStyle="bold"
                android:textColor="#263238"/>
            <TextView
                android:id="@+id/row_roll"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="Matrícula: 12345"
                android:textColor="#546E7A"
                android:textSize="14sp"/>
            <TextView
                android:id="@+id/row_bus"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="Bus: 10"
                android:textColor="#546E7A"
                android:textSize="14sp"/>
        </LinearLayout>
        <ImageView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:src="@android:drawable/ic_menu_edit"
            app:tint="#B0BEC5"/>
    </LinearLayout>
</androidx.cardview.widget.CardView>
```

**4.2 Fila de Conductor**
* **Archivo:** `item_driver_list.xml`
* **Ubicación:** `app/src/main/res/layout/item_driver_list.xml`
* **Función:** Diseño simple de texto para listar los choferes o buses disponibles.
* **Importancia:** Usado en los menús de selección.

### Código Fuente:

```XML

<?xml version="1.0" encoding="utf-8"?>
<TextView xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/tvDriverName"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:padding="15dp"
    android:textSize="18sp"
    android:textStyle="bold"
    android:textColor="#000000"
    android:background="#FFFFFF" />
```

**4.3 Fila de Selección de Bus**
* **Archivo:** `item_bus_select.xml`
* **Ubicación:** `app/src/main/res/layout/item_bus_select.xml`
* **Función:** Tarjeta que muestra el número de bus y un resumen de sus paradas para que el pasajero elija.
* **Importancia:** Mejora la experiencia de usuario al elegir ruta.

### Código Fuente:

```XML

<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="vertical"
    android:background="#FFFFFF"
    android:padding="15dp"
    android:layout_marginBottom="10dp"
    android:elevation="4dp">
    <TextView
        android:id="@+id/tvBusTitle"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Autobús #10"
        android:textSize="20sp"
        android:textStyle="bold"
        android:textColor="#000000"/>
    <TextView
        android:id="@+id/tvStopsList"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Paradas: Centro, Escuela, Parque..."
        android:textSize="14sp"
        android:textColor="#555555"
        android:layout_marginTop="5dp"/>
</LinearLayout>
```

**4.4 Fila de Notificación**
* **Archivo:** `item_notification.xml`
* **Ubicación:** `app/src/main/res/layout/item_notification.xml`
* **Función:** Tarjeta visual para mostrar cada alerta recibida con un icono de advertencia.
* **Importancia:** Hace que las alertas sean legibles y llamativas.

### Código Fuente:

```XML

<?xml version="1.0" encoding="utf-8"?>
<androidx.cardview.widget.CardView xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout_margin="8dp"
    app:cardCornerRadius="10dp"
    app:cardElevation="4dp"
    app:cardBackgroundColor="#FFFFFF">
    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="horizontal"
        android:padding="16dp"
        android:gravity="center_vertical">
        <ImageView
            android:layout_width="40dp"
            android:layout_height="40dp"
            android:src="@android:drawable/ic_popup_reminder"
            app:tint="#FF9800"
            android:layout_marginEnd="16dp"/>
        <LinearLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:orientation="vertical">
            <TextView
                android:id="@+id/notifTitle"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="Cargando título..."
                android:textSize="18sp"
                android:textStyle="bold"
                android:textColor="#000000"/>
            <TextView
                android:id="@+id/notifMessage"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="Cargando mensaje..."
                android:textSize="14sp"
                android:textColor="#424242"
                android:layout_marginTop="4dp"/>
        </LinearLayout>
    </LinearLayout>
</androidx.cardview.widget.CardView>
```
## Capítulo 5: Inicio y Autenticación
El flujo de entrada a la aplicación.

**5.1 Splash Screen (Pantalla de Carga)**
**Lógica:** `splashscreen.java`

**Diseño:** `activity_splashscreen.xml`
* **Ubicación:** `app/src/main/java/... y app/src/main/res/layout/...`
* **Función:** Ejecuta las animaciones de entrada y espera 2.5 segundos antes de pasar al Login.
* **Importancia:** Bienvenida visual de la marca.

 ### Código Fuente Java:

```Java

package com.example.bustracker1;
import androidx.appcompat.app.AppCompatActivity;
import android.content.Intent;
import android.os.Bundle;
import android.os.Handler;
import android.view.WindowManager;
import android.view.animation.Animation;
import android.view.animation.AnimationUtils;
import android.widget.ImageView;
import android.widget.TextView;
import bustracker1.R;
public class splashscreen extends AppCompatActivity {
    // Variables para la animación y vistas
    Animation topAnim, bottomAnim;
    ImageView logo;
    TextView title, tagline;
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        // Opcional: Quitar la barra de estado para una experiencia de pantalla completa
        getWindow().setFlags(WindowManager.LayoutParams.FLAG_FULLSCREEN, WindowManager.LayoutParams.FLAG_FULLSCREEN);
        setContentView(bustracker1.R.layout.activity_splashscreen);
        // 1. Cargar las animaciones
        topAnim = AnimationUtils.loadAnimation(this, R.anim.top_animation);
        bottomAnim = AnimationUtils.loadAnimation(this, R.anim.bottom_animation);
        // 2. Conectar con las vistas del XML
        logo = findViewById(R.id.logo);
        title = findViewById(R.id.title);
        tagline = findViewById(R.id.tagline);
        // 3. Asignar las animaciones a las vistas
        logo.setAnimation(topAnim);
        // El logo baja
        title.setAnimation(bottomAnim);
        // El título sube
        tagline.setAnimation(bottomAnim);
        // El subtítulo también sube
        // 4. Pasar a la siguiente pantalla después de un tiempo
        // Aumentamos el tiempo a 2500ms para disfrutar la animación
        new Handler().postDelayed(new Runnable() {
            @Override
            public void run() {
                // Asegúrate de que 'login.class' es la pantalla a la que quieres ir
                Intent intent = new Intent(splashscreen.this, login.class);
                startActivity(intent);
                finish(); // Cierra la splash screen para no volver a ella
            }
        }, 2500);
    }
}
```

### Código Fuente XML:

```XML

<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="#263238"
    tools:context=".splashscreen">
    <ImageView
        android:id="@+id/logo"
        android:layout_width="150dp"
        android:layout_height="150dp"
        android:src="@drawable/schoolbus"
        app:layout_constraintBottom_toTopOf="@+id/title"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintVertical_chainStyle="packed" />
    <TextView
        android:id="@+id/title"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginTop="24dp"
        android:fontFamily="@font/bangers"
        android:text="UBER BUS"
        android:textColor="#FFCA28"
        android:textSize="56sp"
        android:letterSpacing="0.05"
        app:layout_constraintBottom_toTopOf="@+id/tagline"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/logo" />
    <TextView
        android:id="@+id/tagline"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginTop="8dp"
        android:text="Tu transporte seguro"
        android:textColor="#B0BEC5"
        android:textSize="16sp"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/title" />
</androidx.constraintlayout.widget.ConstraintLayout>
```

**5.2 Login Principal (Selección de Rol)**
**Lógica:** `login.java`
**Diseño:** `activity_login.xml`
* **Ubicación:** `app/src/main/java/... y app/src/main/res/layout/...`
* **Función:** Permite entrar como Pasajero, o navegar a los logins de Conductor y Admin. Valida credenciales con Firebase.
* **Importancia:** Distribuidor de tráfico de usuarios.

### Código Fuente Java:

```Java

package com.example.bustracker1;
import androidx.annotation.NonNull;
import androidx.appcompat.app.AppCompatActivity;
import android.content.Intent;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.ImageView;
import bustracker1.R;
import android.widget.Toast;
import com.google.android.gms.tasks.OnCompleteListener;
import com.google.android.gms.tasks.Task;
import com.google.firebase.auth.AuthResult;
import com.google.firebase.auth.FirebaseAuth;
import com.google.firebase.database.DataSnapshot;
import com.google.firebase.database.DatabaseError;
import com.google.firebase.database.DatabaseReference;
import com.google.firebase.database.FirebaseDatabase;
import com.google.firebase.database.ValueEventListener;
public class login extends AppCompatActivity {
    // Variables de Autenticación y UI
    private FirebaseAuth mAuth;
    private EditText emailet, pswdet;
    Button loginbtn, createaccbtn, btndriver;
    ImageView adminlogo;
    // Referencia a Firebase (Apuntamos a la carpeta de Estudiantes)
    FirebaseDatabase database = FirebaseDatabase.getInstance();
    DatabaseReference myRef = database.getReference("Pasajeros");
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_login);
        // Vinculación de elementos visuales
        emailet = (EditText) findViewById(R.id.etemail);
        pswdet = (EditText) findViewById(R.id.etpass);
        loginbtn = (Button) findViewById(R.id.btnlogin);
        createaccbtn = (Button) findViewById(R.id.btncreateacc);
        btndriver = (Button) findViewById(R.id.driverbtn);
        adminlogo = (ImageView) findViewById(R.id.imageView);
        // --- LISTENERS DE LOS BOTONES ---
        // 1. Botón Login (Para estudiantes)
        loginbtn.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                login();
            }
        });
        // 2. Botón Crear Cuenta
        createaccbtn.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                createacc();
            }
        });
        // 3. Botón para ir al Login de Choferes
        btndriver.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                driverpager();
            }
        });
        // 4. Logo (oculto o pequeño) para ir al Login de Admin
        adminlogo.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                adminpage();
            }
        });
    }
    private void login() {
        String emailtxt = emailet.getText().toString();
        String pswdtxt = pswdet.getText().toString();
        // --- VALIDACIONES DE CAMPOS ---
        if (emailtxt.isEmpty()) {
            Toast.makeText(login.this, "Por favor ingresa el correo", Toast.LENGTH_SHORT).show();
        } else if (pswdtxt.isEmpty()) {
            Toast.makeText(login.this, "Por favor ingresa la contraseña", Toast.LENGTH_SHORT).show();
        } else {
            // --- AUTENTICACIÓN FIREBASE ---
            mAuth = FirebaseAuth.getInstance();
            mAuth.signInWithEmailAndPassword(emailtxt, pswdtxt).addOnCompleteListener(this, new OnCompleteListener<AuthResult>() {
                @Override
                public void onComplete(@NonNull Task<AuthResult> task) {
                    if (task.isSuccessful()) {
                        // Si las credenciales son correctas, verificamos si es ESTUDIANTE
                        String emailtxt = mAuth.getCurrentUser().getEmail().toString();
                        myRef.addListenerForSingleValueEvent(new ValueEventListener() {
                            @Override
                            public void onDataChange(@NonNull DataSnapshot snapshot) {
                                boolean found = false;
                                // Buscamos en la lista de Pasajeros si existe este correo
                                for (DataSnapshot childsnapshot: snapshot.getChildren()) {
                                    if (childsnapshot.child("email").getValue().toString().equals(emailtxt)) {
                                        // ¡Éxito! Es un estudiante
                                        found = true;
                                        Toast.makeText(login.this, "Inicio de sesión exitoso", Toast.LENGTH_SHORT).show();
                                        Intent intent = new Intent(login.this, MainActivity.class);
                                        startActivity(intent);
                                        break; // Terminamos el bucle
                                    }
                                }
                                // Si entró a Firebase Auth pero no estaba en la carpeta "Pasajeros"
                                if (!found) {
                                    Toast.makeText(login.this, "Este usuario no es un estudiante", Toast.LENGTH_SHORT).show();
                                    mAuth.signOut(); // Cerramos sesión por seguridad
                                }
                            }
                            @Override
                            public void onCancelled(@NonNull DatabaseError error) {}
                        });
                    } else {
                        // Error de contraseña o usuario no existe
                        Toast.makeText(login.this, "Error de autenticación", Toast.LENGTH_SHORT).show();
                    }
                }
            });
        }
    }
    // --- MÉTODOS DE NAVEGACIÓN ---
    private void createacc() {
        Intent intent = new Intent(login.this, createacc.class);
        startActivity(intent);
    }
    private void driverpager() {
        Intent intent = new Intent(login.this, DriverLogin.class);
        startActivity(intent);
    }
    private void adminpage() {
        Intent intent = new Intent(login.this, adminlogin.class);
        startActivity(intent);
    }
}
```

### Código Fuente XML:

```XML

<?xml version="1.0" encoding="utf-8"?>
<ScrollView xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="#263238"
    android:fillViewport="true"
    tools:context=".login">
    <androidx.constraintlayout.widget.ConstraintLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:padding="24dp">
        <ImageView
            android:id="@+id/imageView"
            android:layout_width="120dp"
            android:layout_height="120dp"
            android:layout_marginTop="20dp"
            android:src="@drawable/schoolbus"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toTopOf="parent" />
        <TextView
            android:id="@+id/textView"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginTop="16dp"
            android:fontFamily="sans-serif-black"
            android:text="UBER BUS"
            android:textColor="#FFCA28"
            android:textSize="36sp"
            android:letterSpacing="0.05"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toBottomOf="@+id/imageView" />
        <androidx.cardview.widget.CardView
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="32dp"
            android:layout_marginBottom="20dp"
            app:cardBackgroundColor="#FFFFFF"
            app:cardCornerRadius="24dp"
            app:cardElevation="12dp"
            app:layout_constraintTop_toBottomOf="@+id/textView"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintEnd_toEndOf="parent">
            <LinearLayout
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:orientation="vertical"
                android:padding="32dp">
                <TextView
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:text="Bienvenido Pasajero"
                    android:textColor="#455A64"
                    android:textSize="20sp"
                    android:textStyle="bold"
                    android:textAlignment="center"
                    android:layout_marginBottom="24dp"/>
                <com.google.android.material.textfield.TextInputLayout
                    style="@style/Widget.MaterialComponents.TextInputLayout.OutlinedBox"
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:layout_marginBottom="16dp"
                    android:hint="Correo Electrónico"
                    app:boxStrokeColor="#263238"
                    app:hintTextColor="#263238"
                    android:textColorHint="#757575"
                    app:boxBackgroundColor="#F5F5F5"
                    app:startIconDrawable="@android:drawable/ic_dialog_email"
                    app:startIconTint="#546E7A">
                    <com.google.android.material.textfield.TextInputEditText
                        android:id="@+id/etemail"
                        android:layout_width="match_parent"
                        android:layout_height="wrap_content"
                        android:inputType="textEmailAddress"
                        android:textColor="#000000" />
                </com.google.android.material.textfield.TextInputLayout>
                <com.google.android.material.textfield.TextInputLayout
                    style="@style/Widget.MaterialComponents.TextInputLayout.OutlinedBox"
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:layout_marginBottom="24dp"
                    android:hint="Contraseña"
                    app:boxStrokeColor="#263238"
                    app:hintTextColor="#263238"
                    android:textColorHint="#757575"
                    app:boxBackgroundColor="#F5F5F5"
                    app:endIconMode="password_toggle"
                    app:endIconTint="#546E7A"
                    app:startIconDrawable="@android:drawable/ic_lock_idle_lock"
                    app:startIconTint="#546E7A">
                    <com.google.android.material.textfield.TextInputEditText
                        android:id="@+id/etpass"
                        android:layout_width="match_parent"
                        android:layout_height="wrap_content"
                        android:inputType="textPassword"
                        android:textColor="#000000" />
                </com.google.android.material.textfield.TextInputLayout>
                <Button
                    android:id="@+id/btnlogin"
                    android:layout_width="match_parent"
                    android:layout_height="60dp"
                    android:text="INICIAR SESIÓN"
                    android:textSize="18sp"
                    android:textStyle="bold"
                    android:textColor="#263238"
                    android:backgroundTint="#FFCA28"
                    app:cornerRadius="30dp"
                    android:layout_marginBottom="16dp"/>
                <Button
                    android:id="@+id/btncreateacc"
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:text="¿No tienes cuenta? Regístrate"
                    android:textColor="#1976D2"
                    android:backgroundTint="@android:color/transparent"
                    android:textSize="14sp"
                    android:textAllCaps="false"
                    style="?attr/borderlessButtonStyle"/>
                <View
                    android:layout_width="match_parent"
                    android:layout_height="1dp"
                    android:background="#E0E0E0"
                    android:layout_marginTop="8dp"
                    android:layout_marginBottom="16dp"/>
                <Button
                    android:id="@+id/driverbtn"
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:text="Acceso para Conductores"
                    android:textColor="#546E7A"
                    android:backgroundTint="#ECEFF1"
                    android:textSize="14sp"
                    android:textStyle="bold"
                    app:cornerRadius="12dp"
                    app:icon="@android:drawable/ic_media_play"
                    app:iconTint="#546E7A"
                    app:iconGravity="textStart"/>
            </LinearLayout>
        </androidx.cardview.widget.CardView>
    </androidx.constraintlayout.widget.ConstraintLayout>
</ScrollView>
```

**5.3 Registro de Pasajero**
**Lógica:** `createacc.java`

**Diseño:** `activity_createacc.xml`
* **Ubicación:** `app/src/main/java/... y app/src/main/res/layout/...`
* **Función:** Formulario para crear nueva cuenta de usuario con validación de contraseñas.
* **Importancia: Crecimiento de la base de usuarios.

### Código Fuente Java:

```Java

package com.example.bustracker1;
import androidx.annotation.NonNull;
import androidx.appcompat.app.AppCompatActivity;
import android.content.Intent;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.Toast;
import com.google.android.gms.tasks.OnCompleteListener;
import com.google.android.gms.tasks.Task;
import com.google.firebase.auth.AuthResult;
import com.google.firebase.auth.FirebaseAuth;
import bustracker1.R;
public class createacc extends AppCompatActivity {
    private FirebaseAuth mAuth;
    private EditText emailet, pswdet, repswdet;
    private Button createaccbtn;
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_createacc);
        // Vinculamos los campos de texto y el botón
        emailet = (EditText) findViewById(R.id.caccemailet);
        pswdet = (EditText) findViewById(R.id.caccpswdet);
        repswdet = (EditText) findViewById(R.id.caccpswdconfirmet);
        createaccbtn = (Button) findViewById(R.id.btncreateacc);
        createaccbtn.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                createaccount();
            }
        });
    }
    private void createaccount() {
        // Obtenemos el texto ingresado por el usuario
        String emailtxt = emailet.getText().toString();
        String pswdtxt = pswdet.getText().toString();
        String repswdtxt = repswdet.getText().toString();
        // --- VALIDACIONES DE FORMULARIO ---
        if (emailtxt.isEmpty()) {
            Toast.makeText(createacc.this, "Por favor ingresa el correo", Toast.LENGTH_SHORT).show();
        } else if (pswdtxt.isEmpty()) {
            Toast.makeText(createacc.this, "Por favor ingresa la contraseña", Toast.LENGTH_SHORT).show();
        } else if (repswdtxt.isEmpty()) {
            Toast.makeText(createacc.this, "Por favor confirma tu contraseña", Toast.LENGTH_SHORT).show();
        } else if (!pswdtxt.equals(repswdtxt)) {
            // Verificar si las dos contraseñas son iguales
            Toast.makeText(createacc.this, "Las contraseñas no coinciden", Toast.LENGTH_SHORT).show();
        } else {
            // --- CREACIÓN DE USUARIO EN FIREBASE ---
            mAuth = FirebaseAuth.getInstance();
            mAuth.createUserWithEmailAndPassword(emailtxt, pswdtxt).addOnCompleteListener(this, new OnCompleteListener<AuthResult>() {
                @Override
                public void onComplete(@NonNull Task<AuthResult> task) {
                    if (task.isSuccessful()) {
                        // Éxito: Vamos a la pantalla de configuración de perfil (setuppage)
                        Toast.makeText(createacc.this, "Cuenta creada exitosamente", Toast.LENGTH_SHORT).show();
                        Intent intent = new Intent(createacc.this, setuppage.class);
                        startActivity(intent);
                    } else {
                        // Error (ej: correo repetido, contraseña muy corta)
                        Toast.makeText(createacc.this, "Error al crear la cuenta", Toast.LENGTH_SHORT).show();
                    }
                }
            });
        }
    }
}
```

### Código Fuente XML:

```XML

<?xml version="1.0" encoding="utf-8"?>
<ScrollView xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="#263238"
    android:fillViewport="true"
    tools:context=".createacc">
    <androidx.constraintlayout.widget.ConstraintLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:padding="24dp">
        <TextView
            android:id="@+id/tvTitle"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginTop="40dp"
            android:text="Crear Nueva Cuenta"
            android:textColor="#FFFFFF"
            android:textSize="30sp"
            android:textStyle="bold"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toTopOf="parent" />
        <TextView
            android:id="@+id/tvSubtitle"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginTop="8dp"
            android:text="Regístrate para comenzar a viajar"
            android:textColor="#B0BEC5"
            android:textSize="16sp"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toBottomOf="@+id/tvTitle" />
        <androidx.cardview.widget.CardView
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="32dp"
            app:cardBackgroundColor="#FFFFFF"
            app:cardCornerRadius="20dp"
            app:cardElevation="10dp"
            app:layout_constraintTop_toBottomOf="@+id/tvSubtitle">
            <LinearLayout
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:orientation="vertical"
                android:padding="32dp">
                <ImageView
                    android:layout_width="60dp"
                    android:layout_height="60dp"
                    android:layout_gravity="center"
                    android:layout_marginBottom="24dp"
                    android:src="@android:drawable/ic_menu_add"
                    app:tint="#43A047" />
                <com.google.android.material.textfield.TextInputLayout
                    style="@style/Widget.MaterialComponents.TextInputLayout.OutlinedBox"
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:layout_marginBottom="16dp"
                    android:hint="Correo Electrónico"
                    app:boxStrokeColor="#263238"
                    app:hintTextColor="#263238"
                    android:textColorHint="#757575"
                    app:boxBackgroundColor="#F5F5F5"
                    app:startIconDrawable="@android:drawable/ic_dialog_email"
                    app:startIconTint="#546E7A">
                    <com.google.android.material.textfield.TextInputEditText
                        android:id="@+id/caccemailet"
                        android:layout_width="match_parent"
                        android:layout_height="wrap_content"
                        android:inputType="textEmailAddress"
                        android:textColor="#000000" />
                </com.google.android.material.textfield.TextInputLayout>
                <com.google.android.material.textfield.TextInputLayout
                    style="@style/Widget.MaterialComponents.TextInputLayout.OutlinedBox"
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:layout_marginBottom="16dp"
                    android:hint="Contraseña"
                    app:boxStrokeColor="#263238"
                    app:hintTextColor="#263238"
                    android:textColorHint="#757575"
                    app:boxBackgroundColor="#F5F5F5"
                    app:endIconMode="password_toggle"
                    app:endIconTint="#546E7A"
                    app:startIconDrawable="@android:drawable/ic_lock_idle_lock"
                    app:startIconTint="#546E7A">
                    <com.google.android.material.textfield.TextInputEditText
                        android:id="@+id/caccpswdet"
                        android:layout_width="match_parent"
                        android:layout_height="wrap_content"
                        android:inputType="textPassword"
                        android:textColor="#000000" />
                </com.google.android.material.textfield.TextInputLayout>
                <com.google.android.material.textfield.TextInputLayout
                    style="@style/Widget.MaterialComponents.TextInputLayout.OutlinedBox"
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:layout_marginBottom="32dp"
                    android:hint="Confirmar Contraseña"
                    app:boxStrokeColor="#263238"
                    app:hintTextColor="#263238"
                    android:textColorHint="#757575"
                    app:boxBackgroundColor="#F5F5F5"
                    app:endIconMode="password_toggle"
                    app:endIconTint="#546E7A"
                    app:startIconDrawable="@android:drawable/ic_lock_idle_lock"
                    app:startIconTint="#546E7A">
                    <com.google.android.material.textfield.TextInputEditText
                        android:id="@+id/caccpswdconfirmet"
                        android:layout_width="match_parent"
                        android:layout_height="wrap_content"
                        android:inputType="textPassword"
                        android:textColor="#000000" />
                </com.google.android.material.textfield.TextInputLayout>
                <Button
                    android:id="@+id/btncreateacc"
                    android:layout_width="match_parent"
                    android:layout_height="60dp"
                    android:text="CREAR CUENTA"
                    android:textSize="18sp"
                    android:textStyle="bold"
                    android:textColor="#FFFFFF"
                    android:backgroundTint="#43A047"
                    app:cornerRadius="12dp" />
            </LinearLayout>
        </androidx.cardview.widget.CardView>
    </androidx.constraintlayout.widget.ConstraintLayout>
</ScrollView>
```

**5.4 Configuración de Perfil**
**Lógica:** `setuppage.java`
**Diseño:** `activity_setuppage.xml`
* **Ubicación:** `app/src/main/java/... y app/src/main/res/layout/...`
**Función:** Recolecta datos personales (Nombre, Matrícula, Teléfono) tras el registro.
* **Importancia:** Vincula la identidad del alumno a su cuenta.

### Código Fuente Java:

```Java

package com.example.bustracker1;
import androidx.annotation.NonNull;
import androidx.appcompat.app.AppCompatActivity;
import android.content.Intent;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.Toast;
import com.google.android.gms.tasks.OnFailureListener;
import com.google.android.gms.tasks.OnSuccessListener;
import com.google.firebase.auth.FirebaseAuth;
import com.google.firebase.auth.FirebaseUser;
import com.google.firebase.database.DatabaseReference;
import com.google.firebase.database.FirebaseDatabase;
import java.util.HashMap;
import java.util.Map;
import bustracker1.R;
public class setuppage extends AppCompatActivity {
    // Referencia a la base de datos
    FirebaseDatabase database = FirebaseDatabase.getInstance();
    // CORRECCIÓN CRÍTICA: Debe ser "Pasajeros" para que coincida con el Login y el Admin
    DatabaseReference myRef = database.getReference("Pasajeros");
    FirebaseAuth mAuth;
    EditText pname, sname, phoneno, rollno;
    Button donebtn;
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_setuppage);
        // Vinculamos las vistas
        pname = findViewById(R.id.etparentsname);
        sname = findViewById(R.id.etPasajeroname);
        phoneno = findViewById(R.id.etphoneno);
        rollno = findViewById(R.id.etrollno);
        donebtn = findViewById(R.id.btndone);
        donebtn.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                done();
            }
        });
    }
    private void done() {
        // Obtener los textos
        String pnametxt = pname.getText().toString();
        String snametxt = sname.getText().toString();
        String phonenotxt = phoneno.getText().toString();
        String rollnotxt = rollno.getText().toString();
        // Validar campos vacíos
        if (snametxt.isEmpty() || pnametxt.isEmpty() || phonenotxt.isEmpty() || rollnotxt.isEmpty()) {
            Toast.makeText(setuppage.this, "Por favor llena todos los datos", Toast.LENGTH_SHORT).show();
            return;
        }
        mAuth = FirebaseAuth.getInstance();
        FirebaseUser user = mAuth.getCurrentUser();
        if (user != null) {
            String userid = user.getUid();
            String emailtxt = user.getEmail();
            // Creamos un mapa con los datos
            Map<String, Object> PasajeroMap = new HashMap<>();
            // --- CORRECCIÓN DE NOMBRES ---
            // Usamos estos nombres en inglés para que coincidan con adminPasajeropage.java
            // Si cambias estos nombres, el Admin no podrá leer los datos.
            PasajeroMap.put("parentsname", pnametxt); // Antes: apellido
            PasajeroMap.put("Pasajeroname", snametxt);
            // Antes: pasajeronombre
            PasajeroMap.put("phone", phonenotxt);
            // Antes: telefono
            PasajeroMap.put("rollno", rollnotxt);
            PasajeroMap.put("email", emailtxt);
            // Nota: El campo 'busno' (número de bus) no se guarda aquí,
            // se agregará después o lo asignará el admin.
            // Guardar en Firebase bajo el ID del usuario
            myRef.child(userid).setValue(PasajeroMap).addOnSuccessListener(new OnSuccessListener<Void>() {
                @Override
                public void onSuccess(Void unused) {
                    Toast.makeText(setuppage.this, "Perfil Creado Exitosamente", Toast.LENGTH_SHORT).show();
                    // Ir al menú principal
                    Intent intent = new Intent(setuppage.this, MainActivity.class);
                    // Evita que el usuario regrese a esta pantalla con el botón "Atrás"
                    intent.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK | Intent.FLAG_ACTIVITY_CLEAR_TASK);
                    startActivity(intent);
                    finish();
                }
            }).addOnFailureListener(new OnFailureListener() {
                @Override
                public void onFailure(@NonNull Exception e) {
                    Toast.makeText(setuppage.this, "Error al guardar: " + e.getMessage(), Toast.LENGTH_SHORT).show();
                }
            });
        } else {
            Toast.makeText(setuppage.this, "Error: Usuario no autenticado", Toast.LENGTH_SHORT).show();
        }
    }
}
```

### Código Fuente XML:

```XML

<?xml version="1.0" encoding="utf-8"?>
<ScrollView xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="#F0F4C3">
    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        android:padding="30dp"
        android:gravity="center_horizontal">
        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Perfil del Pasajero"
            android:textSize="28sp"
            android:textStyle="bold"
            android:textColor="#333333"
            android:layout_marginBottom="30dp"/>
        <TextView
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Nombre(s)"
            android:textColor="#555555"
            android:textStyle="bold"/>
        <EditText
            android:id="@+id/etPasajeroname"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:background="@android:drawable/editbox_background"
            android:padding="12dp"
            android:textColor="#000000"
            android:layout_marginBottom="15dp"/>
        <TextView
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Apellidos (Padre/Madre)"
            android:textColor="#555555"
            android:textStyle="bold"/>
        <EditText
            android:id="@+id/etparentsname"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:background="@android:drawable/editbox_background"
            android:padding="12dp"
            android:textColor="#000000"
            android:layout_marginBottom="15dp"/>
        <TextView
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Número de Teléfono"
            android:textColor="#555555"
            android:textStyle="bold"/>
        <EditText
            android:id="@+id/etphoneno"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:inputType="phone"
            android:background="@android:drawable/editbox_background"
            android:padding="12dp"
            android:textColor="#000000"
            android:layout_marginBottom="15dp"/>
        <TextView
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Matrícula / CURP"
            android:textColor="#555555"
            android:textStyle="bold"/>
        <EditText
            android:id="@+id/etrollno"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:background="@android:drawable/editbox_background"
            android:padding="12dp"
            android:textColor="#000000"
            android:layout_marginBottom="30dp"/>
        <Button
            android:id="@+id/btndone"
            android:layout_width="match_parent"
            android:layout_height="60dp"
            android:text="GUARDAR Y CONTINUAR"
            android:textSize="18sp"
            android:textStyle="bold"
            android:backgroundTint="#000000"
            android:textColor="#FFFFFF"/>
    </LinearLayout>
</ScrollView>
```

## Capítulo 6: Módulo de Administrador
Gestión y Control del Sistema.

**6.1 Login de Administrador**
**Lógica:** `adminlogin.java`
**Diseño:** `activity_adminlogin.xml`
* **Función:** Acceso restringido verificando la lista de admins en Firebase.
* **Importancia:** Seguridad del panel de control.

### Código Fuente Java:

```Java

package com.example.bustracker1;
import androidx.annotation.NonNull;
import androidx.appcompat.app.AppCompatActivity;
import android.content.Intent;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.Toast;
import com.google.android.gms.tasks.OnCompleteListener;
import com.google.android.gms.tasks.Task;
import com.google.firebase.auth.AuthResult;
import com.google.firebase.auth.FirebaseAuth;
import com.google.firebase.database.DataSnapshot;
import com.google.firebase.database.DatabaseError;
import com.google.firebase.database.DatabaseReference;
import com.google.firebase.database.FirebaseDatabase;
import com.google.firebase.database.ValueEventListener;
import bustracker1.R;
public class adminlogin extends AppCompatActivity {
    // Variables de Firebase y Vistas (UI)
    private FirebaseAuth mAuth;
    private EditText emailet, pswdet;
    Button loginbtn, createaccbtn;
    FirebaseDatabase database = FirebaseDatabase.getInstance();
    DatabaseReference myRef = database.getReference("Admin");
    // Referencia para verificar permisos de admin
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_adminlogin);
        // Inicializamos autenticación
        mAuth = FirebaseAuth.getInstance();
        // Vinculamos las vistas
        emailet = (EditText) findViewById(R.id.adminemailet);
        pswdet = (EditText) findViewById(R.id.adminpasswordet);
        loginbtn = (Button) findViewById(R.id.adminloginbtn);
        createaccbtn = (Button) findViewById(R.id.admincreateaccbtn);
        // Configurar acciones de los botones
        loginbtn.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                login();
            }
        });
        createaccbtn.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                createaccount();
            }
        });
    }
    private void login() {
        String emailtxt = emailet.getText().toString();
        String pswdtxt = pswdet.getText().toString();
        // --- VALIDACIONES DE CAMPOS VACÍOS ---
        if (emailtxt.isEmpty()) {
            Toast.makeText(adminlogin.this, "Por favor ingresa el correo", Toast.LENGTH_SHORT).show();
        } else if (pswdtxt.isEmpty()) {
            Toast.makeText(adminlogin.this, "Por favor ingresa la contraseña", Toast.LENGTH_SHORT).show();
        } else {
            // --- INICIAR SESIÓN CON FIREBASE AUTH ---
            mAuth.signInWithEmailAndPassword(emailtxt, pswdtxt).addOnCompleteListener(this, new OnCompleteListener<AuthResult>() {
                @Override
                public void onComplete(@NonNull Task<AuthResult> task) {
                    if (task.isSuccessful()) {
                        // Si el usuario y contraseña son correctos, verificamos si es Admin en la base de datos
                        String emailtxt = mAuth.getCurrentUser().getEmail().toString();
                        myRef.addListenerForSingleValueEvent(new ValueEventListener() {
                            @Override
                            public void onDataChange(@NonNull DataSnapshot snapshot) {
                                // Compara el email logueado con el valor guardado en el nodo "Admin"
                                if (snapshot.getValue().toString().equals(emailtxt)) {
                                    // Acceso concedido
                                    Toast.makeText(adminlogin.this, "Inicio de sesión exitoso", Toast.LENGTH_SHORT).show();
                                    Intent intent = new Intent(adminlogin.this, admin.class);
                                    startActivity(intent);
                                } else {
                                    // El usuario existe pero no está en la lista de admins
                                    Toast.makeText(adminlogin.this, "Usuario incorrecto (No autorizado)", Toast.LENGTH_SHORT).show();
                                }
                            }
                            @Override
                            public void onCancelled(@NonNull DatabaseError error) {}
                        });
                    } else {
                        // Si falla el login (contraseña mal o usuario no existe)
                        Toast.makeText(adminlogin.this, "Error de autenticación", Toast.LENGTH_SHORT).show();
                    }
                }
            });
        }
    }
    // Navegar a la pantalla de crear cuenta
    public void createaccount() {
        Intent intent = new Intent(adminlogin.this, createadminacc.class);
        startActivity(intent);
    }
}
```

### Código Fuente XML:

```XML

<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="#263238"
    tools:context=".adminlogin">
    <androidx.cardview.widget.CardView
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginHorizontal="24dp"
        app:cardCornerRadius="24dp"
        app:cardElevation="12dp"
        app:cardBackgroundColor="#FFFFFF"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent">
        <LinearLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:orientation="vertical"
            android:padding="32dp">
            <ImageView
                android:layout_width="80dp"
                android:layout_height="80dp"
                android:src="@android:drawable/ic_secure"
                app:tint="#263238"
                android:layout_gravity="center"
                android:layout_marginBottom="16dp"/>
            <TextView
                android:id="@+id/titleadmin"
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:text="Acceso Admin"
                android:textAlignment="center"
                android:textColor="#263238"
                android:textSize="28sp"
                android:textStyle="bold"
                android:layout_marginBottom="8dp"/>
            <TextView
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:text="Gestiona tu sistema de transporte"
                android:textAlignment="center"
                android:textColor="#757575"
                android:textSize="14sp"
                android:layout_marginBottom="32dp"/>
            <com.google.android.material.textfield.TextInputLayout
                style="@style/Widget.MaterialComponents.TextInputLayout.OutlinedBox"
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:hint="Correo de Administrador"
                app:boxStrokeColor="#263238"
                app:hintTextColor="#263238"
                android:textColorHint="#757575"
                app:boxBackgroundColor="#F5F5F5"
                app:startIconDrawable="@android:drawable/ic_dialog_email"
                app:startIconTint="#546E7A"
                android:layout_marginBottom="16dp">
                <com.google.android.material.textfield.TextInputEditText
                    android:id="@+id/adminemailet"
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:inputType="textEmailAddress"
                    android:textColor="#000000" />
            </com.google.android.material.textfield.TextInputLayout>
            <com.google.android.material.textfield.TextInputLayout
                style="@style/Widget.MaterialComponents.TextInputLayout.OutlinedBox"
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:hint="Contraseña"
                app:boxStrokeColor="#263238"
                app:hintTextColor="#263238"
                android:textColorHint="#757575"
                app:boxBackgroundColor="#F5F5F5"
                app:endIconMode="password_toggle"
                app:endIconTint="#546E7A"
                app:startIconDrawable="@android:drawable/ic_lock_idle_lock"
                app:startIconTint="#546E7A"
                android:layout_marginBottom="24dp">
                <com.google.android.material.textfield.TextInputEditText
                    android:id="@+id/adminpasswordet"
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:inputType="textPassword"
                    android:textColor="#000000" />
            </com.google.android.material.textfield.TextInputLayout>
            <Button
                android:id="@+id/adminloginbtn"
                android:layout_width="match_parent"
                android:layout_height="60dp"
                android:text="ACCEDER AL PANEL"
                android:textSize="16sp"
                android:textStyle="bold"
                android:textColor="#FFFFFF"
                android:backgroundTint="#263238"
                app:cornerRadius="12dp"
                android:layout_marginBottom="16dp"/>
            <Button
                android:id="@+id/admincreateaccbtn"
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:text="¿Eres nuevo? Crea una cuenta"
                android:textColor="#1976D2"
                android:backgroundTint="@android:color/transparent"
                android:textSize="14sp"
                android:textAllCaps="false"
                style="?attr/borderlessButtonStyle"/>
        </LinearLayout>
    </androidx.cardview.widget.CardView>
</androidx.constraintlayout.widget.ConstraintLayout>
```

**6.2 Registro de Administrador**
**Lógica:** `createadminacc.java`
**Diseño:** `activity_createadminacc.xml`
* **Función:** Crea una cuenta maestra y la registra en el nodo "Admin".
* **Importancia:** Gestión de permisos de alto nivel.

### Código Fuente Java:

```Java

package com.example.bustracker1;
import androidx.annotation.NonNull;
import androidx.appcompat.app.AppCompatActivity;
import android.content.Intent;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.Toast;
import com.google.android.gms.tasks.OnCompleteListener;
import com.google.android.gms.tasks.Task;
import com.google.firebase.auth.AuthResult;
import com.google.firebase.auth.FirebaseAuth;
import com.google.firebase.database.DataSnapshot;
import com.google.firebase.database.DatabaseError;
import com.google.firebase.database.DatabaseReference;
import com.google.firebase.database.FirebaseDatabase;
import com.google.firebase.database.ValueEventListener;
import bustracker1.R;
public class createadminacc extends AppCompatActivity {
    private FirebaseAuth mAuth;
    private EditText emailet, pswdet, repswdet;
    private Button createaccbtn;
    // Referencia a la raíz de la base de datos
    FirebaseDatabase database = FirebaseDatabase.getInstance();
    DatabaseReference myRef = database.getReference();
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_createadminacc);
        // Vincular elementos de la interfaz
        emailet = (EditText) findViewById(R.id.admincaccemailet);
        pswdet = (EditText) findViewById(R.id.admincaccpswdet);
        repswdet = (EditText) findViewById(R.id.admincaccpswdconfirmet);
        createaccbtn = (Button) findViewById(R.id.adminbtncreateacc);
        createaccbtn.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                createaccount();
            }
        });
    }
    private void createaccount() {
        // Obtener textos de los campos
        String emailtxt = emailet.getText().toString();
        String pswdtxt = pswdet.getText().toString();
        String repswdtxt = repswdet.getText().toString();
        // --- VALIDACIONES DE CAMPOS ---
        if (emailtxt.isEmpty()) {
            Toast.makeText(createadminacc.this, "Por favor ingresa el correo", Toast.LENGTH_SHORT).show();
        } else if (pswdtxt.isEmpty()) {
            Toast.makeText(createadminacc.this, "Por favor ingresa la contraseña", Toast.LENGTH_SHORT).show();
        } else if (repswdtxt.isEmpty()) {
            Toast.makeText(createadminacc.this, "Por favor confirma tu contraseña", Toast.LENGTH_SHORT).show();
        } else if (!pswdtxt.equals(repswdtxt)) {
            Toast.makeText(createadminacc.this, "Las contraseñas no coinciden", Toast.LENGTH_SHORT).show();
        } else {
            // --- VERIFICACIÓN DE SEGURIDAD ---
            // Revisamos si ya existe una carpeta "Admin" en la base de datos
            myRef.addListenerForSingleValueEvent(new ValueEventListener() {
                @Override
                public void onDataChange(@NonNull DataSnapshot snapshot) {
                    if (snapshot.hasChild("Admin")) {
                        // Si ya existe un admin, prohibimos crear otro
                        Toast.makeText(createadminacc.this, "Ya existe un Administrador registrado", Toast.LENGTH_SHORT).show();
                    } else {
                        // Si no hay admin, procedemos a crear la cuenta
                        mAuth = FirebaseAuth.getInstance();
                        mAuth.createUserWithEmailAndPassword(emailtxt, pswdtxt).addOnCompleteListener(createadminacc.this, new OnCompleteListener<AuthResult>() {
                            @Override
                            public void onComplete(@NonNull Task<AuthResult> task) {
                                if (task.isSuccessful()) {
                                    // Guardamos el correo en el nodo "Admin" para marcarlo
                                    myRef.child("Admin").setValue(mAuth.getCurrentUser().getEmail());
                                    // Mensaje de éxito y cambio de pantalla
                                    Toast.makeText(createadminacc.this, "Cuenta de Admin creada exitosamente", Toast.LENGTH_SHORT).show();
                                    Intent intent = new Intent(createadminacc.this, admin.class);
                                    startActivity(intent);
                                } else {
                                    // Error al crear usuario en Auth
                                    Toast.makeText(createadminacc.this, "Error al crear la cuenta", Toast.LENGTH_SHORT).show();
                                }
                            }
                        });
                    }
                }
                @Override
                public void onCancelled(@NonNull DatabaseError error) {}
            });
        }
    }
}
```

### Código Fuente XML:

```XML

<?xml version="1.0" encoding="utf-8"?>
<ScrollView xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="#263238"
    android:fillViewport="true"
    tools:context=".createadminacc">
    <androidx.constraintlayout.widget.ConstraintLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:padding="24dp">
        <TextView
            android:id="@+id/tvHeader"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginTop="40dp"
            android:text="Nuevo Administrador"
            android:textColor="#FFFFFF"
            android:textSize="28sp"
            android:textStyle="bold"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toTopOf="parent" />
        <TextView
            android:id="@+id/tvSubHeader"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginTop="8dp"
            android:text="Registra una cuenta de gestión"
            android:textColor="#B0BEC5"
            android:textSize="16sp"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toBottomOf="@+id/tvHeader" />
        <androidx.cardview.widget.CardView
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="32dp"
            app:cardBackgroundColor="#FFFFFF"
            app:cardCornerRadius="20dp"
            app:cardElevation="10dp"
            app:layout_constraintTop_toBottomOf="@+id/tvSubHeader"
            tools:layout_editor_absoluteX="24dp">
            <LinearLayout
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:orientation="vertical"
                android:padding="32dp">
                <ImageView
                    android:layout_width="60dp"
                    android:layout_height="60dp"
                    android:layout_gravity="center"
                    android:layout_marginBottom="24dp"
                    android:src="@android:drawable/ic_secure"
                    app:tint="#43A047" />
                <com.google.android.material.textfield.TextInputLayout
                    style="@style/Widget.MaterialComponents.TextInputLayout.OutlinedBox"
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:layout_marginBottom="16dp"
                    android:hint="Correo Electrónico"
                    app:boxStrokeColor="#263238"
                    app:hintTextColor="#263238"
                    android:textColorHint="#757575"
                    app:boxBackgroundColor="#F5F5F5"
                    app:startIconDrawable="@android:drawable/ic_dialog_email"
                    app:startIconTint="#546E7A">
                    <com.google.android.material.textfield.TextInputEditText
                        android:id="@+id/admincaccemailet"
                        android:layout_width="match_parent"
                        android:layout_height="wrap_content"
                        android:inputType="textEmailAddress"
                        android:textColor="#000000" />
                </com.google.android.material.textfield.TextInputLayout>
                <com.google.android.material.textfield.TextInputLayout
                    style="@style/Widget.MaterialComponents.TextInputLayout.OutlinedBox"
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:layout_marginBottom="16dp"
                    android:hint="Contraseña"
                    app:boxStrokeColor="#263238"
                    app:hintTextColor="#263238"
                    android:textColorHint="#757575"
                    app:boxBackgroundColor="#F5F5F5"
                    app:endIconMode="password_toggle"
                    app:endIconTint="#546E7A"
                    app:startIconDrawable="@android:drawable/ic_lock_idle_lock"
                    app:startIconTint="#546E7A">
                    <com.google.android.material.textfield.TextInputEditText
                        android:id="@+id/admincaccpswdet"
                        android:layout_width="match_parent"
                        android:layout_height="wrap_content"
                        android:inputType="textPassword"
                        android:textColor="#000000" />
                </com.google.android.material.textfield.TextInputLayout>
                <com.google.android.material.textfield.TextInputLayout
                    style="@style/Widget.MaterialComponents.TextInputLayout.OutlinedBox"
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:layout_marginBottom="32dp"
                    android:hint="Confirmar Contraseña"
                    app:boxStrokeColor="#263238"
                    app:hintTextColor="#263238"
                    android:textColorHint="#757575"
                    app:boxBackgroundColor="#F5F5F5"
                    app:endIconMode="password_toggle"
                    app:endIconTint="#546E7A"
                    app:startIconDrawable="@android:drawable/ic_lock_idle_lock"
                    app:startIconTint="#546E7A">
                    <com.google.android.material.textfield.TextInputEditText
                        android:id="@+id/admincaccpswdconfirmet"
                        android:layout_width="match_parent"
                        android:layout_height="wrap_content"
                        android:inputType="textPassword"
                        android:textColor="#000000" />
                </com.google.android.material.textfield.TextInputLayout>
                <Button
                    android:id="@+id/adminbtncreateacc"
                    android:layout_width="match_parent"
                    android:layout_height="60dp"
                    android:backgroundTint="#43A047"
                    android:text="CREAR CUENTA"
                    android:textColor="#FFFFFF"
                    android:textSize="18sp"
                    android:textStyle="bold"
                    app:cornerRadius="12dp" />
            </LinearLayout>
        </androidx.cardview.widget.CardView>
    </androidx.constraintlayout.widget.ConstraintLayout>
</ScrollView>
```

**6.3 Panel Principal (Dashboard)**
**Lógica:** `admin.java`
**Diseño:** `activity_admin.xml`
* **Función:** Menú central con accesos a Pasajeros, Conductores y Rutas.
* **Importancia:** Centro de operaciones.

### Código Fuente Java:

```Java

package com.example.bustracker1;
import androidx.appcompat.app.AppCompatActivity;
import androidx.cardview.widget.CardView;
import android.content.Intent;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import bustracker1.R;
public class admin extends AppCompatActivity {
    // Variables para los botones del menú principal (Tarjetas y Botón de Salir)
    CardView pasajerobtn, driverbtn, addroutebtn;
    Button signoutbtn;
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(bustracker1.R.layout.activity_admin);
        // Vinculación de las vistas con el archivo de diseño XML
        pasajerobtn = findViewById(R.id.Pasajerodetailsbtn);
        driverbtn = findViewById(R.id.driverdetailsbtn);
        addroutebtn = findViewById(R.id.btn_add_route);
        signoutbtn = findViewById(R.id.btnSignOutAdmin);
        // 1. BOTÓN PASAJEROS: Ver la lista de alumnos registrados
        pasajerobtn.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                Intent intent = new Intent(admin.this, adminPasajeropage.class);
                startActivity(intent);
            }
        });
        // 2. BOTÓN CONDUCTORES: Gestionar choferes y autobuses
        driverbtn.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                Intent intent = new Intent(admin.this, admindriverpage.class);
                startActivity(intent);
            }
        });
        // 3. BOTÓN RUTAS: Configurar paradas en el mapa
        addroutebtn.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                Intent intent = new Intent(admin.this, AdminChooseDriverActivity.class);
                startActivity(intent);
            }
        });
        // 4. CERRAR SESIÓN: Salir y volver a la pantalla de login
        signoutbtn.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                Intent intent = new Intent(admin.this, adminlogin.class);
                startActivity(intent);
                finish(); // Borra esta pantalla del historial
            }
        });
    }
}
```

### Código Fuente XML:

```XML

<?xml version="1.0" encoding="utf-8"?>
<ScrollView xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="#263238"
    android:fillViewport="true"
    tools:context="com.example.bustracker1.admin">
    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        android:padding="24dp">
        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginTop="20dp"
            android:text="Panel de Administrador"
            android:textColor="#FFFFFF"
            android:textSize="32sp"
            android:textStyle="bold" />
        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginTop="8dp"
            android:layout_marginBottom="40dp"
            android:text="Gestiona usuarios, flota y rutas"
            android:textColor="#B0BEC5"
            android:textSize="18sp" />
        <androidx.cardview.widget.CardView
            android:id="@+id/Pasajerodetailsbtn"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginBottom="20dp"
            android:clickable="true"
            android:focusable="true"
            android:foreground="?android:attr/selectableItemBackground"
            app:cardBackgroundColor="#FFFFFF"
            app:cardCornerRadius="16dp"
            app:cardElevation="8dp">
            <androidx.constraintlayout.widget.ConstraintLayout
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:padding="24dp">
                <ImageView
                    android:id="@+id/iconPassenger"
                    android:layout_width="48dp"
                    android:layout_height="48dp"
                    android:src="@android:drawable/ic_menu_myplaces"
                    app:tint="#1E88E5"
                    app:layout_constraintBottom_toBottomOf="parent"
                    app:layout_constraintStart_toStartOf="parent"
                    app:layout_constraintTop_toTopOf="parent" />
                <TextView
                    android:layout_width="0dp"
                    android:layout_height="wrap_content"
                    android:layout_marginStart="24dp"
                    android:text="GESTIONAR PASAJEROS"
                    android:textColor="#263238"
                    android:textSize="20sp"
                    android:textStyle="bold"
                    app:layout_constraintBottom_toBottomOf="parent"
                    app:layout_constraintEnd_toStartOf="@+id/arrow1"
                    app:layout_constraintStart_toEndOf="@+id/iconPassenger"
                    app:layout_constraintTop_toTopOf="parent" />
                <ImageView
                    android:id="@+id/arrow1"
                    android:layout_width="wrap_content"
                    android:layout_height="wrap_content"
                    android:src="@android:drawable/ic_media_play"
                    app:tint="#757575"
                    app:layout_constraintBottom_toBottomOf="parent"
                    app:layout_constraintEnd_toEndOf="parent"
                    app:layout_constraintTop_toTopOf="parent" />
            </androidx.constraintlayout.widget.ConstraintLayout>
        </androidx.cardview.widget.CardView>
        <androidx.cardview.widget.CardView
            android:id="@+id/driverdetailsbtn"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginBottom="20dp"
            android:clickable="true"
            android:focusable="true"
            android:foreground="?android:attr/selectableItemBackground"
            app:cardBackgroundColor="#FFFFFF"
            app:cardCornerRadius="16dp"
            app:cardElevation="8dp">
            <androidx.constraintlayout.widget.ConstraintLayout
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:padding="24dp">
                <ImageView
                    android:id="@+id/iconDriver"
                    android:layout_width="48dp"
                    android:layout_height="48dp"
                    android:src="@drawable/autobus_icon"
                    app:layout_constraintBottom_toBottomOf="parent"
                    app:layout_constraintStart_toStartOf="parent"
                    app:layout_constraintTop_toTopOf="parent" />
                <TextView
                    android:layout_width="0dp"
                    android:layout_height="wrap_content"
                    android:layout_marginStart="24dp"
                    android:text="GESTIONAR CONDUCTORES"
                    android:textColor="#263238"
                    android:textSize="20sp"
                    android:textStyle="bold"
                    app:layout_constraintBottom_toBottomOf="parent"
                    app:layout_constraintEnd_toStartOf="@+id/arrow2"
                    app:layout_constraintStart_toEndOf="@+id/iconDriver"
                    app:layout_constraintTop_toTopOf="parent" />
                <ImageView
                    android:id="@+id/arrow2"
                    android:layout_width="wrap_content"
                    android:layout_height="wrap_content"
                    android:src="@android:drawable/ic_media_play"
                    app:tint="#757575"
                    app:layout_constraintBottom_toBottomOf="parent"
                    app:layout_constraintEnd_toEndOf="parent"
                    app:layout_constraintTop_toTopOf="parent" />
            </androidx.constraintlayout.widget.ConstraintLayout>
        </androidx.cardview.widget.CardView>
        <androidx.cardview.widget.CardView
            android:id="@+id/btn_add_route"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginBottom="40dp"
            android:clickable="true"
            android:focusable="true"
            android:foreground="?android:attr/selectableItemBackground"
            app:cardBackgroundColor="#FFFFFF"
            app:cardCornerRadius="16dp"
            app:cardElevation="8dp">
            <androidx.constraintlayout.widget.ConstraintLayout
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:padding="24dp">
                <ImageView
                    android:id="@+id/iconRoute"
                    android:layout_width="48dp"
                    android:layout_height="48dp"
                    android:src="@android:drawable/ic_menu_mapmode"
                    app:tint="#43A047"
                    app:layout_constraintBottom_toBottomOf="parent"
                    app:layout_constraintStart_toStartOf="parent"
                    app:layout_constraintTop_toTopOf="parent" />
                <TextView
                    android:layout_width="0dp"
                    android:layout_height="wrap_content"
                    android:layout_marginStart="24dp"
                    android:text="AGREGAR NUEVA RUTA"
                    android:textColor="#263238"
                    android:textSize="20sp"
                    android:textStyle="bold"
                    app:layout_constraintBottom_toBottomOf="parent"
                    app:layout_constraintEnd_toStartOf="@+id/arrow3"
                    app:layout_constraintStart_toEndOf="@+id/iconRoute"
                    app:layout_constraintTop_toTopOf="parent" />
                <ImageView
                    android:id="@+id/arrow3"
                    android:layout_width="wrap_content"
                    android:layout_height="wrap_content"
                    android:src="@android:drawable/ic_menu_add"
                    app:tint="#43A047"
                    app:layout_constraintBottom_toBottomOf="parent"
                    app:layout_constraintEnd_toEndOf="parent"
                    app:layout_constraintTop_toTopOf="parent" />
            </androidx.constraintlayout.widget.ConstraintLayout>
        </androidx.cardview.widget.CardView>
        <Button
            android:id="@+id/btnSignOutAdmin"
            android:layout_width="match_parent"
            android:layout_height="60dp"
            android:text="Cerrar Sesión"
            android:textSize="16sp"
            android:textStyle="bold"
            android:textColor="#FFFFFF"
            android:backgroundTint="#D32F2F"
            android:layout_marginBottom="20dp" />
    </LinearLayout>
</ScrollView>
```

**6.4 Gestión de Pasajeros**
**Lógica:** `adminPasajeropage.java`
**Diseño:** `activity_adminpasajeropage.xml`
* **Función:** Lista en tiempo real de alumnos registrados.
* **Importancia:** Control de usuarios.

### Código Fuente Java:

```Java

package com.example.bustracker1;
import androidx.annotation.NonNull;
import androidx.appcompat.app.AppCompatActivity;
import android.content.Intent;
import android.os.Bundle;
import android.view.View;
import android.view.ViewGroup;
import android.widget.AdapterView;
import android.widget.ArrayAdapter;
import android.widget.ListView;
import android.widget.TextView;
import android.widget.Toast;
import com.google.firebase.database.DataSnapshot;
import com.google.firebase.database.DatabaseError;
import com.google.firebase.database.DatabaseReference;
import com.google.firebase.database.FirebaseDatabase;
import com.google.firebase.database.ValueEventListener;
import java.util.ArrayList;
import bustracker1.R;
public class adminPasajeropage extends AppCompatActivity {
    ListView listView;
    ArrayList<Pasajero> pasajeroList = new ArrayList<>();
    DatabaseReference PasajeroRef;
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(bustracker1.R.layout.activity_adminpasajeropage);
        // Inicializar la vista y la referencia a "Pasajeros" en Firebase
        listView = findViewById(R.id.listViewPasajeros);
        PasajeroRef = FirebaseDatabase.getInstance().getReference("Pasajeros");
        loadPasajeros(); // Iniciar carga de datos
    }
    private void loadPasajeros() {
        // Escuchar cambios en la base de datos en tiempo real
        PasajeroRef.addValueEventListener(new ValueEventListener() {
            @Override
            public void onDataChange(@NonNull DataSnapshot snapshot) {
                pasajeroList.clear(); // Limpiar lista para evitar duplicados al actualizar
                // Verificar si la base de datos está vacía
                if (!snapshot.exists()) {
                    Toast.makeText(adminPasajeropage.this, "No hay alumnos registrados", Toast.LENGTH_SHORT).show();
                    return;
                }
                // Recorrer cada estudiante encontrado
                for (DataSnapshot ds: snapshot.getChildren()) {
                    // Extraer datos (Asegúrate que los nombres coincidan con Firebase)
                    String uid = ds.getKey(); // ID Único
                    String name = ds.child("Pasajeroname").getValue(String.class);
                    String roll = ds.child("rollno").getValue(String.class);
                    String bus = ds.child("busno").getValue(String.class);
                    String parent = ds.child("parentsname").getValue(String.class);
                    String phone = ds.child("phone").getValue(String.class);
                    // Crear objeto Pasajero y añadirlo a la lista local
                    Pasajero pasajero = new Pasajero(uid, name, roll, bus, parent, phone);
                    pasajeroList.add(pasajero);
                }
                // --- CONFIGURAR ADAPTADOR VISUAL ---
                // Usamos un adaptador anónimo para personalizar cómo se ve cada fila
                ArrayAdapter<Pasajero> adapter = new ArrayAdapter<Pasajero>(adminPasajeropage.this, R.layout.item_pasajero_row, pasajeroList) {
                    @Override
                    public View getView(int position, View convertView, ViewGroup parent) {
                        if (convertView == null) {
                            convertView = getLayoutInflater().inflate(R.layout.item_pasajero_row, parent, false);
                        }
                        Pasajero currentPasajero = pasajeroList.get(position);
                        TextView tvName = convertView.findViewById(R.id.row_name);
                        TextView tvRoll = convertView.findViewById(R.id.row_roll);
                        TextView tvBus = convertView.findViewById(R.id.row_bus);
                        // Asignar textos manejando posibles valores nulos
                        tvName.setText(currentPasajero.getNombre() != null ? currentPasajero.getNombre() : "Sin Nombre");
                        tvRoll.setText("Matrícula: " + (currentPasajero.getRoll() != null ? currentPasajero.getRoll() : "N/A"));
                        tvBus.setText("Bus: " + (currentPasajero.getBus() != null ? currentPasajero.getBus() : "N/A"));
                        return convertView;
                    }
                };
                listView.setAdapter(adapter);
                // --- CLIC PARA EDITAR ---
                // Al tocar un alumno, abrimos la pantalla de edición
                listView.setOnItemClickListener(new AdapterView.OnItemClickListener() {
                    @Override
                    public void onItemClick(AdapterView<?> parent, View view, int position, long id) {
                        Pasajero selectedPasajero = pasajeroList.get(position);
                        Intent intent = new Intent(adminPasajeropage.this, editPasajerodetails.class);
                        intent.putExtra("USER_ID", selectedPasajero.getId()); // Pasamos la clave única
                        startActivity(intent);
                    }
                });
            }
            @Override
            public void onCancelled(@NonNull DatabaseError error) {
                Toast.makeText(adminPasajeropage.this, "Error: " + error.getMessage(), Toast.LENGTH_SHORT).show();
            }
        });
    }
}
```

### Código Fuente XML:

```XML

<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:background="#263238"
    android:padding="16dp">
    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Lista de Pasajeros"
        android:textColor="#FFFFFF"
        android:textSize="28sp"
        android:textStyle="bold"
        android:layout_marginBottom="4dp"/>
    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Toca un pasajero para editar sus datos"
        android:textColor="#B0BEC5"
        android:textSize="14sp"
        android:layout_marginBottom="16dp"/>
    <ListView
        android:id="@+id/listViewPasajeros"
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:layout_weight="1"
        android:divider="@android:color/transparent"
        android:dividerHeight="10dp"/>
</LinearLayout>
```

**6.5 Gestión de Conductores**
**Lógica:** `admindriverpage.java`
**Diseño:** `activity_admindriverpage.xml`
* **Función:** Visualiza y elimina conductores activos.
* **Importancia:** Mantenimiento de la flota.

### Código Fuente Java:

```Java

package com.example.bustracker1;
import androidx.annotation.NonNull;
import androidx.appcompat.app.AppCompatActivity;
import android.content.Intent;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.Toast;
import com.google.firebase.auth.FirebaseAuth;
import com.google.firebase.database.DataSnapshot;
import com.google.firebase.database.DatabaseError;
import com.google.firebase.database.DatabaseReference;
import com.google.firebase.database.FirebaseDatabase;
import com.google.firebase.database.ValueEventListener;
import bustracker1.R;
public class admindriverpage extends AppCompatActivity {
    // Variables de UI y Firebase
    FirebaseAuth mAuth;
    EditText dbview, removeemail;
    Button addbtn, removebtn, donebtn;
    FirebaseDatabase database = FirebaseDatabase.getInstance();
    DatabaseReference myRef = database.getReference("Bus no");
    // Datos de los buses
    DatabaseReference db = database.getReference("Drivers");
    // Referencia ID conductor -> Bus
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_admindriverpage);
        // Vincular vistas
        dbview = (EditText) findViewById(R.id.databaseview);
        addbtn = (Button) findViewById(R.id.driveraddbtn);
        removebtn = (Button) findViewById(R.id.driveremovebtn);
        donebtn = (Button) findViewById(R.id.removedonebtn);
        removeemail = (EditText) findViewById(R.id.removeemailet);
        // Estado inicial: Ocultar opciones de borrar y limpiar texto
        removeemail.setVisibility(View.INVISIBLE);
        donebtn.setVisibility(View.INVISIBLE);
        dbview.getText().clear();
        // 1. CARGAR DATOS: Lee todos los buses y los muestra en pantalla
        myRef.addListenerForSingleValueEvent(new ValueEventListener() {
            @Override
            public void onDataChange(@NonNull DataSnapshot snapshot) {
                for (DataSnapshot childSnapshot: snapshot.getChildren()) {
                    // Extraer datos de cada bus
                    String Busno = childSnapshot.getKey();
                    String nametxt = childSnapshot.child("name").getValue().toString();
                    String emailtxt = childSnapshot.child("email").getValue().toString();
                    String pswdtxt = childSnapshot.child("password").getValue().toString();
                    // Verificar si tiene ubicación GPS guardada
                    String lattxt = "", longtxt = "";
                    if (childSnapshot.hasChild("Location")) {
                        lattxt = childSnapshot.child("Location").child("latitude").getValue().toString();
                        longtxt = childSnapshot.child("Location").child("longitude").getValue().toString();
                    }
                    // Mostrar toda la info en el cuadro de texto grande
                    dbview.append("Busno:" + Busno + ":\n" + "Name:" + nametxt + "\n" + "Email:" + emailtxt + "\n" + "Password:" + pswdtxt + "\n" + "Latitude:" + lattxt + "\n" + "Longitude:" + longtxt + "\n\n");
                }
            }
            @Override
            public void onCancelled(@NonNull DatabaseError error) {}
        });
        // 2. BOTÓN AGREGAR: Ir a la pantalla de registro
        addbtn.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                Intent intent = new Intent(admindriverpage.this, Admin_add_driver.class);
                startActivity(intent);
            }
        });
        // 3. BOTÓN ELIMINAR: Hace visibles los campos ocultos
        removebtn.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                removeemail.setVisibility(View.VISIBLE);
                donebtn.setVisibility(View.VISIBLE);
                Toast.makeText(admindriverpage.this, "Ingresa el # de Bus para borrar", Toast.LENGTH_SHORT).show();
            }
        });
        // 4. CONFIRMAR ELIMINACIÓN: Borra el bus de la base de datos
        donebtn.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                // NOTA: Aunque la variable se llama 'removeemail', la lógica usa el Número de Bus
                String busnotxt = removeemail.getText().toString();
                if (busnotxt.isEmpty()) {
                    Toast.makeText(admindriverpage.this, "Por favor ingresa el dato", Toast.LENGTH_SHORT).show();
                } else {
                    // Busca en la referencia 'Drivers' para encontrar coincidencia
                    db.addListenerForSingleValueEvent(new ValueEventListener() {
                        @Override
                        public void onDataChange(@NonNull DataSnapshot snapshot) {
                            for (DataSnapshot childSnapshot: snapshot.getChildren()) {
                                // Si el valor en Drivers coincide con el texto ingresado (Bus No)
                                if (childSnapshot.getValue().toString().equals(busnotxt)) {
                                    String busno = childSnapshot.getValue().toString();
                                    // 1. Borrar relación en 'Drivers'
                                    childSnapshot.getRef().removeValue();
                                    // 2. Borrar todos los datos en 'Bus no'
                                    myRef.child(busno).removeValue();
                                }
                            }
                            // Recargar la actividad para ver cambios
                            finish();
                            startActivity(getIntent());
                        }
                        @Override
                        public void onCancelled(@NonNull DatabaseError error) {}
                    });
                }
            }
        });
    }
}
```

 ### Código Fuente XML:

```XML

<?xml version="1.0" encoding="utf-8"?>
<ScrollView xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="#263238"
    android:fillViewport="true"
    tools:context=".admindriverpage">
    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        android:padding="24dp">
        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginTop="10dp"
            android:layout_marginBottom="20dp"
            android:text="Gestión de Flota"
            android:textColor="#FFFFFF"
            android:textSize="28sp"
            android:textStyle="bold" />
        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Lista de Conductores Activos"
            android:textColor="#B0BEC5"
            android:layout_marginBottom="8dp"/>
        <androidx.cardview.widget.CardView
            android:layout_width="match_parent"
            android:layout_height="250dp"
            app:cardBackgroundColor="#FFFFFF"
            app:cardCornerRadius="12dp"
            app:cardElevation="4dp">
            <EditText
                android:id="@+id/databaseview"
                android:layout_width="match_parent"
                android:layout_height="match_parent"
                android:background="@android:color/transparent"
                android:enabled="false"
                android:gravity="top|start"
                android:inputType="textMultiLine"
                android:padding="16dp"
                android:scrollbars="vertical"
                android:text="Cargando datos..."
                android:textColor="#263238"
                android:textSize="16sp"
                android:textStyle="normal" />
        </androidx.cardview.widget.CardView>
        <LinearLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:orientation="horizontal"
            android:layout_marginTop="24dp"
            android:weightSum="2">
            <Button
                android:id="@+id/driveraddbtn"
                android:layout_width="0dp"
                android:layout_height="60dp"
                android:layout_weight="1"
                android:layout_marginEnd="8dp"
                android:backgroundTint="#43A047"
                android:text="Añadir\nNuevo"
                android:textColor="#FFFFFF"
                android:textSize="14sp"
                app:icon="@android:drawable/ic_input_add"
                app:iconGravity="textStart" />
            <Button
                android:id="@+id/driveremovebtn"
                android:layout_width="0dp"
                android:layout_height="60dp"
                android:layout_weight="1"
                android:layout_marginStart="8dp"
                android:backgroundTint="#D32F2F"
                android:text="Modo\nEliminar"
                android:textColor="#FFFFFF"
                android:textSize="14sp"
                app:icon="@android:drawable/ic_menu_delete"
                app:iconGravity="textStart" />
        </LinearLayout>
        <View
            android:layout_width="match_parent"
            android:layout_height="1dp"
            android:background="#546E7A"
            android:layout_marginVertical="24dp"/>
        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Zona de Eliminación"
            android:textColor="#FFCDD2"
            android:textStyle="bold"
            android:layout_marginBottom="10dp"/>
        <androidx.cardview.widget.CardView
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            app:cardBackgroundColor="#FFEBEE"
            app:cardCornerRadius="12dp">
            <LinearLayout
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:orientation="vertical"
                android:padding="16dp">
                <com.google.android.material.textfield.TextInputLayout
                    style="@style/Widget.MaterialComponents.TextInputLayout.OutlinedBox"
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:hint="N° de Autobús a Eliminar">
                    <com.google.android.material.textfield.TextInputEditText
                        android:id="@+id/removeemailet"
                        android:layout_width="match_parent"
                        android:layout_height="wrap_content"
                        android:inputType="number"
                        android:textColor="#B71C1C" />
                </com.google.android.material.textfield.TextInputLayout>
                <Button
                    android:id="@+id/removedonebtn"
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:layout_marginTop="12dp"
                    android:backgroundTint="#B71C1C"
                    android:text="CONFIRMAR ELIMINACIÓN (HECHO)"
                    android:textColor="#FFFFFF"
                    android:textStyle="bold" />
            </LinearLayout>
        </androidx.cardview.widget.CardView>
    </LinearLayout>
</ScrollView>
```

**6.6 Agregar Conductor**
**Lógica:** `Admin_add_driver.java`
**Diseño:** `activity_admin_add_driver.xml`
* **Función:** Registra un nuevo chofer asignándole un autobús.
* **Importancia:** Alta de empleados.

### Código Fuente Java:

```Java

package com.example.bustracker1;
import androidx.annotation.NonNull;
import androidx.appcompat.app.AppCompatActivity;
import android.content.Intent;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.Toast;
import com.google.android.gms.tasks.OnCompleteListener;
import com.google.android.gms.tasks.Task;
import com.google.firebase.auth.AuthResult;
import com.google.firebase.auth.FirebaseAuth;
import com.google.firebase.database.DatabaseReference;
import com.google.firebase.database.FirebaseDatabase;
import bustracker1.R;
public class Admin_add_driver extends AppCompatActivity {
    // Declaración de variables para la interfaz y Firebase
    EditText dname, dbusno, demail, dpswd;
    Button addbtn;
    FirebaseAuth mAuth; // Para crear usuarios (autenticación)
    FirebaseDatabase database = FirebaseDatabase.getInstance();
    DatabaseReference myRef = database.getReference(); // Referencia a la base de datos
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_admin_add_driver);
        // Inicializar la instancia de autenticación de Firebase
        mAuth = FirebaseAuth.getInstance();
        // Vinculamos las variables con los elementos visuales del archivo XML (layout)
        dname = (EditText) findViewById(R.id.drivernameet);
        dbusno = (EditText) findViewById(R.id.driverbusno);
        demail = (EditText) findViewById(R.id.driveremailet);
        dpswd = (EditText) findViewById(R.id.driverpswdet);
        addbtn = (Button) findViewById(R.id.adddriverbtn);
        // Configuración del botón para agregar conductor
        addbtn.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                // Convertimos lo que el usuario escribió a texto (String)
                String dnametxt = dname.getText().toString();
                String dbusnotxt = dbusno.getText().toString();
                String demailtxt = demail.getText().toString();
                String dpswdtxt = dpswd.getText().toString();
                String messagetxt = ""; // Mensaje inicial vacío
                // Preparamos el objeto con los datos del conductor para guardar luego
                getbusdriverdata getdata = new getbusdriverdata(dnametxt, demailtxt, dpswdtxt, messagetxt);
                // --- VALIDACIONES (Chequeamos que no haya campos vacíos) ---
                if (dnametxt.isEmpty()) {
                    Toast.makeText(Admin_add_driver.this, "Por favor ingresa el nombre del conductor", Toast.LENGTH_SHORT).show();
                } else if (dbusnotxt.isEmpty()) {
                    Toast.makeText(Admin_add_driver.this, "Por favor ingresa el número de autobús", Toast.LENGTH_SHORT).show();
                } else if (demailtxt.isEmpty()) {
                    Toast.makeText(Admin_add_driver.this, "Por favor ingresa el correo electrónico", Toast.LENGTH_SHORT).show();
                } else if (dpswdtxt.isEmpty()) {
                    Toast.makeText(Admin_add_driver.this, "Por favor ingresa la contraseña", Toast.LENGTH_SHORT).show();
                } else {
                    // Si todos los campos están llenos, procedemos a crear el usuario en Firebase Auth
                    mAuth.createUserWithEmailAndPassword(demailtxt, dpswdtxt).addOnCompleteListener(Admin_add_driver.this, new OnCompleteListener<AuthResult>() {
                        @Override
                        public void onComplete(@NonNull Task<AuthResult> task) {
                            // Verificamos si la creación de la cuenta fue exitosa
                            if (task.isSuccessful()) {
                                // Guardamos el número de bus bajo el ID del conductor (UID)
                                // Esto sirve para saber qué bus maneja este conductor específico
                                myRef.child("Drivers").child(mAuth.getCurrentUser().getUid()).setValue(dbusnotxt);
                                // Guardamos los datos personales bajo el número de bus
                                myRef.child("Bus no").child(dbusnotxt).setValue(getdata);
                                // Mensaje de éxito
                                Toast.makeText(Admin_add_driver.this, "Cuenta creada exitosamente", Toast.LENGTH_SHORT).show();
                                // Navegamos a la siguiente pantalla (admindriverpage)
                                Intent intent = new Intent(Admin_add_driver.this, admindriverpage.class);
                                startActivity(intent);
                            } else {
                                // Si falló (ej: contraseña muy corta, email repetido o sin internet)
                                Toast.makeText(Admin_add_driver.this, "Error al crear la cuenta", Toast.LENGTH_SHORT).show();
                            }
                        }
                    });
                }
            }
        });
    }
}
```

### Código Fuente XML:

```XML

<?xml version="1.0" encoding="utf-8"?>
<ScrollView xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="#263238"
    android:fillViewport="true"
    tools:context=".Admin_add_driver">
    <androidx.constraintlayout.widget.ConstraintLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:padding="24dp">
        <TextView
            android:id="@+id/tvHeader"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginTop="20dp"
            android:text="Registrar Conductor"
            android:textColor="#FFFFFF"
            android:textSize="28sp"
            android:textStyle="bold"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toTopOf="parent" />
        <TextView
            android:id="@+id/tvSubHeader"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginTop="8dp"
            android:text="Ingresa los datos del nuevo empleado"
            android:textColor="#B0BEC5"
            android:textSize="16sp"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toBottomOf="@+id/tvHeader" />
        <androidx.cardview.widget.CardView
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="30dp"
            app:cardBackgroundColor="#FFFFFF"
            app:cardCornerRadius="20dp"
            app:cardElevation="12dp"
            app:layout_constraintTop_toBottomOf="@+id/tvSubHeader">
            <LinearLayout
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:orientation="vertical"
                android:padding="24dp">
                <com.google.android.material.textfield.TextInputLayout
                    style="@style/Widget.MaterialComponents.TextInputLayout.OutlinedBox"
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:layout_marginBottom="16dp"
                    android:hint="Nombre Completo"
                    app:boxStrokeColor="#263238"
                    app:hintTextColor="#263238"
                    android:textColorHint="#757575"
                    app:boxBackgroundColor="#F5F5F5"
                    app:startIconDrawable="@android:drawable/ic_menu_myplaces"
                    app:startIconTint="#546E7A">
                    <com.google.android.material.textfield.TextInputEditText
                        android:id="@+id/drivernameet"
                        android:layout_width="match_parent"
                        android:layout_height="wrap_content"
                        android:inputType="textPersonName"
                        android:textColor="#000000" />
                </com.google.android.material.textfield.TextInputLayout>
                <com.google.android.material.textfield.TextInputLayout
                    style="@style/Widget.MaterialComponents.TextInputLayout.OutlinedBox"
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:layout_marginBottom="16dp"
                    android:hint="Número de Autobús"
                    app:boxStrokeColor="#263238"
                    app:hintTextColor="#263238"
                    android:textColorHint="#757575"
                    app:boxBackgroundColor="#F5F5F5"
                    app:startIconDrawable="@drawable/autobus_icon">
                    <com.google.android.material.textfield.TextInputEditText
                        android:id="@+id/driverbusno"
                        android:layout_width="match_parent"
                        android:layout_height="wrap_content"
                        android:inputType="number"
                        android:textColor="#000000" />
                </com.google.android.material.textfield.TextInputLayout>
                <com.google.android.material.textfield.TextInputLayout
                    style="@style/Widget.MaterialComponents.TextInputLayout.OutlinedBox"
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:layout_marginBottom="16dp"
                    android:hint="Correo Electrónico"
                    app:boxStrokeColor="#263238"
                    app:hintTextColor="#263238"
                    android:textColorHint="#757575"
                    app:boxBackgroundColor="#F5F5F5"
                    app:startIconDrawable="@android:drawable/ic_dialog_email"
                    app:startIconTint="#546E7A">
                    <com.google.android.material.textfield.TextInputEditText
                        android:id="@+id/driveremailet"
                        android:layout_width="match_parent"
                        android:layout_height="wrap_content"
                        android:inputType="textEmailAddress"
                        android:textColor="#000000" />
                </com.google.android.material.textfield.TextInputLayout>
                <com.google.android.material.textfield.TextInputLayout
                    style="@style/Widget.MaterialComponents.TextInputLayout.OutlinedBox"
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:layout_marginBottom="30dp"
                    android:hint="Contraseña"
                    app:boxStrokeColor="#263238"
                    app:hintTextColor="#263238"
                    android:textColorHint="#757575"
                    app:boxBackgroundColor="#F5F5F5"
                    app:endIconMode="password_toggle"
                    app:endIconTint="#546E7A"
                    app:startIconDrawable="@android:drawable/ic_lock_idle_lock"
                    app:startIconTint="#546E7A">
                    <com.google.android.material.textfield.TextInputEditText
                        android:id="@+id/driverpswdet"
                        android:layout_width="match_parent"
                        android:layout_height="wrap_content"
                        android:inputType="textPassword"
                        android:textColor="#000000" />
                </com.google.android.material.textfield.TextInputLayout>
                <Button
                    android:id="@+id/adddriverbtn"
                    android:layout_width="match_parent"
                    android:layout_height="60dp"
                    android:backgroundTint="#43A047"
                    android:text="AÑADIR CONDUCTOR"
                    android:textColor="#FFFFFF"
                    android:textSize="18sp"
                    android:textStyle="bold" />
            </LinearLayout>
        </androidx.cardview.widget.CardView>
    </androidx.constraintlayout.widget.ConstraintLayout>
</ScrollView>
```

**6.7 Selección de Bus para Ruta**
**Lógica:** `AdminChooseDriverActivity.java`
**Diseño:** `activity_admin_choose_driver.xml`
* **Función:** Paso intermedio para seleccionar qué ruta se va a editar.
* **Importancia: Navegación lógica hacia el mapa.

### Código Fuente Java:

```Java

package com.example.bustracker1;
import android.content.Intent;
import android.os.Bundle;
import android.view.View;
import android.widget.AdapterView;
import android.widget.ArrayAdapter;
import android.widget.ListView;
import androidx.annotation.NonNull;
import androidx.appcompat.app.AppCompatActivity;
import com.google.firebase.database.DataSnapshot;
import com.google.firebase.database.DatabaseError;
import com.google.firebase.database.DatabaseReference;
import com.google.firebase.database.FirebaseDatabase;
import com.google.firebase.database.ValueEventListener;
import java.util.ArrayList;
import bustracker1.R;
public class AdminChooseDriverActivity extends AppCompatActivity {
    // Variables de interfaz y listas de datos
    ListView listView;
    ArrayList<String> driverListDisplay = new ArrayList<>(); // Lista visual (Texto para el usuario)
    ArrayList<String> driverBusNumbers = new ArrayList<>();
    // Lista de datos (Solo el número de bus)
    DatabaseReference driversRef;
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(bustracker1.R.layout.activity_admin_choose_driver);
        // Inicializar vistas y referencia a la base de datos "Drivers"
        listView = findViewById(R.id.listViewDrivers);
        driversRef = FirebaseDatabase.getInstance().getReference().child("Drivers");
        // Configurar el adaptador para mostrar la lista con diseño de letras negras
        final ArrayAdapter<String> adapter = new ArrayAdapter<>(this, R.layout.item_driver_list, driverListDisplay);
        listView.setAdapter(adapter);
        // --- 1. CARGAR LISTA DESDE FIREBASE ---
        // Escucha cambios en la base de datos y llena la lista automáticamente
        driversRef.addValueEventListener(new ValueEventListener() {
            @Override
            public void onDataChange(@NonNull DataSnapshot snapshot) {
                driverListDisplay.clear(); // Limpiar lista para evitar duplicados al actualizar
                driverBusNumbers.clear();
                for (DataSnapshot ds: snapshot.getChildren()) {
                    // Obtenemos el número de bus guardado bajo el ID del conductor
                    String busNo = ds.getValue().toString();
                    // Llenamos las listas (una para mostrar, otra para lógica interna)
                    driverListDisplay.add("Conductor - Autobús #" + busNo);
                    driverBusNumbers.add(busNo);
                }
                adapter.notifyDataSetChanged(); // Actualiza la pantalla
            }
            @Override
            public void onCancelled(@NonNull DatabaseError error) {}
        });
        // --- 2. SELECCIÓN DE CONDUCTOR ---
        // Al tocar un elemento, enviamos el número de bus a la siguiente pantalla (Mapa)
        listView.setOnItemClickListener(new AdapterView.OnItemClickListener() {
            @Override
            public void onItemClick(AdapterView<?> parent, View view, int position, long id) {
                // Recuperamos el número de bus real usando la posición del clic
                String selectedBus = driverBusNumbers.get(position);
                // Cambiamos de actividad enviando el dato "BUS_NUM"
                Intent intent = new Intent(AdminChooseDriverActivity.this, AdminAddStopActivity.class);
                intent.putExtra("BUS_NUM", selectedBus);
                startActivity(intent);
            }
        });
    }
}
```

### Código Fuente XML:

```XML

<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="20dp"
    android:background="#E6EE9C">
    <TextView
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Selecciona un Conductor"
        android:textSize="22sp"
        android:textStyle="bold"
        android:gravity="center"
        android:layout_marginBottom="20dp"/>
    <ListView
        android:id="@+id/listViewDrivers"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:background="#FFFFFF"/>
</LinearLayout>
```

**6.8 Mapa de Paradas (Agregar Ruta)**
**Lógica:** `AdminAddStopActivity.java`
**Diseño:** `activity_admin_add_stop.xml`
* **Función:** Mapa interactivo para guardar paradas (latitud/longitud) en Firebase.
* **Importancia:** Configuración geográfica del sistema.

### Código Fuente Java:

```Java

package com.example.bustracker1;
import androidx.annotation.NonNull;
import androidx.fragment.app.FragmentActivity;
import android.app.AlertDialog;
import android.content.DialogInterface;
import android.graphics.Bitmap;
import android.graphics.BitmapFactory;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.Toast;
import com.google.android.gms.maps.CameraUpdateFactory;
import com.google.android.gms.maps.GoogleMap;
import com.google.android.gms.maps.OnMapReadyCallback;
import com.google.android.gms.maps.SupportMapFragment;
import com.google.android.gms.maps.model.BitmapDescriptor;
import com.google.android.gms.maps.model.BitmapDescriptorFactory;
import com.google.android.gms.maps.model.LatLng;
import com.google.android.gms.maps.model.Marker;
import com.google.android.gms.maps.model.MarkerOptions;
import com.google.firebase.database.DataSnapshot;
import com.google.firebase.database.DatabaseError;
import com.google.firebase.database.DatabaseReference;
import com.google.firebase.database.FirebaseDatabase;
import com.google.firebase.database.ValueEventListener;
import java.util.HashMap;
import java.util.Map;
import bustracker1.R;
public class AdminAddStopActivity extends FragmentActivity implements OnMapReadyCallback {
    // --- VARIABLES GLOBALES ---
    private GoogleMap mMap;
    // Objeto para controlar el mapa
    private LatLng selectedLocation = null;
    // Coordenadas donde el admin hace clic
    private Marker tempMarker;
    // Marcador visual temporal (antes de guardar)
    // Elementos de la interfaz (UI)
    private EditText etName, etBuses, etNextRoute;
    private Button btnSave;
    // Referencias a Firebase
    DatabaseReference stopsRef;
    // Para guardar/leer las paradas
    DatabaseReference busLocationRef;
    // Para leer la ubicación del chofer en tiempo real
    String targetBusNum;
    // Número de bus que recibimos de la pantalla anterior
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(bustracker1.R.layout.activity_admin_add_stop);
        // 1. RECIBIR DATOS: Obtenemos el número de bus que el admin seleccionó antes
        targetBusNum = getIntent().getStringExtra("BUS_NUM");
        // 2. CONEXIÓN A FIREBASE: Apuntamos a la carpeta "BusStops"
        stopsRef = FirebaseDatabase.getInstance().getReference("BusStops");
        // Si tenemos un número de bus, preparamos la referencia para ver dónde está el chofer
        if (targetBusNum != null) {
            busLocationRef = FirebaseDatabase.getInstance().getReference().child("Bus no").child(targetBusNum).child("Location");
        }
        // 3. VINCULAR UI: Conectamos las variables con el diseño XML
        etName = findViewById(R.id.etStopName);
        etBuses = findViewById(R.id.etBuses);
        etNextRoute = findViewById(R.id.etNextRoute);
        btnSave = findViewById(R.id.btnSaveStop);
        // Pre-llenamos el campo de bus si ya lo sabemos
        if (targetBusNum != null) {
            etBuses.setText(targetBusNum);
        }
        // 4. INICIAR MAPA: Preparamos el fragmento del mapa
        SupportMapFragment mapFragment = (SupportMapFragment) getSupportFragmentManager().findFragmentById(R.id.map);
        if (mapFragment != null) {
            mapFragment.getMapAsync(this);
        }
        // 5. BOTÓN GUARDAR: Al hacer clic, llamamos a la función de guardar
        btnSave.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                saveStopToFirebase();
            }
        });
    }
    /**
     * Este método se ejecuta automáticamente cuando el mapa está listo para usarse.
     */
    @Override
    public void onMapReady(GoogleMap googleMap) {
        mMap = googleMap;
        // A. CARGAR PARADAS: Llama a la función que lee Firebase y pone los iconos
        loadExistingStops();
        // B. RASTREAR BUS: Si hay un bus asignado, mueve la cámara hacia él
        if (busLocationRef != null) {
            Toast.makeText(this, "Localizando Bus " + targetBusNum + "...", Toast.LENGTH_SHORT).show();
            trackDriverLocation();
        }
        // C. AGREGAR NUEVA PARADA (CLIC EN EL MAPA)
        mMap.setOnMapClickListener(new GoogleMap.OnMapClickListener() {
            @Override
            public void onMapClick(@NonNull LatLng latLng) {
                selectedLocation = latLng; // Guardamos las coordenadas del toque
                // Si ya había un marcador temporal, lo borramos para poner el nuevo
                if (tempMarker != null) {
                    tempMarker.remove();
                }
                // Creamos el marcador visual (Verde) para indicar dónde se guardará
                MarkerOptions options = new MarkerOptions().position(latLng).title("Nueva Ubicación (Sin guardar)").icon(BitmapDescriptorFactory.defaultMarker(BitmapDescriptorFactory.HUE_GREEN));
                tempMarker = mMap.addMarker(options);
                Toast.makeText(AdminAddStopActivity.this, "Llena los datos abajo y pulsa GUARDAR", Toast.LENGTH_SHORT).show();
            }
        });
        // D. INTERACCIÓN CON MARCADORES (VER O ELIMINAR)
        mMap.setOnMarkerClickListener(new GoogleMap.OnMarkerClickListener() {
            @Override
            public boolean onMarkerClick(@NonNull Marker marker) {
                // Ignoramos clics en el marcador temporal o en el bus del chofer
                if (marker.equals(tempMarker) || "Tu Autobús".equals(marker.getTitle())) {
                    return false;
                }
                // Si el marcador tiene datos ocultos (.getTag), es una parada guardada
                if (marker.getTag() != null) {
                    HashMap<String, String> info = (HashMap<String, String>) marker.getTag();
                    showStopOptionsDialog(info, marker); // Abrimos el menú de opciones
                    return true;
                }
                return false;
            }
        });
    }
    // --- FUNCIÓN PARA LEER Y DIBUJAR PARADAS DE FIREBASE ---
    private void loadExistingStops() {
        stopsRef.addValueEventListener(new ValueEventListener() {
            @Override
            public void onDataChange(@NonNull DataSnapshot snapshot) {
                mMap.clear(); // Limpiamos el mapa para evitar duplicados
                // Restauramos el marcador temporal si el admin estaba editando uno
                if (selectedLocation != null) {
                    tempMarker = mMap.addMarker(new MarkerOptions().position(selectedLocation).title("Nueva Ubicación").icon(BitmapDescriptorFactory.defaultMarker(BitmapDescriptorFactory.HUE_GREEN)));
                }
                // Recorremos todas las paradas en la base de datos
                for (DataSnapshot ds: snapshot.getChildren()) {
                    String name = ds.child("name").getValue(String.class);
                    String buses = ds.child("buses").getValue(String.class);
                    String nextDir = ds.child("nextDirection").getValue(String.class);
                    Double lat = ds.child("latitude").getValue(Double.class);
                    Double lon = ds.child("longitude").getValue(Double.class);
                    String stopId = ds.getKey();
                    // ID único de la parada (necesario para borrar)
                    if (lat != null && lon != null) {
                        LatLng pos = new LatLng(lat, lon);
                        MarkerOptions options = new MarkerOptions().position(pos).title(name);
                        // Intentamos ponerle el icono personalizado
                        try {
                            options.icon(resizeMapIcons(R.drawable.parada_icon, 100, 100));
                        } catch (Exception e) {}
                        Marker m = mMap.addMarker(options);
                        // TRUCO: Guardamos toda la info de la parada DENTRO del marcador
                        // para poder recuperarla al hacer clic en él.
                        HashMap<String, String> data = new HashMap<>();
                        data.put("id", stopId);
                        data.put("name", name);
                        data.put("buses", buses);
                        data.put("route", nextDir);
                        m.setTag(data);
                    }
                }
            }
            @Override
            public void onCancelled(@NonNull DatabaseError error) {}
        });
    }
    // --- FUNCIÓN PARA SEGUIR LA UBICACIÓN DEL CHOFER ---
    private void trackDriverLocation() {
        busLocationRef.addValueEventListener(new ValueEventListener() {
            @Override
            public void onDataChange(@NonNull DataSnapshot snapshot) {
                if (snapshot.exists()) {
                    Double lat = snapshot.child("latitude").getValue(Double.class);
                    Double lon = snapshot.child("longitude").getValue(Double.class);
                    if (lat != null && lon != null) {
                        LatLng busLoc = new LatLng(lat, lon);
                        // Movemos la cámara suavemente hacia el bus
                        mMap.animateCamera(CameraUpdateFactory.newLatLngZoom(busLoc, 15));
                        // Opcional: Dibujamos el bus en el mapa
                        try {
                            mMap.addMarker(new MarkerOptions().position(busLoc).title("Ubicación del Bus " + targetBusNum).icon(resizeMapIcons(R.drawable.autobus_icon, 120, 120)));
                        } catch (Exception e) {}
                    }
                }
            }
            @Override
            public void onCancelled(@NonNull DatabaseError error) {}
        });
    }
    // --- MUESTRA UN CUADRO DE DIÁLOGO AL TOCAR UNA PARADA ---
    private void showStopOptionsDialog(HashMap<String, String> info, Marker marker) {
        AlertDialog.Builder builder = new AlertDialog.Builder(this);
        builder.setTitle("Parada: " + info.get("name")); // Título
        // Mostramos detalles
        String msg = "Rutas: " + info.get("buses") + "\n" + "Destino: " + info.get("route");
        builder.setMessage(msg);
        builder.setPositiveButton("Cerrar", null);
        // Botón peligroso para borrar
        builder.setNegativeButton("ELIMINAR PARADA", new DialogInterface.OnClickListener() {
            @Override
            public void onClick(DialogInterface dialog, int which) {
                showDeleteConfirmation(info.get("id"), marker); // Pedimos confirmación doble
            }
        });
        builder.show();
    }
    // --- CONFIRMACIÓN FINAL DE BORRADO ---
    private void showDeleteConfirmation(String stopId, Marker marker) {
        new AlertDialog.Builder(this).setTitle("¿Estás seguro?").setMessage("Esta parada se eliminará permanentemente del mapa de todos los usuarios.").setPositiveButton("SÍ, ELIMINAR", new DialogInterface.OnClickListener() {
            @Override
            public void onClick(DialogInterface dialog, int which) {
                // Acción real: Borrar de la base de datos
                stopsRef.child(stopId).removeValue();
                marker.remove(); // Quitar del mapa visualmente
                Toast.makeText(AdminAddStopActivity.this, "Parada eliminada", Toast.LENGTH_SHORT).show();
            }
        }).setNegativeButton("Cancelar", null).show();
    }
    // --- LÓGICA DE GUARDADO EN FIREBASE ---
    private void saveStopToFirebase() {
        // Obtenemos textos y quitamos espacios en blanco
        String name = etName.getText().toString().trim();
        String buses = etBuses.getText().toString().trim();
        String route = etNextRoute.getText().toString().trim();
        // Validaciones simples
        if (selectedLocation == null) {
            Toast.makeText(this, "Toca el mapa para marcar la ubicación", Toast.LENGTH_SHORT).show();
            return;
        }
        if (name.isEmpty() || buses.isEmpty()) {
            Toast.makeText(this, "Llena los campos obligatorios", Toast.LENGTH_SHORT).show();
            return;
        }
        // Creamos una nueva llave única en Firebase (ej: "-Mz8s9d8s...")
        String stopId = stopsRef.push().getKey();
        // Empaquetamos los datos en un mapa (Diccionario)
        Map<String, Object> stopData = new HashMap<>();
        stopData.put("name", name);
        stopData.put("buses", buses);
        stopData.put("nextDirection", route);
        stopData.put("assignedToBus", targetBusNum);
        stopData.put("latitude", selectedLocation.latitude);
        stopData.put("longitude", selectedLocation.longitude);
        // Enviamos a la base de datos
        if (stopId != null) {
            stopsRef.child(stopId).setValue(stopData).addOnCompleteListener(task -> {
                if (task.isSuccessful()) {
                    Toast.makeText(AdminAddStopActivity.this, "¡Parada Guardada!", Toast.LENGTH_SHORT).show();
                    // Limpiamos formulario tras éxito
                    etName.setText("");
                    etNextRoute.setText("");
                    selectedLocation = null;
                    if (tempMarker != null) tempMarker.remove();
                }
            });
        }
    }
    // --- UTILIDAD: REDIMENSIONAR IMÁGENES (ICONOS) ---
    public BitmapDescriptor resizeMapIcons(int iconId, int width, int height) {
        Bitmap imageBitmap = BitmapFactory.decodeResource(getResources(), iconId);
        Bitmap resizedBitmap = Bitmap.createScaledBitmap(imageBitmap, width, height, false);
        return BitmapDescriptorFactory.fromBitmap(resizedBitmap);
    }
}
```

### Código Fuente XML:

```XML

<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:background="#E6EE9C">
    <fragment
        android:id="@+id/map"
        android:name="com.google.android.gms.maps.SupportMapFragment"
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:layout_weight="1" />
    <ScrollView
        android:layout_width="match_parent"
        android:layout_height="wrap_content">
        <LinearLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:padding="20dp"
            android:orientation="vertical">
            <TextView
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:text="Toca el mapa para marcar la parada"
                android:textStyle="bold"
                android:gravity="center"
                android:layout_marginBottom="10dp"/>
            <EditText
                android:id="@+id/etStopName"
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:hint="Nombre de la Parada" />
            <EditText
                android:id="@+id/etBuses"
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:hint="Rutas que pasan" />
            <EditText
                android:id="@+id/etNextRoute"
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:hint="Siguiente Dirección" />
            <Button
                android:id="@+id/btnSaveStop"
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:text="GUARDAR PARADA"
                android:backgroundTint="#000000"
                android:textColor="#FFFFFF"
                android:layout_marginTop="20dp"/>
        </LinearLayout>
    </ScrollView>
</LinearLayout>
```

## Capítulo 7: Módulo de Conductor
Operación en Ruta.

**7.1 Login de Conductor**
**Lógica:** `DriverLogin.java`
**Diseño:** `activity_driverlogin.xml`
* **Función:** Valida que el conductor esté asignado a un bus existente.
* **Importancia:** Seguridad operativa.

### Código Fuente Java:

```Java

package com.example.bustracker1;
import androidx.annotation.NonNull;
import androidx.appcompat.app.AppCompatActivity;
import android.content.Intent;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.Toast;
import com.google.android.gms.tasks.OnCompleteListener;
import com.google.android.gms.tasks.Task;
import com.google.firebase.auth.AuthResult;
import com.google.firebase.auth.FirebaseAuth;
import com.google.firebase.database.DataSnapshot;
import com.google.firebase.database.DatabaseError;
import com.google.firebase.database.DatabaseReference;
import com.google.firebase.database.FirebaseDatabase;
import com.google.firebase.database.ValueEventListener;
import bustracker1.R;
public class DriverLogin extends AppCompatActivity {
    // Variables para autenticación y base de datos
    private FirebaseAuth mAuth;
    private EditText emailet, pswdet, busnoet;
    Button loginbtn;
    FirebaseDatabase database = FirebaseDatabase.getInstance();
    DatabaseReference myRef = database.getReference("Bus no");
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_driverlogin);
        // Vincular elementos de la interfaz
        pswdet = (EditText) findViewById(R.id.etpassdriver);
        emailet = (EditText) findViewById(R.id.etemaildriver);
        loginbtn = (Button) findViewById(R.id.btnlogindriver);
        // Acción del botón Login
        loginbtn.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                login();
            }
        });
    }
    private void login() {
        String emailtxt = emailet.getText().toString();
        String pswdtxt = pswdet.getText().toString();
        // --- VALIDACIONES DE CAMPOS VACÍOS ---
        if (emailtxt.isEmpty()) {
            Toast.makeText(DriverLogin.this, "Por favor ingresa el correo", Toast.LENGTH_SHORT).show();
        } else if (pswdtxt.isEmpty()) {
            Toast.makeText(DriverLogin.this, "Por favor ingresa la contraseña", Toast.LENGTH_SHORT).show();
        } else {
            // --- INICIAR SESIÓN CON FIREBASE AUTH ---
            mAuth = FirebaseAuth.getInstance();
            mAuth.signInWithEmailAndPassword(emailtxt, pswdtxt).addOnCompleteListener(this, new OnCompleteListener<AuthResult>() {
                @Override
                public void onComplete(@NonNull Task<AuthResult> task) {
                    if (task.isSuccessful()) {
                        // Si la contraseña es correcta, verificamos si el usuario está en la lista de Buses
                        String emailtxt = mAuth.getCurrentUser().getEmail().toString();
                        myRef.addListenerForSingleValueEvent(new ValueEventListener() {
                            @Override
                            public void onDataChange(@NonNull DataSnapshot snapshot) {
                                // Recorremos los buses para buscar el email del conductor
                                for (DataSnapshot childsnapshot: snapshot.getChildren()) {
                                    if (childsnapshot.child("email").getValue().toString().equals(emailtxt)) {
                                        // Login exitoso: vamos a la pantalla del conductor
                                        Toast.makeText(DriverLogin.this, "Inicio de sesión exitoso", Toast.LENGTH_SHORT).show();
                                        Intent intent = new Intent(DriverLogin.this, driverpage.class);
                                        startActivity(intent);
                                    } else {
                                        // El usuario no coincide con este bus específico
                                        // Nota: Esto podría salir varias veces si hay muchos buses, es normal en este bucle
                                        Toast.makeText(DriverLogin.this, "Usuario incorrecto.", Toast.LENGTH_SHORT).show();
                                    }
                                }
                            }
                            @Override
                            public void onCancelled(@NonNull DatabaseError error) {}
                        });
                    } else {
                        // Error de autenticación (contraseña mal o usuario no existe)
                        Toast.makeText(DriverLogin.this, "Error al iniciar sesión.", Toast.LENGTH_SHORT).show();
                    }
                }
            });
        }
    }
}
```

### Código Fuente XML:

```XML

<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="#263238"
    tools:context=".driverlogin">
    <androidx.cardview.widget.CardView
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginHorizontal="30dp"
        app:cardCornerRadius="20dp"
        app:cardElevation="10dp"
        app:cardBackgroundColor="@android:color/white"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent">
        <androidx.constraintlayout.widget.ConstraintLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:padding="30dp">
            <ImageView
                android:id="@+id/ivLogo"
                android:layout_width="80dp"
                android:layout_height="80dp"
                android:src="@drawable/autobus_icon"
                app:layout_constraintEnd_toEndOf="parent"
                app:layout_constraintStart_toStartOf="parent"
                app:layout_constraintTop_toTopOf="parent" />
            <TextView
                android:id="@+id/drivertitle"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:layout_marginTop="20dp"
                android:text="Bienvenido Conductor"
                android:textColor="#263238"
                android:textSize="24sp"
                android:textStyle="bold"
                app:layout_constraintEnd_toEndOf="parent"
                app:layout_constraintStart_toStartOf="parent"
                app:layout_constraintTop_toBottomOf="@+id/ivLogo" />
            <TextView
                android:id="@+id/tvSubtitle"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:layout_marginTop="8dp"
                android:text="Inicia sesión para comenzar tu ruta"
                android:textColor="#757575"
                android:textSize="16sp"
                app:layout_constraintEnd_toEndOf="parent"
                app:layout_constraintStart_toStartOf="parent"
                app:layout_constraintTop_toBottomOf="@+id/drivertitle" />
            <com.google.android.material.textfield.TextInputLayout
                android:id="@+id/tilEmail"
                style="@style/Widget.MaterialComponents.TextInputLayout.OutlinedBox"
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:layout_marginTop="40dp"
                android:hint="Correo Electrónico"
                app:boxStrokeColor="#263238"
                app:hintTextColor="#263238"
                android:textColorHint="#757575"
                app:boxBackgroundColor="#F5F5F5"
                app:startIconDrawable="@android:drawable/ic_dialog_email"
                app:startIconTint="#546E7A"
                app:layout_constraintTop_toBottomOf="@+id/tvSubtitle">
                <com.google.android.material.textfield.TextInputEditText
                    android:id="@+id/etemaildriver"
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:inputType="textEmailAddress"
                    android:textColor="#000000" />
            </com.google.android.material.textfield.TextInputLayout>
            <com.google.android.material.textfield.TextInputLayout
                android:id="@+id/tilPassword"
                style="@style/Widget.MaterialComponents.TextInputLayout.OutlinedBox"
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:layout_marginTop="20dp"
                android:hint="Contraseña"
                app:boxStrokeColor="#263238"
                app:hintTextColor="#263238"
                android:textColorHint="#757575"
                app:boxBackgroundColor="#F5F5F5"
                app:endIconMode="password_toggle"
                app:endIconTint="#546E7A"
                app:startIconDrawable="@android:drawable/ic_lock_idle_lock"
                app:startIconTint="#546E7A"
                app:layout_constraintTop_toBottomOf="@+id/tilEmail">
                <com.google.android.material.textfield.TextInputEditText
                    android:id="@+id/etpassdriver"
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:inputType="textPassword"
                    android:textColor="#000000" />
            </com.google.android.material.textfield.TextInputLayout>
            <com.google.android.material.button.MaterialButton
                android:id="@+id/btnlogindriver"
                android:layout_width="match_parent"
                android:layout_height="60dp"
                android:layout_marginTop="40dp"
                android:text="INICIAR SESIÓN"
                android:textSize="18sp"
                android:textStyle="bold"
                android:textColor="#263238"
                app:backgroundTint="#FFC107"
                app:cornerRadius="30dp"
                app:layout_constraintEnd_toEndOf="parent"
                app:layout_constraintStart_toStartOf="parent"
                app:layout_constraintTop_toBottomOf="@+id/tilPassword" />
        </androidx.constraintlayout.widget.ConstraintLayout>
    </androidx.cardview.widget.CardView>
</androidx.constraintlayout.widget.ConstraintLayout>
```

**7.2 Panel del Conductor**
**Lógica:** `driverpage.java`
**Diseño:** `activity_driverpage.xml`
* **Función:** Interfaz simple para iniciar viaje o enviar reportes.
* **Importancia:** Usabilidad para el chofer.

### Código Fuente Java:

```Java

package com.example.bustracker1;
import androidx.appcompat.app.AppCompatActivity;
import androidx.cardview.widget.CardView; // Importante para las tarjetas
import android.content.Intent;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.Toast;
import com.google.firebase.auth.FirebaseAuth;
import bustracker1.R;
public class driverpage extends AppCompatActivity {
    CardView cardStartTrip, cardSendReport;
    Button btnSignOut;
    FirebaseAuth mAuth;
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(bustracker1.R.layout.activity_driverpage);
        mAuth = FirebaseAuth.getInstance();
        // Conectar con el XML
        cardStartTrip = findViewById(R.id.cardStartTrip);
        cardSendReport = findViewById(R.id.cardSendReport);
        btnSignOut = findViewById(R.id.btnSignOutDriver);
        // 1. BOTÓN INICIAR VIAJE -> Abre el mapa GPS
        cardStartTrip.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                Intent intent = new Intent(driverpage.this, DriverLocation.class);
                startActivity(intent);
            }
        });
        // 2. BOTÓN ENVIAR REPORTE -> Abre la pantalla de reportes (DriverReportActivity)
        cardSendReport.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                // Aquí abrimos la pantalla que creaste para llenar el reporte
                Intent intent = new Intent(driverpage.this, DriverReportActivity.class);
                startActivity(intent);
            }
        });
        // 3. BOTÓN CERRAR SESIÓN -> Sale de la cuenta
        btnSignOut.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                mAuth.signOut();
                Intent intent = new Intent(driverpage.this, login.class); // Vuelve al login principal
                // Limpiamos el historial para que no pueda volver atrás con el botón 'atrás'
                intent.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK | Intent.FLAG_ACTIVITY_CLEAR_TASK);
                startActivity(intent);
                finish();
                Toast.makeText(driverpage.this, "Sesión cerrada correctamente", Toast.LENGTH_SHORT).show();
            }
        });
    }
}
```

### Código Fuente XML:

```XML

<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:background="#F5F5F5"
    android:padding="20dp">
    <TextView
        android:id="@+id/tvDriverWelcome"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Panel de Conductor"
        android:textSize="28sp"
        android:textStyle="bold"
        android:textColor="#333333"
        android:layout_marginTop="30dp"
        android:layout_marginBottom="10dp"/>
    <TextView
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Selecciona una acción para comenzar"
        android:textSize="16sp"
        android:textColor="#757575"
        android:layout_marginBottom="40dp"/>
    <androidx.cardview.widget.CardView
        android:id="@+id/cardStartTrip"
        android:layout_width="match_parent"
        android:layout_height="130dp"
        android:layout_marginBottom="25dp"
        app:cardCornerRadius="15dp"
        app:cardElevation="6dp"
        app:cardBackgroundColor="#FFFFFF">
        <LinearLayout
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            android:gravity="center_vertical"
            android:padding="20dp"
            android:orientation="horizontal">
            <ImageView
                android:layout_width="70dp"
                android:layout_height="70dp"
                android:src="@drawable/autobus_icon"
                android:layout_marginRight="20dp"/>
            <LinearLayout
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:orientation="vertical">
                <TextView
                    android:layout_width="wrap_content"
                    android:layout_height="wrap_content"
                    android:text="Iniciar Viaje"
                    android:textSize="22sp"
                    android:textStyle="bold"
                    android:textColor="#2E7D32"/>
                <TextView
                    android:layout_width="wrap_content"
                    android:layout_height="wrap_content"
                    android:text="Compartir ubicación GPS"
                    android:textColor="#757575"/>
            </LinearLayout>
        </LinearLayout>
    </androidx.cardview.widget.CardView>
    <androidx.cardview.widget.CardView
        android:id="@+id/cardSendReport"
        android:layout_width="match_parent"
        android:layout_height="130dp"
        android:layout_marginBottom="50dp"
        app:cardCornerRadius="15dp"
        app:cardElevation="6dp"
        app:cardBackgroundColor="#FFFFFF">
        <LinearLayout
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            android:gravity="center_vertical"
            android:padding="20dp"
            android:orientation="horizontal">
            <ImageView
                android:layout_width="70dp"
                android:layout_height="70dp"
                android:src="@android:drawable/ic_dialog_alert"
                app:tint="#FF9800"
                android:layout_marginRight="20dp"/>
            <LinearLayout
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:orientation="vertical">
                <TextView
                    android:layout_width="wrap_content"
                    android:layout_height="wrap_content"
                    android:text="Enviar Reporte"
                    android:textSize="22sp"
                    android:textStyle="bold"
                    android:textColor="#EF6C00"/>
                <TextView
                    android:layout_width="wrap_content"
                    android:layout_height="wrap_content"
                    android:text="Notificar falla o retraso"
                    android:textColor="#757575"/>
            </LinearLayout>
        </LinearLayout>
    </androidx.cardview.widget.CardView>
    <Button
        android:id="@+id/btnSignOutDriver"
        android:layout_width="match_parent"
        android:layout_height="60dp"
        android:text="Cerrar Sesión"
        android:textSize="16sp"
        android:textStyle="bold"
        android:backgroundTint="#D32F2F"
        android:textColor="#FFFFFF"/>
</LinearLayout>
```

**7.3 Ubicación GPS (Rastreo)**
**Lógica:** `DriverLocation.java`
**Diseño:** `activity_driverlocation.xml`
* **Función:** Captura y sube la ubicación en tiempo real. Calcula cercanía a paradas.
* **Importancia:** Núcleo funcional del rastreo.

### Código Fuente Java:

```Java

package com.example.bustracker1;
import androidx.annotation.NonNull;
import androidx.core.app.ActivityCompat;
import androidx.fragment.app.FragmentActivity;
import android.Manifest;
import android.content.pm.PackageManager;
import android.graphics.Bitmap;
import android.graphics.BitmapFactory;
import android.graphics.Color;
import android.location.Location;
import android.location.LocationListener;
import android.location.LocationManager;
import android.os.Bundle;
import android.widget.TextView;
import com.google.android.gms.maps.CameraUpdateFactory;
import com.google.android.gms.maps.GoogleMap;
import com.google.android.gms.maps.OnMapReadyCallback;
import com.google.android.gms.maps.SupportMapFragment;
import com.google.android.gms.maps.model.BitmapDescriptor;
import com.google.android.gms.maps.model.BitmapDescriptorFactory;
import com.google.android.gms.maps.model.LatLng;
import com.google.android.gms.maps.model.Marker;
import com.google.android.gms.maps.model.MarkerOptions;
import com.google.android.gms.maps.model.Polyline;
import com.google.android.gms.maps.model.PolylineOptions;
import com.google.firebase.auth.FirebaseAuth;
import com.google.firebase.database.DataSnapshot;
import com.google.firebase.database.DatabaseError;
import com.google.firebase.database.DatabaseReference;
import com.google.firebase.database.FirebaseDatabase;
import com.google.firebase.database.ValueEventListener;
import java.util.ArrayList;
import bustracker1.R;
public class DriverLocation extends FragmentActivity implements LocationListener, OnMapReadyCallback {
    private GoogleMap mMap;
    LocationManager locationManager;
    // Configuración del GPS: Actualizar cada 3 segundos o 5 metros
    private static final int GPS_TIME_INTERVAL = 3000;
    private static final int GPS_DISTANCE = 5;
    // Firebase
    FirebaseAuth mAuth;
    FirebaseDatabase database = FirebaseDatabase.getInstance();
    DatabaseReference myRef = database.getReference();
    DatabaseReference stopsRef = database.getReference("BusStops");
    String busNumberGuardado = "";
    // Aquí guardaremos qué bus maneja este chofer (ej: "10")
    // UI y Elementos del Mapa
    TextView tvNextStop, tvETA;
    ArrayList<Marker> stopMarkers = new ArrayList<>(); // Lista de paradas en el mapa
    Polyline routeLine;
    // La línea azul de la ruta
    Marker myBusMarker;
    // El icono del autobús
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_driverlocation);
        tvNextStop = findViewById(R.id.tvNextStop);
        tvETA = findViewById(R.id.tvETA);
        // Inicializar Mapa
        SupportMapFragment mapFragment = (SupportMapFragment) getSupportFragmentManager().findFragmentById(R.id.map);
        if (mapFragment != null) {
            mapFragment.getMapAsync(this);
        }
        // 1. OBTENER EL NÚMERO DE BUS ASIGNADO
        mAuth = FirebaseAuth.getInstance();
        if (mAuth.getCurrentUser() != null) {
            String uid = mAuth.getCurrentUser().getUid();
            // Buscamos en "Drivers" usando el ID del usuario para saber qué bus tiene asignado
            myRef.child("Drivers").child(uid).addListenerForSingleValueEvent(new ValueEventListener() {
                @Override
                public void onDataChange(@NonNull DataSnapshot snapshot) {
                    if (snapshot.exists() && snapshot.getValue() != null) {
                        busNumberGuardado = snapshot.getValue().toString();
                    }
                }
                @Override
                public void onCancelled(@NonNull DatabaseError error) {}
            });
        }
        // Iniciar el servicio de ubicación del teléfono
        startLocationUpdates();
    }
    @Override
    public void onMapReady(GoogleMap googleMap) {
        mMap = googleMap;
        // Nota: Se ha eliminado el estilo oscuro, ahora usa el mapa estándar por defecto.
        loadStopsOnMap();
        // Cargar los iconos de paradas
    }
    private void startLocationUpdates() {
        locationManager = (LocationManager) getSystemService(LOCATION_SERVICE);
        // Verificamos permisos antes de activar el GPS
        if (ActivityCompat.checkSelfPermission(this, Manifest.permission.ACCESS_FINE_LOCATION) == PackageManager.PERMISSION_GRANTED) {
            locationManager.requestLocationUpdates(LocationManager.GPS_PROVIDER, GPS_TIME_INTERVAL, GPS_DISTANCE, this);
        }
    }
    // --- ESTA ES LA FUNCIÓN PRINCIPAL QUE SE EJECUTA AL MOVERSE ---
    @Override
    public void onLocationChanged(@NonNull Location location) {
        // A. GUARDAR EN FIREBASE: Subimos la nueva latitud/longitud a la nube
        if (!busNumberGuardado.isEmpty()) {
            latlon ll = new latlon(location.getLatitude(), location.getLongitude());
            myRef.child("Bus no").child(busNumberGuardado).child("Location").setValue(ll);
        }
        if (mMap != null) {
            LatLng myPos = new LatLng(location.getLatitude(), location.getLongitude());
            // B. MOVER CÁMARA: El mapa sigue al chofer
            mMap.animateCamera(CameraUpdateFactory.newLatLngZoom(myPos, 16));
            // C. DIBUJAR AUTOBÚS: Actualizamos la posición del icono
            if (myBusMarker == null) {
                MarkerOptions options = new MarkerOptions().position(myPos).title("Yo");
                try {
                    // Redimensionamos el icono a 120x120 para que se vea bien
                    options.icon(resizeMapIcons(R.drawable.autobus_icon, 120, 120));
                } catch (Exception e) {}
                myBusMarker = mMap.addMarker(options);
            } else {
                myBusMarker.setPosition(myPos);
                // Si ya existe, solo lo movemos
            }
            // D. CALCULAR RUTA: Vemos cuál es la parada más cercana
            calculateRouteToClosestStop(location);
        }
    }
    // --- CARGAR PARADAS DESDE FIREBASE ---
    private void loadStopsOnMap() {
        stopsRef.addListenerForSingleValueEvent(new ValueEventListener() {
            @Override
            public void onDataChange(@NonNull DataSnapshot snapshot) {
                for (DataSnapshot ds: snapshot.getChildren()) {
                    Double lat = ds.child("latitude").getValue(Double.class);
                    Double lon = ds.child("longitude").getValue(Double.class);
                    String name = ds.child("name").getValue(String.class);
                    if (lat != null && lon != null) {
                        LatLng pos = new LatLng(lat, lon);
                        MarkerOptions options = new MarkerOptions().position(pos).title(name);
                        try {
                            // Icono de parada más pequeño (80x80)
                            options.icon(resizeMapIcons(R.drawable.parada_icon, 80, 80));
                        } catch (Exception e) {
                            options.icon(BitmapDescriptorFactory.defaultMarker(BitmapDescriptorFactory.HUE_AZURE));
                        }
                        Marker m = mMap.addMarker(options);
                        stopMarkers.add(m); // Guardamos en la lista para usarla en los cálculos
                    }
                }
            }
            @Override
            public void onCancelled(@NonNull DatabaseError error) {}
        });
    }
    // --- LÓGICA DE RUTA Y TIEMPO ESTIMADO (ETA) ---
    private void calculateRouteToClosestStop(Location myLocation) {
        if (stopMarkers.isEmpty()) return;
        Marker closestStop = null;
        float minDistance = Float.MAX_VALUE;
        // Iteramos todas las paradas para encontrar la más cercana en línea recta
        for (Marker stop: stopMarkers) {
            float[] results = new float[1];
            Location.distanceBetween(myLocation.getLatitude(), myLocation.getLongitude(), stop.getPosition().latitude, stop.getPosition().longitude, results);
            if (results[0] < minDistance) {
                minDistance = results[0];
                closestStop = stop;
            }
        }
        // Si encontramos una parada cercana, actualizamos la pantalla
        if (closestStop != null) {
            tvNextStop.setText("Destino: " + closestStop.getTitle());
            // Estimación simple: Distancia / Velocidad promedio (aprox 30km/h o 8.3 m/s)
            int timeInSeconds = (int)(minDistance / 8.3);
            int minutes = timeInSeconds / 60;
            if (minutes < 1) tvETA.setText("Menos de 1 min");
            else tvETA.setText(minutes + " min aprox (" + (int) minDistance + "m)");
            // Dibujamos la línea azul en el mapa
            if (routeLine != null) routeLine.remove();
            PolylineOptions lineOptions = new PolylineOptions().add(new LatLng(myLocation.getLatitude(), myLocation.getLongitude())).add(closestStop.getPosition()).width(12).color(Color.BLUE).geodesic(true);
            routeLine = mMap.addPolyline(lineOptions);
        }
    }
    // --- UTILIDAD: REDIMENSIONAR IMÁGENES PARA EL MAPA ---
    public BitmapDescriptor resizeMapIcons(int iconId, int width, int height) {
        Bitmap imageBitmap = BitmapFactory.decodeResource(getResources(), iconId);
        Bitmap resizedBitmap = Bitmap.createScaledBitmap(imageBitmap, width, height, false);
        return BitmapDescriptorFactory.fromBitmap(resizedBitmap);
    }
    // Métodos obligatorios de LocationListener (vacíos si no se usan)
    @Override public void onStatusChanged(String provider, int status, Bundle extras) {}
    @Override public void onProviderEnabled(@NonNull String provider) {}
    @Override public void onProviderDisabled(@NonNull String provider) {}
}
```

### Código Fuente XML:

```XML

<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent">
    <fragment
        android:id="@+id/map"
        android:name="com.google.android.gms.maps.SupportMapFragment"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />
    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_alignParentBottom="true"
        android:background="#FFFFFF"
        android:padding="20dp"
        android:orientation="vertical"
        android:elevation="10dp">
        <TextView
            android:id="@+id/tvNextStop"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Buscando siguiente parada..."
            android:textSize="20sp"
            android:textStyle="bold"
            android:textColor="#000000"/>
        <LinearLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:orientation="horizontal"
            android:layout_marginTop="5dp">
            <TextView
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="Tiempo estimado: "
                android:textSize="16sp"
                android:textColor="#555555"/>
            <TextView
                android:id="@+id/tvETA"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="-- min"
                android:textSize="16sp"
                android:textStyle="bold"
                android:textColor="#D32F2F"/>
        </LinearLayout>
    </LinearLayout>
</RelativeLayout>
```

**7.4 Enviar Reporte**
**Lógica:** `DriverReportActivity.java`
**Diseño:** `activity_driver_report.xml`
* **Función:** Envía alertas de incidencias a la base de datos.
* **Importancia:** Comunicación de emergencias.

### Código Fuente Java:

```Java

package com.example.bustracker1;
import android.os.Bundle;
import android.view.View;
import android.widget.ArrayAdapter;
import android.widget.Button;
import android.widget.EditText;
import android.widget.Spinner;
import android.widget.Toast;
import androidx.appcompat.app.AppCompatActivity;
import com.google.firebase.database.DatabaseReference;
import com.google.firebase.database.FirebaseDatabase;
import java.text.SimpleDateFormat;
import java.util.Date;
import java.util.HashMap;
import java.util.Locale;
import bustracker1.R;
public class DriverReportActivity extends AppCompatActivity {
    // Variables de interfaz
    Spinner spinner;
    EditText etMessage;
    Button btnSend;
    DatabaseReference alertsRef;
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_driver_report);
        // Referencia a la carpeta "Alerts" en Firebase
        alertsRef = FirebaseDatabase.getInstance().getReference("Alerts");
        spinner = findViewById(R.id.spinnerIssueType);
        etMessage = findViewById(R.id.etReportMessage);
        btnSend = findViewById(bustracker1.R.id.btnSendReport);
        // --- CONFIGURAR EL MENÚ DESPLEGABLE (SPINNER) ---
        // Lista de opciones que verá el conductor
        String[] options = {
            "Falla Mecánica",
            "No Circula Hoy",
            "Retraso por Tráfico",
            "Suspensión de Servicio",
            "Aviso General"
        };
        // Adaptador para mostrar las opciones en el diseño de Android
        ArrayAdapter<String> adapter = new ArrayAdapter<>(this, android.R.layout.simple_spinner_dropdown_item, options);
        spinner.setAdapter(adapter);
        btnSend.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                sendNotification();
            }
        });
    }
    // --- FUNCIÓN PARA SUBIR LA ALERTA ---
    private void sendNotification() {
        String type = spinner.getSelectedItem().toString();
        // Tipo de problema
        String details = etMessage.getText().toString();
        // Mensaje escrito
        // Validar que no esté vacío
        if (details.isEmpty()) {
            Toast.makeText(this, "Escribe un detalle breve", Toast.LENGTH_SHORT).show();
            return;
        }
        // Generar una llave única (ID) para esta alerta
        String alertId = alertsRef.push().getKey();
        // Obtener la hora actual del teléfono
        String time = new SimpleDateFormat("HH:mm", Locale.getDefault()).format(new Date());
        // Empaquetar los datos
        HashMap<String, String> alertMap = new HashMap<>();
        alertMap.put("title", type);
        alertMap.put("message", details);
        alertMap.put("time", time);
        alertMap.put("driver", "Conductor");
        // Guardar en Firebase
        alertsRef.child(alertId).setValue(alertMap).addOnCompleteListener(task -> {
            if (task.isSuccessful()) {
                Toast.makeText(DriverReportActivity.this, "¡Notificación enviada a todos!", Toast.LENGTH_LONG).show();
                finish(); // Cierra la pantalla y vuelve atrás
            }
        });
    }
}
```
