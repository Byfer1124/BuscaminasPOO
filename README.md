# 💣 Buscaminas - Programación Orientada a Objetos

---

**Link del proyecto en GitHub**

URL: `https://github.com/Byfer1124/BuscaminasPOO.git`

---

**📌 Descripción del proyecto**

Este proyecto consiste en el desarrollo de un juego de Buscaminas utilizando el lenguaje de programación Java, aplicando los principios de la Programación Orientada a Objetos (POO).

El juego se ejecuta mediante una interfaz de consola y presenta un tablero de 10 × 10 casillas, en el cual se distribuyen aleatoriamente 10 minas. El objetivo del jugador es descubrir todas las casillas que no contienen minas sin activar ninguna de ellas.

El desarrollo aplica conceptos de encapsulamiento, organización por paquetes, separación de responsabilidades mediante el patrón MVC, manejo de excepciones, persistencia de datos y pruebas unitarias.

---
**🎯 Objetivos**

&bull; Aplicar los principios fundamentales de la Programación Orientada a Objetos.  
&bull; Implementar un juego interactivo mediante Java.  
&bull; Organizar el código utilizando una arquitectura basada en el patrón Modelo-Vista-Controlador (MVC).  
&bull; Implementar el manejo de excepciones para controlar errores durante la ejecución.  
&bull; Incorporar persistencia mediante serialización de objetos.  
&bull; Aplicar técnicas de código limpio y refactorización.  
&bull; Verificar el funcionamiento del sistema mediante pruebas unitarias con JUnit 5.

---

## 🛠️ Tecnologías y Componentes
• **Lenguaje:** Java 21.  
• **Entorno de desarrollo:** Eclipse IDE.  
• **Pruebas unitarias:** JUnit 5.  
• **Control de versiones:** Git y GitHub.  
• **Diagramas UML:** UMLet 15.1.

---

## 🚀 Características del juego

&bull; Tablero de 10 filas × 10 columnas.  
&bull; Distribución aleatoria de 10 minas.  
&bull; Identificación de filas mediante letras (A-J) y columnas mediante números (1-10).  
&bull; Descubrimiento de casillas y visualización de minas adyacentes.  
&bull; Descubrimiento automático de casillas cercanas cuando no existen minas adyacentes.  
&bull; Marcado y desmarcado de posibles ubicaciones de minas.  
&bull; Detección de victoria y derrota.  
&bull; Validación de coordenadas ingresadas por el usuario.  
&bull; Guardado y recuperación de partidas mediante serialización.  
&bull; Manejo de excepciones personalizadas.

---

**Patrón Modelo-Vista-Controlador (MVC)**

La arquitectura MVC permite separar las responsabilidades del sistema:  
&bull; Modelo: administra las casillas, el tablero, las reglas y el estado de la partida.  
&bull; Vista: presenta la información del juego y recibe las interacciones del usuario.  
&bull; Controlador: procesa las acciones del jugador y coordina la comunicación entre el modelo y la vista.

---

**🧪 Pruebas unitarias**

Se utiliza JUnit 5 para verificar el comportamiento de los principales componentes del sistema.  
Las pruebas contemplan:  
&bull; Funcionamiento de las casillas.  
&bull; Inicialización y comportamiento del tablero.  
&bull; Descubrimiento y marcado de casillas.  
&bull; Condiciones de victoria y derrota.  
&bull; Validación de coordenadas.  
&bull; Manejo de excepciones.  
&bull; Guardado y recuperación de partidas.  
También se documentó un ciclo de desarrollo guiado por pruebas (TDD) para la validación de rutas de persistencia, siguiendo las etapas RED, GREEN y REFACTOR.

---

**💾 Persistencia de datos**

El sistema utiliza serialización de objetos de Java para guardar y recuperar el estado de una partida.  

La implementación se realiza mediante la interfaz `PersistenciaJuego` y su clase concreta `PersistenciaSerializada`.  

El archivo utilizado para almacenar la partida es:  

`partida.dat`  

Esto permite conservar el estado del juego y recuperarlo posteriormente.

---

🚀 **Instrucciones para clonar el proyecto desde Eclipse:**
**Requisitos previos**

&bull; Tener instalado Java JDK 21.  
&bull; Contar con Eclipse IDE o un entorno compatible con proyectos Java.  
&bull; Importar o clonar el repositorio.

**Pasos para ejecutar**

1. Clonar el repositorio:
   
   URL: `https://github.com/Byfer1124/BuscaminasPOO.git`
   
2. Abrir Eclipse IDE

