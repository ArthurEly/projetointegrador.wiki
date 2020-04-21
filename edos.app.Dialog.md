É um dialogo customizado. Não confunda com o android.app.Dialog!

## método:
``Activity a``: a atividade que vai chamar o Dialogo (geralmente ``this``).
``int layout``: uma variavel de um arquivo XML, Ex: ``R.layout.seu_xml``.

## Exemplo:
Xml:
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