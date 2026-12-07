# PART 1: JAVA 8 FEATURES

- Functional Programming
- Lambdas
- Streams
- Optionals
- Date/Time APIs
- Completable Future

# PART 2: JAVA 9 FEATURES

- Java Modules
- Local Variable Type Inference (LVTI)
- Record Types
- Enhanced Switch
- TextBlocks
- Sealed Classes
- Pattern Matching
- Java Platform Module System (JPMS)
- Virtual Threads

# JAVA 10 FEATURES

- Six Month Release Cycle

---

# Java Release Models

- Java is Open source language
- managed under OpenJDK project (which is managed by Oracle, Redhat and community)
- OpenJDK Providers
  - Oracle
  - Eclipse Adoptium (Temurin)
  - Amazon (Corretto)
  - Azul Systems (Zulu)

---

# JAVA INSTALLATION

<!-- TOC -->

- [PART 1: JAVA 8 FEATURES](#part-1-java-8-features)
- [PART 2: JAVA 9 FEATURES](#part-2-java-9-features)
- [JAVA 10 FEATURES](#java-10-features)
- [Java Release Models](#java-release-models)
- [JAVA INSTALLATION](#java-installation)
  - [Java Installation](#java-installation-1)
    - [Java Installation using Installer](#java-installation-using-installer)
    - [Java Installation using SDK man](#java-installation-using-sdk-man)
      - [Install sdkMan](#install-sdkman)
      - [Install Java using sdk man](#install-java-using-sdk-man)
        - [How to install a specific Java Version ?](#how-to-install-a-specific-java-version-)
          - [Java 21](#java-21)
        - [How to switch between JAVA Versions ?](#how-to-switch-between-java-versions-)
- [Functional Programming](#functional-programming)
- [Imperative Programming](#imperative-programming)
- [Declarative Programming](#declarative-programming)

This repo has the code for modern java.

## Java Installation

### Java Installation using Installer

- Download the latest java from the below link
  - [Java 21](https://www.oracle.com/java/technologies/downloads/)

### Java Installation using SDK man

#### Install sdkMan

- Follow the instructions in the below link to install sdkman in your mac.
  - [sdkMan](https://sdkman.io/install)

#### Install Java using sdk man

- Run the below command to view the different version of supported Java

```agsl
sdk list java
```

##### How to install a specific Java Version ?

###### Java 21

```linux
sdk list java | grep '21'
```

- Running the below command will install Java 21.

```linux
sdk install java 21.0.2-tem
```

##### How to switch between JAVA Versions ?

- List the different installed versions of Java.

```linux
sdk list java | grep 'installed'
```

- Run the below command to use the right version.
  - This command enables the Java 21 version in your shell.

```linux
sdk use java 21.0.2-tem
```

---

# Functional Programming

- Embraces creating immutable objects
- Using functions/methods as first class citizens
- Example

```java
Function<String, String> addSomeString = (name) -> name.toUpperCase().concat("default");
```

- Write code using declarative approach

# Imperative Programming

- focuses on how to perform the operations
- embraces object mutability
- lists step by step instructions on how to achieve an objective
- this style is used with classic Object Oriented programming.

# Declarative Programming

- focuses on results
- embraces object immutability
- analogous to SQL
- use the functions already part of the library to achieve an objective
- used with Functional Programming

[Imperative vs Declarative Example 1](java-8\src\com\learnJava\imperativevsdeclarative\ImperativeVsDeclarativeExample1.java)
[Imperative vs Declarative Example 2](java-8\src\com\learnJava\imperativevsdeclarative\ImperativeVsDeclarativeExample2.java)
