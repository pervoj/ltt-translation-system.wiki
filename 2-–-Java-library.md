Using of the Java library is simple. First download jar file from GitHub repo and link it as library to your project in your favourite IDE.

Create instance of the `LTTGetter` class. If you want to use default system language, write:

```java
LTTGetter ltt = new LTTGetter("path/to/your/ltt/directory");
```

To specify the language, write:

```java
LTTGetter ltt = new LTTGetter("path/to/your/ltt/directory", "language_code");
```

So it can looks like this:

```java
LTTGetter ltt = new LTTGetter("langs", "en");
```

To get translation text, write:

```java
ltt.getText("translation code")
```

This method returns you the text.

Other useful methods are coming soon... :) Also Maven download method is coming soon.