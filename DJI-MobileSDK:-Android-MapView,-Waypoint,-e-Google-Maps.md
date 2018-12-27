> _Se você encontrar erros ou bugs neste tutorial, informe-nos por meio de um problema do Github, uma postagem no fórum do DJI. Sinta-se à vontade para nos enviar uma solicitação de solicitação do Github e nos ajudar a corrigir qualquer problema._
> Neste tutorial, você aprenderá como implementar o recurso Mission do DJIWaypoint e se familiarizar com os usos do MissionControl.

Além disso, você também saberá como testar a API de missão do waypoint com o simulador do DJI Assistant 2. Então vamos começar!____

Você pode fazer o download do projeto de amostra final do tutorial nesta Página do [Github](https://github.com/DJI-Mobile-SDK-Tutorials/Android-GSDemo-GoogleMap).

_Observação: neste tutorial, usaremos o Phantom 4 Pro para teste, usaremos o Android Studio 3.2.1 para desenvolver o aplicativo de demonstração e usaremos a [API do Google Map](https://cloud.google.com/maps-platform/) para navegar._

## Preparação
### Configurar o ambiente de desenvolvimento do Android
Ao longo deste tutorial, usaremos o Android Studio 3.2.1, que você pode baixar aqui: [Android Studio](http://developer.android.com/sdk/index.html)
### Dji Android MobileSDK
Você pode baixar o mais recente Android SDK aqui: [DJI Mobile SDK para Android](https://github.com/dji-sdk/Mobile-SDK-Android)
### Configurar a API do Google Maps para Android
Para o mapa funcionar precisamos criar uma chave de autenticaçao no serviço do Google. A criaçao das chaves é feita no Google Developer Console, pode ser acessado na seguinte pagina: [Google Developer Console](https://console.developers.google.com)
### 1. Crie o projeto
Abra o Android Studio e selecione **File -> New -> New Project** para criar um novo projeto, chamado "GSDemo". Digite o domínio da empresa e o nome do pacote (aqui usamos "googlemap.gsdemo.agro42.com.gsdemo") que você quer e pressione Próximo. Defina a versão do SDIM do mimimum como `API 19: Android 4.4 (KitKat)` para "Telefone e Tablet" e pressione Avançar. Em seguida, selecione "Atividade Vazia" e pressione Próximo. Por último, deixe o nome da atividade como "MainActivity" e o nome do layout como "activity_main", pressione "Finish" para criar o projeto.
### 2. Adicionando o Google Play Services ao Projeto
_Você pode aprender a instalar e configurar o SDK do Google Play Services consultando o stackoverflow apresentado em: [Adicionando a versão do Google Play Services ao manifesto do seu aplicativo?](https://stackoverflow.com/questions/19879844/adding-google-play-services-version-to-your-apps-manifest)_

A API do Google Maps para Android está incluída no pacote do Google Play Services. Você pode instalar o SDK do Google Play Services usando o Gerenciador do Android SDK, conforme mostrado abaixo:
![Adicionando o Google Play ao projeto.](https://github.com/diogon01/Android-DJI-GoogleMaps-Demos/blob/master/wiki/images/google-play-service.JPG)
### 3  Adicione os pacotes de bibliotecas do DJI e Play Service:
O sistema de build do Android é baseado no Gradle. No projeto existe o arquivo chamado de [build.gralde](https://github.com/diogon01/Android-DJI-GoogleMaps-Demos/blob/master/app/build.gradle) padrão de todos os módulos e os arquivo `app/build.gradle`, para adicionar novas bibliotecas simplesmente adicionando isso ao seu arquivo de configuração  Gradle:
```gradle
dependencies {
    implementation fileTree(include: ['*.jar'], dir: 'libs')
    implementation 'com.android.support:appcompat-v7:28.0.0'
    implementation 'com.android.support.constraint:constraint-layout:1.1.3'
    testImplementation 'junit:junit:4.12'
    androidTestImplementation 'com.android.support.test:runner:1.0.2'
    androidTestImplementation 'com.android.support.test.espresso:espresso-core:3.0.2'
    implementation 'com.dji:dji-sdk:4.8.1'
    compileOnly 'com.dji:dji-sdk-provided:4.8.1'
    implementation 'com.google.android.gms:play-services-maps:12.0.0'
}

```
![Build-Gradle Mobile-SDK](https://github.com/diogon01/Android-DJI-GoogleMaps-Demos/blob/master/wiki/images/build.gradle.JPG)
### 4. Abra o AndroidManifest.xml
Depois que o pacote do Google Play Services for instalado. Abra o arquivo [AndroidManifest.xml](https://github.com/diogon01/Android-DJI-GoogleMaps-Demos/blob/master/app/src/main/AndroidManifest.xml) do seu aplicativo e adicione o seguinte elemento como um filho do elemento `<application>`:
```xml
<!-- DJI SDK -->

        <uses-library android:name="com.android.future.usb.accessory" />

        <meta-data
            android:name="com.dji.sdk.API_KEY"
            android:value="Sua chave DJI" />
        <meta-data
            android:name="com.google.android.geo.API_KEY"
            android:value="Sua chave do googleMaps" />
        <meta-data
            android:name="com.google.android.gms.version"
            android:value="@integer/google_play_services_version" />

        <activity
            android:name="dji.sdk.sdkmanager.DJIAoaControllerActivity"
            android:theme="@android:style/Theme.Translucent">
            <intent-filter>
                <action android:name="android.hardware.usb.action.USB_ACCESSORY_ATTACHED" />
            </intent-filter>

            <meta-data
                android:name="android.hardware.usb.action.USB_ACCESSORY_ATTACHED"
                android:resource="@xml/accessory_filter" />
        </activity>

        <service android:name="dji.sdk.sdkmanager.DJIGlobalService"></service>

        <!-- DJI SDK -->

```
Além disso, especifique as permissões das necessidades do aplicativo, adicionando elementos <uses-permission> como filhos do elemento `<manifest>` no arquivo [AndroidManifest.xml](https://github.com/diogon01/Android-DJI-GoogleMaps-Demos/blob/master/app/src/main/AndroidManifest.xml).
```xml
<uses-permission android:name="android.permission.BLUETOOTH" />
    <uses-permission android:name="android.permission.BLUETOOTH_ADMIN" />
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.READ_PHONE_STATE" />
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    <uses-permission android:name="android.permission.CHANGE_WIFI_STATE" />
    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
    <uses-permission android:name="android.permission.CHANGE_CONFIGURATION"
        tools:ignore="ProtectedPermissions" />
    <uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW" />
    <uses-permission android:name="android.permission.WRITE_SETTINGS"
        tools:ignore="ProtectedPermissions" />
    <uses-permission android:name="android.permission.VIBRATE" />
    <uses-permission android:name="android.permission.WAKE_LOCK" />
    <uses-permission android:name="android.permission.MOUNT_UNMOUNT_FILESYSTEMS"
        tools:ignore="ProtectedPermissions" />

```
Finalmente, precisamos especificar o requisito para o OpenGL ES versão 2, adicionando o seguinte elemento dentro do elemento `<manifest>`:
```xml
   <uses-feature
      android:glEsVersion="0x00020000"
      android:required="true" />
```
Para mais detalhes sobre a descrição das permissões, consulte [Documentação do Android Maps](https://developers.google.com/maps/documentation/android-sdk/config).
### 5. Adicionando suporte a Multidex com Gradle
Para usar o Google Play Service em no projeto, é preciso adicionar suporte ao Multidex para evitar o limite de 64 K com o Gradle.

Modifique a configuração do arquivo [build.gradle](https://github.com/diogon01/Android-DJI-GoogleMaps-Demos/blob/master/app/build.gradle) no nível do módulo para incluir a biblioteca de suporte e ativar a saída multidex nas partes defaultConfig e dependencies, conforme mostrado no seguinte trecho de código:
```gradle
//Aplica plugin 'android' de compilaçao do codigo
apply plugin: 'com.android.application'
// Esse elemento configura os parametros de compilação do código
android {
    // API Level usada para compilar o código(deve sempre ser a ultima)
    compileSdkVersion 28
    // Este elemento configura os itens do AndroidManifest.xml
    defaultConfig {
        // Pacote do projeto o identificador único
        applicationId "googlemap.gsdemo.agro42.com.gsdemo"
        // API Level min do projeo
        minSdkVersion 19
        // Api Level max utilizada para otimizar o build na compilação do código
        targetSdkVersion 28
        // Código para identificar o aplicativo na Google Play
        versionCode 1
        // Versão do código com formato Amigável usuário
        versionName "1.0"
        testInstrumentationRunner "android.support.test.runner.AndroidJUnitRunner"
        // Ativando o suporte multidirecional.
        multiDexEnabled true
    }
    packagingOptions {
        doNotStrip "*/*/libdjivideo.so"
        doNotStrip "*/*/libSDKRelativeJNI.so"
        doNotStrip "*/*/libFlyForbid.so"
        doNotStrip "*/*/libduml_vision_bokeh.so"
        doNotStrip "*/*/libyuv2.so"
        doNotStrip "*/*/libGroudStation.so"
        doNotStrip "*/*/libFRCorkscrew.so"
        doNotStrip "*/*/libUpgradeVerify.so"
        doNotStrip "*/*/libFR.so"
        exclude 'META-INF/rxjava.properties'
    }
}
// Declara as dependências (bibliotecas) para compilar o projeto
dependencies {
    // Inclui todos os arquivos .jar da pasta libs na compilação
    implementation fileTree(include: ['*.jar'], dir: 'libs')
    implementation 'com.android.support:appcompat-v7:28.0.0'
    implementation 'com.android.support.constraint:constraint-layout:1.1.3'
    testImplementation 'junit:junit:4.12'
    androidTestImplementation 'com.android.support.test:runner:1.0.2'
    androidTestImplementation 'com.android.support.test.espresso:espresso-core:3.0.2'
    // Biblioteca implementation DJI MobileSDK 4.8.1
    implementation 'com.dji:dji-sdk:4.8.1'
    // Biblioteca compileOnly DJI MobileSDK 4.8.1
    compileOnly 'com.dji:dji-sdk-provided:4.8.1'
    // Biblioteca do Play Service Maps
    implementation 'com.google.android.gms:play-services-maps:12.0.0'
    // Biblioteca suporte ao multidex
    implementation 'com.android.support:multidex:1.0.1'
}
 ```