## Confira as informações
Antes de fazer a publicação, confira as informações no arquivo **config.xml**, pois o instalador será gerado com base nas informações deste arquivo.

## Gerando apk
No diretório do aplicativo, digite o seguinte comando:

`ionic cordova build --release android`

Isso irá gerar um apk em:
`~/netanimationsapp/platforms/android/build/outputs/apk`

## Assinando o apk
Todo apk, antes de ser publicado deve ser assinado e para isso deve-se gerar uma chave (keystore) única. O aplicativo _NetAnimations_ já está publicado, por isso já possui uma chave e [pode ser acessada aqui](https://drive.google.com/drive/folders/13_BFiumh-x3ZeOTN8ny5qJWYRFWB1OyP).

Para assinar o apk digite o seguinte comando:
`jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore <caminho da chave> <caminho do apk gerado> alias_name`
o prompt irá pedir uma senha.
A senha [está disponível aqui](https://docs.google.com/document/d/1HxrMz38Gx6VfJ4qxaGaVV4-LpEdPS_Y_ht5FE6v5nQY/edit). O acesso deve ser solicitado pelo e-mail sutil.edu@gmail.com.

##Otimização do apk
Digite o comando:
zipalign -v 4 <caminho do apk gerado> <nome do apk final>

## Publicação na play store
Atualmente o aplicativo está publicado na conta do aluno Eduardo Sutil (sutil.edu@gmail.com) e a publicação deve ser solicitada à ele.
Caso, a Universidade disponibilize uma conta, o processo deve ser feito integralmente pelo administrador da conta.
