Compilare l'applicazione
==

Per compilare l'applicazione, dopo aver clonato (o scaricato) il sorgente sul proprio computer, bisogna creare una classe `SpecialKey` all'interno del package principale `com.revonline.pastebin` contenente il campo pubblico, final e statico DEV_KEY e avente come valore la propria chiave sviluppatori disponibile [qui](http://pastebin.com/api)

Classe pronta:

```
package com.revonline.pastebin;

public class SpecialKeys {`
  public static final String DEV_KEY = "";
}
```