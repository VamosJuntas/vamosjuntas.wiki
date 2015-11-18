Baixe o SDK do Android nesse link:<br/>
http://developer.android.com/sdk/index.html#Other

Configure a variável de ambiente para o SDK:<br/>
`export ANDROID_HOME='/caminho/do/sdk/android-sdk-macosx'`

Abra o SDK manager rodando: /caminho/do/sdk/android-sdk-macosx/tools/android
Você vai precisar instalar:<br/>
`1. "SDK Platform" for android-22`<br/>
`2. "Android SDK Platform-tools (latest)`<br/>
`3. "Android SDK Build-tools" (latest)]`<br/>

Baixe a System Image rodando o comando abaixo: <br/>
`./android sdk`

Crie o Virtual Device<br/>
`./android avd`

Depois configure o ionic para usar Android:<br/>
`$ ionic platform add android`<br/>
`$ ionic build android`<br/>
`$ ionic emulate android`<br/>