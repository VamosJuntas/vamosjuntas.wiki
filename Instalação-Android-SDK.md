Baixe o SDK do Android nesse link:<br/>
http://developer.android.com/sdk/index.html#Other

Configure a variável de ambiente para o SDK:<br/>
`export ANDROID_HOME='/Users/tfernand/android-sdk-macosx'`

Depois configure o ionic para usar Android:<br/>
`$ ionic platform add ios`<br/>
`$ ionic build ios`<br/>
`$ ionic emulate ios`<br/>