Syntax of the LTT file is based on INI file for its simplicity. This makes it simple and usable in almost each programming language.

The translation file has `ltt` extension and the pattern file has `lttp` extesion.

I recommend use LTT Edit for editing LTT translations and patterns, but you can write this files by hand.

First thing, you have to do, is creating a directory for your language system. All translations and all patterns must be stored in this one directory.

### Meta information

First thing, what you must write is the meta block. It's simple comment.

```ini
; Language:English
; Code:en
; Author:John Doe <j.doe@example.com>
; Pattern:DEFAULT.lttp
```

In `Author` you can write email, but you don't have to it. In `Pattern` you must specify name of the pattern file.

### Translation

Every translation (original text) in LTT system has own unique code. You then request this code from the LTT getter library.

```ini
translation code=Translation text
```

I recommend write each code in lower case.

In translation text, you can't use an equal sign character. The wildcards solve this (see below).

### Notes

For each translation (original text) item you can write unlimited amount of notes (comments).

```ini
;.translation code:Translation note
```

Comments aren't parsed by LTT getter library. It only serves as an aid for translators.

### Wildcards

Because LTT system is based on INI, it uses an equal sign as separator between code and translation. If you write an equal sign to the translation text, you don't get the text behind the equal sign, because LTT getter library divides the text just by an equal sign. The wildcards solve this.

LTT system has prepared four wildcards:

* Equal sign (=): `{[equal sign]}`
* Semicolon (;): `{[semicolon]}`
* Opening curly brace ({): `{[opening curly brace]}`
* Closing curly brace (}): `{[closing curly brace]}`

So, this:
```
Lorem{[equal sign]}ipsum{[semicolon]} dolor {[opening curly brace]}sit {[closing curly brace]} amet
```
will be parsed like this:
```
Lorem=ipsum; dolor {sit } amet
```

### Pattern file

The pattern has the same syntax as the translation, but has different meta information. In the pattern's meta informations you can write only author.

Pattern file contains original texts.

### Example

The whole ltt file can look like this:

```ini
; Language:English
; Code:en
; Author:John Doe <j.doe@example.com>
; Pattern:DEFAULT.lttp

;.title:A title of the app
;.title:Please, don't translate
title=My App

;.description:A short info about app
description=My first application, which is translated to various languages.
```