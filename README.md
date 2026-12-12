# 🐱 Catting Studio v8.0

**Catting** is a unique, custom-designed programming language built to be intuitive, creative, and fun—combining text logic, music synthesis, and interactive web previews directly in your browser.

> **Language Note:** The **Catting Studio** web interface (buttons, menus, and tooltips) is currently in **Italian**, while the **Catting programming language syntax** (`write`, `use`, `for`, `play.sound`, etc.) is in **English**.

---

## ✨ Key Features
* **Color Syntax Editor:** Real-time syntax highlighting for code blocks, commands, variables, strings, and musical notes.
* **Built-in Audio & Rhythm:** Play musical notes, chords, and millisecond-accurate pauses using `use(sound)` and `use(time)`.
* **Interactive Web Preview:** Create popups, inputs, and interactive web elements directly from your code with `{startWEB}` and `popup.read`.
* **Math Support:** Built-in handling for fractions (`frac`) and square roots (`sqrt`).
* **Local File Support:** Save and load your source files in `.catting` format.

---

## 📖 Quick Syntax Guide

### 1. Libraries & Comments
```catting
\ This is a comment \
use (time)
use (sound)
use (math)
use (web)
```

### 2. Output & Variables
```catting
write("Hello World!")
"result".123=4
write("The result is: [$result$]")
```

### 3. Loops (`for`)
```catting
use (time)
for (i=3, i>0, i-=1) so:
  write("[$i$] ... ")
  play.time(1)
end
```

### 4. Music & Sound
```catting
use (sound)
play.sound(#do)
play.time(250ms)
play.sound(#mi)
play.time(250ms)
play.sound(#agr#do) \ C Major chord \
```

---

## 💡 Credits
* **Language Concept & Syntax Design:** SonoUnTOPO
* **Web IDE Development:** Built with AI assistance.
