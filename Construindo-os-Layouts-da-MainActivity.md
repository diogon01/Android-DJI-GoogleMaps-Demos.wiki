### 1. Trabalhando no MApplication, DJIDemoApplication e ConnectionActivity
Por favor, verifique o tutorial [Criando um aplicativo de câmera](https://developer.dji.com/mobile-sdk/documentation/android-tutorials/index.html#1-creating-mapplication-class) e o [projeto](https://github.com/DJI-Mobile-SDK-Tutorials/Android-GSDemo-Gaode-Map) de amostra deste tutorial para as implementações detalhadas de MApplication e DJIDemoApplication.

Para melhorar a experiência do usuário, é melhor criar uma atividade para mostrar o status da conexão entre o Produto DJI e o SDK. Uma vez conectado, o usuário pode pressionar o botão OPEN para entrar na MainActivity. Você também pode verificar o tutorial [Criando uma aplicação da câmera](https://developer.dji.com/mobile-sdk/documentation/android-tutorials/GSDemo-Google-Map.html) para aprender a implementar a Classe e o layout `ConnectionActivity `neste projeto.
### 2. Implementando o layout MainActivity
Abra o arquivo de layout [activity_main.xml](https://github.com/diogon01/Android-DJI-GoogleMaps-Demos/blob/master/app/src/main/res/layout/activity_main.xml) e substitua o código pelo seguinte:
```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="#FFFFFF"
    android:orientation="vertical"
    tools:context=".MainActivity">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="horizontal">

        <TextView
            android:id="@+id/ConnectStatusTextView"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:gravity="center"
            android:text="GSDemo"
            android:textColor="#000000"
            android:textSize="21sp" />
    </LinearLayout>

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="horizontal">

        <Button
            android:id="@+id/locate"
            style="?android:attr/buttonBarStyle"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_weight="1"
            android:text="Locate" />

        <Button
            android:id="@+id/add"
            style="?android:attr/buttonBarStyle"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_weight="1"
            android:text="Add" />

        <Button
            android:id="@+id/clear"
            style="?android:attr/buttonBarStyle"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_weight="1"
            android:text="Clear" />
    </LinearLayout>

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="horizontal">

        <Button
            android:id="@+id/config"
            style="?android:attr/buttonBarStyle"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_weight="0.9"
            android:text="Config" />

        <Button
            android:id="@+id/upload"
            style="?android:attr/buttonBarStyle"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_weight="0.9"
            android:text="Upload" />

        <Button
            android:id="@+id/start"
            style="?android:attr/buttonBarStyle"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_weight="1"
            android:text="Start" />

        <Button
            android:id="@+id/stop"
            style="?android:attr/buttonBarStyle"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_weight="1"
            android:text="Stop" />
    </LinearLayout>

    <fragment
        android:id="@+id/map"
        class="com.google.android.gms.maps.SupportMapFragment"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />

</LinearLayout>
```
No arquivo [activity_main.xml](https://github.com/diogon01/Android-DJI-GoogleMaps-Demos/blob/master/app/src/main/res/layout/activity_main.xml), implementamos as seguintes interfaces:
1. Crie um LinearLayout para mostrar um TextView com o título "GSDemo" e coloque-o no topo.
2. Crie duas linhas de Botões: "LOCATE", "ADD", "CLEAR", "CONFIG", "UPLOAD", "START" e "STOP", coloque-os horizontalmente.
3. Por fim, criamos um fragmento de visualização de mapa e o colocamos na parte inferior.

Em seguida, copie os arquivos de imagem "aircraft.png" e "ic_launcher.png" deste projeto de amostra do Github para as pastas drawable dentro da pasta res.

Além disso, abra o arquivo AndroidManifest.xml e atualize o elemento de atividade ".MainActivity" com vários atributos, conforme mostrado abaixo:
```xml
<activity
            android:name=".MainActivity"
            android:configChanges="orientation|screenSize"
            android:label="@string/title_activity_mainactivity"
            android:screenOrientation="landscape"
            android:theme="@android:style/Theme.NoTitleBar.Fullscreen" >
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
</activity>
```
Além disso, abra o arquivo [strings.xml](https://github.com/diogon01/Android-DJI-GoogleMaps-Demos/blob/master/app/src/main/res/values/strings.xml) na pasta values e adicione o seguinte conteúdo de string:
```xml
<resources>
    <string name="app_name">DRONE42</string>
    <string name="title_activity_demo">GSDemoActivity</string>
    <string name="google_app_id">Google_App_ID_String</string>
    <string name="btn_save">Save</string>
    <string name="btn_locate">Locate</string>
    <string name="btn_add">Add</string>
    <string name="btn_clear">Clear</string>
    <string name="btn_config">Config</string>
    <string name="btn_upload">Upload</string>
    <string name="btn_start">Start</string>
    <string name="btn_stop">Stop</string>
    <string name="main_title">Google Maps  Demo</string>
</resources>
```

![Layout do activity_main.xml](https://github.com/diogon01/Android-DJI-GoogleMaps-Demos/blob/master/wiki/images/MainLayout.JPG)

### 3. Por fim, vamos criar um novo arquivo xml chamado "dialog_waypointsetting.xml" 
Na pasta de layout clicando com o botão direito do mouse na pasta "layout" e selecionando **New-> XML-> Layout XML File**. Em seguida, substitua o código pelo mesmo arquivo no Github Sample Project, pois o conteúdo é muito, não mostramos todos aqui.

O [dialog_waypointsetting.xml](https://github.com/diogon01/Android-DJI-GoogleMaps-Demos/blob/master/app/src/main/res/layout/dialog_waypointsetting.xml) ajudará a configurar um textView para inserir "Altitude" e criar três RadioButton Groups para selecionar Speed, Action After Finished e Heading.

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout_marginLeft="10dp"
    android:layout_marginTop="10dp"
    android:layout_marginRight="10dp"
    android:layout_marginBottom="10dp"
    android:orientation="vertical">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="center_horizontal"
        android:text="@string/tilte_waypoint_configuration"></TextView>

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginLeft="10dp"
        android:layout_marginTop="10dp"
        android:layout_marginRight="10dp"
        android:layout_marginBottom="10dp"
        android:orientation="horizontal">

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="@string/label_altitude"></TextView>

        <EditText
            android:id="@+id/altitude"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:autofillHints=""
            android:inputType=""></EditText>
    </LinearLayout>

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginLeft="10dp"
        android:layout_marginTop="10dp"
        android:layout_marginRight="10dp"
        android:layout_marginBottom="10dp"
        android:orientation="vertical">

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="@string/label_speed"></TextView>

        <RadioGroup
            android:id="@+id/speed"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_gravity="center_horizontal"
            android:orientation="horizontal">

            <RadioButton
                android:id="@+id/lowSpeed"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="@string/radio_low" />

            <RadioButton
                android:id="@+id/MidSpeed"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="@string/radio_mid" />

            <RadioButton
                android:id="@+id/HighSpeed"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="@string/radio_high" />
        </RadioGroup>
    </LinearLayout>

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginLeft="10dp"
        android:layout_marginTop="10dp"
        android:layout_marginRight="10dp"
        android:layout_marginBottom="10dp"
        android:orientation="horizontal">

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="@string/label_action_after_finished"
            android:textAlignment="viewStart" />
    </LinearLayout>

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="horizontal">

        <RadioGroup
            android:id="@+id/actionAfterFinished"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_gravity="center_horizontal"
            android:orientation="horizontal">

            <RadioButton
                android:id="@+id/finishNone"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="@string/radio_none"
                android:textSize="5pt" />

            <RadioButton
                android:id="@+id/finishGoHome"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="@string/radio_gohome"
                android:textSize="5pt" />

            <RadioButton
                android:id="@+id/finishAutoLanding"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="@string/radio_autoland"
                android:textSize="5pt" />

            <RadioButton
                android:id="@+id/finishToFirst"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="@string/radio_backto_1st"
                android:textSize="5pt" />
        </RadioGroup>
    </LinearLayout>

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginLeft="10dp"
        android:layout_marginTop="10dp"
        android:layout_marginRight="10dp"
        android:layout_marginBottom="10dp"
        android:orientation="horizontal">

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="@string/label_heading" />
    </LinearLayout>

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="horizontal">

        <RadioGroup
            android:id="@+id/heading"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_gravity="center_horizontal"
            android:orientation="horizontal">

            <RadioButton
                android:id="@+id/headingNext"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="@string/radio_auto"
                android:textSize="5pt" />

            <RadioButton
                android:id="@+id/headingInitDirec"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="@string/btn_initial"
                android:textSize="5pt" />

            <RadioButton
                android:id="@+id/headingRC"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="@string/radio_rc_control"
                android:textSize="5pt" />

            <RadioButton
                android:id="@+id/headingWP"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="@string/radio_use_waypoint"
                android:textSize="5pt" />
        </RadioGroup>
    </LinearLayout>
</LinearLayout>
```

Antes, de você verificar o arquivo [dialog_waypointsetting.xml](https://github.com/diogon01/Android-DJI-GoogleMaps-Demos/blob/master/app/src/main/res/layout/dialog_waypointsetting.xml), você deve atualizar o arquivo de palavras [strings.xml](https://github.com/diogon01/Android-DJI-GoogleMaps-Demos/blob/master/app/src/main/res/values/strings.xml)
```xml
<resources>
    <string name="app_name">DRONE42</string>
    <string name="title_activity_demo">GSDemoActivity</string>
    <string name="google_app_id">Google_App_ID_String</string>
    <string name="btn_save">Save</string>
    <string name="btn_locate">Locate</string>
    <string name="btn_add">Add</string>
    <string name="btn_clear">Clear</string>
    <string name="btn_config">Config</string>
    <string name="btn_upload">Upload</string>
    <string name="btn_start">Start</string>
    <string name="btn_stop">Stop</string>
    <string name="main_title">Google Maps  Demo</string>
    <string name="tilte_waypoint_configuration">Waypoint Configuration</string>
    <string name="label_altitude">Altitude:</string>
    <string name="label_speed">Speed:</string>
    <string name="radio_none">None</string>
    <string name="radio_gohome">GoHome</string>
    <string name="radio_autoland">AutoLand</string>
    <string name="radio_backto_1st">BackTo 1st</string>
    <string name="label_heading">Heading:</string>
    <string name="radio_auto">Auto</string>
    <string name="btn_initial">Initial</string>
    <string name="radio_rc_control">RC Control</string>
    <string name="radio_use_waypoint">Use Waypoint</string>
    <string name="radio_low">Low</string>
    <string name="radio_mid">Mid</string>
    <string name="radio_high">High</string>
    <string name="label_action_after_finished">Action After Finished:</string>
</resources>
```

 No final você terá uma tela com esse layout:
![Layout Waypoint.xml](https://github.com/diogon01/Android-DJI-GoogleMaps-Demos/blob/master/wiki/images/tela-waypoint-demo.JPG)
