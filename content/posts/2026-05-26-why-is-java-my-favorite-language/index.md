---
date: 2026-05-26 00:00:00 +0100
title: Why is Java my favorite language?
description: Many good reasons :)
image: roq-java-cover.png
language: java
---
Java is my favorite language because the syntax is very clean and robust. Also it is easy to create good testing for the code. We can add that it is portable.

```java
record Talk(String title, String speaker, String time, String room) {
    String announce() {
        return "🎤 %s by %s at %s in %s".formatted(title, speaker, time, room);
    }
    List<String> hashtags() {
        return List.of("#JNation", "#" + title.replaceAll("\\s+", ""));
    }
}
var talk = new Talk("The Missing Roq", "Andy", "15:10", "Mondego");
System.out.println(talk.announce());
```


![skate](roq-skate-1.png)

