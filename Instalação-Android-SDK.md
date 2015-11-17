Baixe o SDK do Android nesse link:

http://developer.android.com/sdk/index.html#Other

Configure a variável de ambiente para o SDK:

`export ANDROID_HOME='/Users/tfernand/android-sdk-macosx'`

Depois configure o ionic para usar Android:

`$ ionic platform add ios`
`$ ionic build ios`
`$ ionic emulate ios`