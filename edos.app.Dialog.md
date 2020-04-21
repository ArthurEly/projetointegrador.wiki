É um dialogo customizado. Não confunda com o [android.app.Dialog](https://developer.android.com/reference/android/app/Dialog), porém os dois são compatíves. Mas este tem mais funções!

## Método:
 * ``Activity a``: a atividade que vai chamar o Dialogo (geralmente ``this``).
 * ``int layout``: uma variavel de um arquivo XML, Ex: ``R.layout.seu_xml``.

## Exemplo:
dialog_texto.xml:
```xml
<TextView 
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:text="Rola Mundo!"/>
```
Java:
```java
edos.app.Dialog d = new edos.app.Dialog(this,R.layout.dialog_texto);
d.show();
```

## funções especiais:
### getCancelButton()
Retorna o botão de cancelar.

EX:
```java
dialogo.getCancelButton().setText("Não Cancelar");
//seta o texto do botão cancelar
```

### getOkButton()
Retorna o botão de OK.

EX:
```java
dialogo.getOkButton().setText("Não Ok");
//seta o texto do botão Ok
```