# 🔍 Actividad 1: Análisis del Proyecto Original y Diagnóstico Arquitectónico

**Autor:** Jostin Santiago Perez Agudelo  
**Institución:** Politécnico Grancolombiano   
**Repositorio Base:** [WolframDev/ParadigmasExamen2](https://github.com/WolframDev/ParadigmasExamen2)  
**Fork del Proyecto:** [Goldiman6/ParadigmasExamen2](https://github.com/Goldiman6/ParadigmasExamen2)  

---

## 📌 1. Introducción y Contexto del Proyecto

El proyecto base corresponde a una aplicación de escritorio desarrollada en **Java (versión 11+)** utilizando la biblioteca gráfica **JavaFX**, configurada con el sistema de módulos de Java (`module-info.java`) y gestionada mediante **Apache Maven**.

El propósito funcional de la aplicación es servir como un sistema para la captura, visualización y persistencia de exámenes médicos de laboratorio (específicamente enfocados en exámenes de sangre). En esta primera etapa se realizó una inspección estática del código fuente para evaluar el diseño original, inventariar las funcionalidades provistas e identificar problemas de calidad de software y principios SOLID.

---

## 📋 2. Inventario de Funcionalidades Existentes

A partir del análisis de los archivos `primary.fxml`, `PrimaryController.java` y `App.java`, se identificaron los siguientes componentes y su estado inicial:

| Componente / Control UI | Operación Asociada | Estado en el Proyecto Base | Diagnóstico Técnico |
| :--- | :--- | :--- | :--- |
| `App.java` y `primary.fxml` | Arranque y Renderizado UI | **Implementado (Maqueta)** | Inicializa el `Stage` y la escena principal de JavaFX cargando la interfaz gráfica declarativa en FXML. |
| `txtCodigoExamen`, `txtNombrePaciente`, `txtCosto`, `cmbTipoSangre`, `tgFactorRH` | Captura de Datos | **Solo UI** | Controles de formulario para ingresar código de examen, nombre del paciente, costo monetario, tipo de sangre (`A, B, AB, O`) y factor RH (`Positivo/Negativo`). |
| `btnGuardar` (`handleGuardar`) | Registro de Examen | **Stub vacío** | Método sin lógica. Concebido para validar entradas y almacenar el examen en memoria. |
| `btnListar` (`handleListar`) | Consulta / Listado | **Stub vacío** | Método sin lógica. Concebido para iterar los registros y mostrarlos en el área de texto. |
| `btnSerializar` (`handleSerializar`) | Persistencia en Disco | **Stub vacío** | Método sin lógica. Pensado para guardar el estado directamente en un archivo binario mediante serialización nativa Java. |
| `btnDeserializar` (`handleDeserializar`) | Recuperación de Datos | **Stub vacío** | Método sin lógica. Pensado para leer el archivo binario desde disco y reconstruir los objetos en memoria. |
| `txtAreaMensajes` | Consola de Salida | **Solo UI** | Área de texto de solo lectura destinada a desplegar confirmaciones, listados y mensajes de error. |

---

## ⚠️ 3. Diagnóstico Crítico del Diseño Original

El diseño base presenta los síntomas típicos del antipatrón **Smart UI (Interfaz Inteligente)** o **Monolito de Control**, caracterizado por la ausencia de fronteras arquitectónicas entre la vista, la lógica de negocio y el almacenamiento:

### 3.1. Acoplamiento Extremo (High Coupling)
* **Ausencia de capas:** El proyecto solo contaba con los paquetes `vista` y `controlador`. No existía una capa de dominio, ni casos de uso, ni abstracción de acceso a datos.
* **Dependencia directa con infraestructura de I/O:** Los métodos `handleSerializar()` y `handleDeserializar()` inducían a que el controlador de JavaFX gestionara directamente los flujos de bajo nivel (`ObjectOutputStream` / `ObjectInputStream`), atando la interfaz a rutas de archivos y excepciones físicas de disco.

### 3.2. Baja Cohesión (Low Cohesion - Violación SRP)
* **Tendencia a clase "God Object":** `PrimaryController` acumulaba responsabilidades heterogéneas:
  1. Captura de eventos gráficos y binding de widgets.
  2. Parseo y validación de reglas de negocio.
  3. Gestión de colecciones en memoria.
  4. Entrada/salida y persistencia de archivos.
  5. Formateo de cadenas para el área de texto.

### 3.3. Nula Extensibilidad (Violación OCP y DIP)
* **Inexistencia de modelo de dominio:** El código carecía por completo de clases que representaran los conceptos del negocio (no existía una clase `Examen` ni `ExamenSangre`).
* **Inflexibilidad en la persistencia:** Al acoplar botones explícitos a "Serializar", el sistema no permitía cambiar el mecanismo de almacenamiento (por ejemplo a JSON, SQLite o un API REST) sin reescribir la capa de presentación.

### 3.4. Dificultades de Mantenibilidad y Testeabilidad
* **Ausencia de infraestructura de pruebas:** El repositorio original ni siquiera incluía el directorio estándar `src/test/java`.
* **Imposibilidad de pruebas unitarias aisladas:** Sin un modelo de dominio desacoplado de JavaFX, cualquier intento de verificar cálculos o validaciones con JUnit requería inicializar el motor gráfico (`JavaFX Toolkit`), arrojando errores de tipo `IllegalStateException: Toolkit not initialized`.

---

## 🏗️ 4. Diagrama de Arquitectura del Diseño Original

El siguiente esquema representa la estructura monolítica acoplada identificada en el repositorio base:

```text
┌────────────────────────────────────────────────────────────────────────┐
│                   CAPA DE PRESENTACIÓN (JavaFX)                        │
│                                                                        │
│   • App.java (Stage / Scene)                                           │
│   • primary.fxml (Formulario, Botones, TextArea)                       │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │ (Inyección directa @FXML)
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│             CONTROLADOR MONOLÍTICO (Smart UI / God Object)             │
│                                                                        │
│   • PrimaryController.java                                             │
│     - Captura y parseo de widgets                                      │
│     - Lógica de validación implícita                                   │
│     - Gestión de estado en memoria                                     │
│     - Formateo de texto en TextArea                                    │
│     - [SIN MODELO DE DOMINIO NI CASOS DE USO]                         │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │ (Acoplamiento directo con java.io)
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│                     ALMACENAMIENTO FÍSICO LOCAL                        │
│                                                                        │
│   • Archivo Binario (.dat / .ser)                                      │
│   • Serialización nativa (ObjectOutputStream / ObjectInputStream)      │
└────────────────────────────────────────────────────────────────────────┘
```



## 📄 5. Entregables Asociados a esta Actividad
[actividad1.pdf](https://github.com/user-attachments/files/35126999/actividad1.pdf)

