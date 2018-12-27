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
Depois que o pacote do Google Play Services for instalado. Abra o arquivo do Gradle e adicione os pacotes de bibliotecas do DJI:
`implementation 'com.google.android.gms:play-services-maps:12.0.0'`
![Build-Gradle Mobile-SDK](https://github.com/diogon01/Android-DJI-GoogleMaps-Demos/blob/master/wiki/images/build.gradle.JPG)
### 3. Abra o AndroidManifest.xml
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
