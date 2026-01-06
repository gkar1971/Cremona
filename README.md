# Cremona

Cremona is a **Java music theory and composition utility library** focused on representing and manipulating musical concepts such as **pitches, intervals, scales, chords, durations, and notes**. It provides a structured, object-oriented foundation for building music-theory–aware applications, analysis tools, or composition systems.

The project is organized as a reusable Maven library and emphasizes clear abstractions for both **theoretical** (scales, intervals) and **playable** (notes, durations) musical elements.

---

## ✨ Features

- 🎼 **Pitch & Interval modeling**
- 🎹 **Scales and modes** (diatonic, pentatonic, whole-tone, diminished, symmetric)
- 🎵 **Chord and scale helpers**
- ⏱ **Rhythmic duration support**
- 🧱 **Extensible object hierarchy for musical concepts**
- 🧪 Experimental frequency utilities

---

## 🛠 Technology Stack

- **Language:** Java
- **Build Tool:** Maven
- **Packaging:** JAR library
- **Testing:** JUnit 3

---

## 📁 Project Structure

```
Cremona
├── src
│   ├── main/java/com/gkaraffa/cremona
│   │   ├── common
│   │   ├── helper
│   │   ├── playable
│   │   ├── theoretical
│   │   └── experimental
│   └── test/java
├── pom.xml
└── license.txt
```

---

## 📦 Installation

```bash
git clone https://github.com/gabrieldkaraffa1971/Cremona.git
cd Cremona
mvn clean install
```

---

## 🚀 Usage

```xml
<dependency>
  <groupId>com.gkaraffa</groupId>
  <artifactId>cremona</artifactId>
  <version>1.1.0-SNAPSHOT</version>
</dependency>
```

```java
Pitch c = new Pitch("C");
Scale scale = DiatonicScaleFactory.major(c);
```

---

## 🧪 Testing

```bash
mvn test
```

---

## 📄 License

See `license.txt` for details.