![inicioeclips](https://github.com/Byfer1124/SorteoDeEquipos/blob/40993f4a833cd1b212669a961670a2cfedcfe791/1.png)

3. Selecciona **File → Import**.

![fileimport](https://github.com/Byfer1124/SorteoDeEquipos/blob/03fbe1d304067edacfd004d8366df9b8325124be/2.png)

3. Busca la carpeta **Git**.

![filegit](https://github.com/Byfer1124/SorteoDeEquipos/blob/03fbe1d304067edacfd004d8366df9b8325124be/3.png)

4. Selecciona **Projects from Git** y presiona **Next**.

![projectgit](https://github.com/Byfer1124/SorteoDeEquipos/blob/03fbe1d304067edacfd004d8366df9b8325124be/4.png)

5. Selecciona **Clone URI** y presiona **Next**. Pega la siguiente URL: `https://github.com/Byfer1124/SorteoDeEquipos.git`

![cloneurl](https://github.com/Byfer1124/SorteoDeEquipos/blob/2ca73c971e5bc84aea0f6281427488caedf4c44d/6.png)

6. Presiona **Next** y selecciona la rama principal (`main`). Selecciona la ubicación donde deseas guardar el proyecto y presiona **Finish** para completar la clonación.

![finish](https://github.com/Byfer1124/SorteoDeEquipos/blob/2ca73c971e5bc84aea0f6281427488caedf4c44d/7.png)

---

⚙️ **Ejecutar la aplicación**

1. En el explorador de proyectos de Eclipse, localiza la clase principal que contiene el método `main`.
2. Haz clic derecho sobre el archivo.
3. Selecciona **Run As → Java Application**.
4. La aplicación se ejecutará en la consola de Eclipse.

---

**📁🏗️ Arquitectura del proyecto**

El repositorio está organizado de la siguiente manera:

```text

BuscaminasPOO/
├── src/
│   └── buscaminas/
│       ├── app/               
│       │   └── Main.java                  # Punto de entrada del programa
│       ├── modelo/                        
│       │   ├── Casilla.java               # Representación de cada casilla
│       │   ├── Tablero.java               # Gestión del tablero y minas
│       │   ├── Juego.java                 # Lógica y estado de la partida
│       │   ├── EstadoJuego.java            # Estados de la partida
│       │   └── ResultadoDescubrimiento.java # Resultados al descubrir casillas
│       ├── vista/
│       │   └── VistaConsola.java          # Interfaz de usuario por consola
│       ├── controlador/
│       │   └── ControladorJuego.java       # Control de flujo e interacción
│       ├── persistencia/
│       │   ├── PersistenciaJuego.java      # Contrato de persistencia
│       │   └── PersistenciaSerializada.java # Guardado y carga de partidas
│       ├── excepciones/
│       │   ├── CoordenadaInvalidaException.java
│       │   └── PartidaFinalizadaException.java
│       └── pruebas/
│           ├── CasillaTest.java
│           ├── TableroTest.java
│           ├── JuegoTest.java
│           ├── ControladorJuegoTest.java
│           └── PersistenciaSerializadaTest.java
├── partida.dat                  # Archivo de persistencia binaria
├── umldiagrama.uxf              # Diagrama de clases UML
└── README.md                    # Documentación del proyecto

```

| Paquete | Responsabilidad |
| :--- | :--- |
| `buscaminas.app` | Contiene el punto de entrada de la aplicación. |
| `buscaminas.modelo` | Contiene las clases que representan la lógica y los elementos del juego. |
| `buscaminas.vista` | Gestiona la presentación del tablero y la interacción por consola. |
| `buscaminas.controlador` | Coordina las acciones del usuario y la comunicación entre los componentes. |
| `buscaminas.persistencia` | Gestiona el almacenamiento y recuperación de las partidas. |
| `buscaminas.excepciones` | Contiene las excepciones personalizadas del sistema. |
| `buscaminas.pruebas` | Contiene las pruebas unitarias desarrolladas con JUnit 5. |
---

### Descripción de los paquetes

&bull; `app`: contiene la clase principal que inicia la ejecución del juego.  
&bull; `modelo`: contiene las clases que representan las casillas, el tablero, la lógica de la partida y sus estados.  
&bull; `vista`: se encarga de mostrar el tablero, las opciones y los mensajes mediante la consola.  
&bull; `controlador`: coordina las acciones del jugador y la comunicación entre el modelo y la vista.  
&bull; `persistencia`: define e implementa los mecanismos para guardar y recuperar partidas mediante serialización.  
&bull; `excepciones`: contiene las excepciones personalizadas utilizadas para controlar situaciones específicas durante la ejecución.  
&bull; `pruebas`: contiene las pruebas unitarias desarrolladas con JUnit 5 para verificar el comportamiento de las clases principales.

📐 Diagrama UML

El proyecto incluye el archivo `diagrama.uxf` elaborado con UMLet, el cual representa la arquitectura MVC, la herencia de las excepciones y las relaciones entre las clases del sistema.
