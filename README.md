# 🚀 DevOps Project 3: Build Automation Using Maven

## 📌 Objective

Automate the build process of a Java application using Maven.

---

## 🧾 Problem Statement

Create a Maven project, manage dependencies, and generate a build artifact using Maven commands.

---

## 🔗 GitHub Repository

👉 https://github.com/Anurag842321/skillfied-project-1

---

## 🛠️ Tools & Technologies

* Java (JDK 8 or above)
* Apache Maven
* Git & GitHub

---

## 📁 Project Structure

```
ci-demo-project/
├── pom.xml
└── src/
    ├── main/java/com/example/App.java
    └── test/java/com/example/AppTest.java
```

---

## ⚙️ Step-by-Step Implementation

### 1️⃣ Create Maven Project

```
mvn archetype:generate \
-DgroupId=com.example \
-DartifactId=ci-demo \
-DarchetypeArtifactId=maven-archetype-quickstart \
-DinteractiveMode=false
```

---

### 2️⃣ Configure pom.xml

Added Java version to fix compilation issue:

```xml
<properties>
  <maven.compiler.source>1.8</maven.compiler.source>
  <maven.compiler.target>1.8</maven.compiler.target>
</properties>
```

---

### 3️⃣ Add Dependency

JUnit dependency for testing:

```xml
<dependencies>
  <dependency>
    <groupId>junit</groupId>
    <artifactId>junit</artifactId>
    <version>4.13.2</version>
    <scope>test</scope>
  </dependency>
</dependencies>
```

---

### 4️⃣ Build the Project

```
mvn clean install
```

---

### 5️⃣ Verify Build Output

```
ls target/
```

Output:

```
ci-demo-1.0-SNAPSHOT.jar
```

---

### 6️⃣ Run the Application

```
java -cp target/ci-demo-1.0-SNAPSHOT.jar com.example.App
```

---

## 📸 Output Screenshot

### 🔹 Hello World Output

![Output Screenshot](images/output.png)
```

## ✅ Build Result

* BUILD SUCCESS achieved
* JAR file generated successfully
* Dependencies resolved automatically

---

## 🎯 Key Learnings

* Maven automates build lifecycle
* pom.xml manages dependencies and configurations
* Commands like `clean`, `compile`, `test`, `package`, `install` are part of Maven lifecycle

---

## 🔄 Maven Build Lifecycle

```
clean → compile → test → package → install
```

---

## 📌 Conclusion

Successfully automated the build process of a Java application using Maven and generated a deployable JAR artifact.

---

## 👨‍💻 Author

Anurag Mishra

