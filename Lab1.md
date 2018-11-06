# Lab 1: Task 4, created: Markus Wiesheu, reviewed: Anton Saatze

### Konto.java
```java

package UML;

public class Konto {
    private String bezeichnung;
    private Kunde zeichnungsberechtigter;

    public Geldbetrag saldo(){return ...;}
    public void einzahlen(Geldbetrag eingangsBetrag){}
}

```
### Adresse.java
```java

package UML;

public class Adresse {

    private String strasse;
    private int hausnummer;
    private String plz;
    private String ort;

}

```
### Geldbetrag.java
```java

package UML;

public class Geldbetrag {}

```
### Geschäftskunde.java
```Java

package UML;

public class Geschäftskunde {

    private String firmenname;
    private Adresse domizilAdresse;
}

```
### Kunde.java
```Java

package UML;

public class Kunde {

    private Konto konto;
}
```



# Lab 1: Task 5, created: Markus Wiesheu, reviewed: Anton Saatze

![Task1.5.png](https://github.com/sweIhm-ws2018-19/skillproject-fr-34/blob/master/src/UML/Task1.5.png)


