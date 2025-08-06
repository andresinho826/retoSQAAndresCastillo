# Reto SQA - Andrés Castillo



# 🧪 Proyecto de Automatización: Selector de Fecha (Date Picker) con Selenium WebDriver

Este repositorio contiene un conjunto de pruebas automatizadas escritas en **Java** utilizando **Selenium WebDriver**. Las pruebas están diseñadas para validar el funcionamiento de componentes de selección de fecha (`DatePicker`) en una aplicación web.

---

## 📁 Estructura del Proyecto

```plaintext
src/
├── main/
│   └── java/                     # Código fuente de la aplicación (vacío en este proyecto)
└── test/
    └── java/
        └── co/
            └── sqa/
                └── datepicker/
                    ├── DataPickerScenerio01.java
                    ├── DataPickerScenerio02.java
                    └── DataPickerScenerio03.java
````

---

## 📄 Explicación de la estructura

* `src/`
  Carpeta raíz del código fuente del proyecto.

* `main/java/`
  Carpeta destinada al código fuente principal. En este caso, no se utiliza ya que el enfoque está en pruebas automatizadas.

* `test/java/`
  Contiene todo el código relacionado con las pruebas.

* `co.sqa.datepicker/`
  Paquete Java que agrupa las clases de prueba relacionadas con la funcionalidad de selección de fecha.

* **DataPickerScenerio01.java**
  Clase que contiene pruebas automatizadas con Selenium para validar la interacción con un `DatePicker` (escenario 01).

* **DataPickerScenerio02.java**
  Similar al escenario 01, pero probando diferentes flujos o variaciones del calendario web.

* **DataPickerScenerio03.java**
  Otro conjunto de pruebas para validar comportamientos adicionales del selector de fechas.

---

## 🛠️ Tecnologías utilizadas

* Java 8+
* Selenium WebDriver
* WebDriverManager
* TestNG (opcional)
* Maven

---

## 🚀 Cómo ejecutar las pruebas

1. Clona este repositorio:

   ```bash
   git clone https://github.com/andresinho826/retoSQAAndresCastillo.git
   ```

2. Entra al proyecto:

   ```bash
   cd retoSQAAndresCastillo
   ```

3. Ejecuta las pruebas:

   ```bash
   mvn clean test
   ```

---

## 📌 Notas adicionales

* Se utiliza el patrón de diseño **Page Object Model (POM)** para mantener el código limpio y reutilizable.
* Las clases están organizadas por escenario para mantener claridad entre diferentes flujos del `DatePicker`.
* Por temas de tiempo de entrega de la prueba no alcance a llevar a cabo todas la buenas practicas en el codigo, para poder entregarlo de manera oportuna.

---

## 👨‍💻 Autor

**Andrés Castillo**
[GitHub](https://github.com/andresinho826)


                              
                
