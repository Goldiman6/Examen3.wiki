# 🏛️ Actividad 2: Refactorización hacia Arquitectura Hexagonal

**Autor:** Jostin Santiago Perez Agudelo  
**Institución:** Politécnico Grancolombiano  
**Repositorio Base:** [WolframDev/ParadigmasExamen2](https://github.com/WolframDev/ParadigmasExamen2)  
**Fork del Proyecto:** [Goldiman6/ParadigmasExamen2](https://github.com/Goldiman6/ParadigmasExamen2)  

---

## 📌 1. Objetivo y Justificación Arquitectónica

El proyecto base presentaba una arquitectura monolítica acoplada bajo el antipatrón **Smart UI (Controlador Dios)**, donde la interfaz gráfica asumía directamente la gestión de archivos físicos, validaciones y datos sin capas intermedias.

En esta actividad se transformó el sistema adoptando la Arquitectura Hexagonal. El objetivo central es aislar las reglas de negocio y los casos de uso frente a tecnologías periféricas (interfaz gráfica **JavaFX** y persistencia en disco con **java.io**), garantizando:
* **Independencia tecnológica:** El núcleo no conoce frameworks visuales ni bases de datos.
* **Alta cohesión y bajo acoplamiento:** Cumplimiento estricto del Principio de Responsabilidad Única (SRP) y de Inversión de Dependencias (DIP).
* **Testeabilidad aislada:** El 100% de la lógica de negocio y de aplicación se puede probar mediante pruebas unitarias sin inicializar entornos gráficos.

---

## 📂 2. Estructura de Paquetes del Proyecto

La solución se organizó modularmente bajo el paquete raíz `co.edu.poli.Examen2`:

```text
co.edu.poli.Examen2/
│
├── domain/                                  <-- NÚCLEO DEL HEXÁGONO (Dominio Puro)
│   ├── model/
│   │   ├── Examen.java                      # Clase abstracta base (código, paciente, costoBase, validar())
│   │   ├── ExamenSangre.java                # Entidad especializada (tipoSangre, factorRH, reglas hematológicas)
│   │   ├── TipoSangre.java                  # Enum clínico del sistema ABO (A, B, AB, O)
│   │   └── FactorRH.java                    # Enum del factor Rhesus (POSITIVO [+], NEGATIVO [-])
│   └── exceptions/
│       └── DomainValidationException.java   # Excepción de negocio para violación de invariantes
│
├── application/                             <-- CAPA DE APLICACIÓN (Casos de Uso)
│   └── service/
│       └── ExamenApplicationService.java   # Orquestador: valida unicidad de código y coordina puertos
│
├── ports/                                   <-- CONTRATOS E INTERFACES
│   ├── in/                                  # Puertos de Entrada (Driving Ports / Use Cases)
│   │   ├── RegistrarExamenUseCase.java      # Contrato para registrar nuevos exámenes
│   │   ├── ListarExamenesUseCase.java       # Contrato para consultar exámenes en memoria
│   │   ├── GuardarExamenesUseCase.java      # Contrato para disparar la persistencia en disco
│   │   └── CargarExamenesUseCase.java       # Contrato para restaurar exámenes desde almacenamiento
│   └── out/                                 # Puertos de Salida (Driven Ports)
│       └── ExamenRepositoryPort.java        # Contrato desacoplado para operaciones de persistencia
│
├── infrastructure/adapters/out/persistence/ <-- ADAPTADORES DE SALIDA (Persistencia Externa)
│   ├── FileSerializationAdapter.java       # Implementa ExamenRepositoryPort con java.io.ObjectOutputStream
│   └── InMemoryExamenAdapter.java          # Implementa ExamenRepositoryPort en memoria (ideal para tests)
│
├── controlador/                             <-- ADAPTADOR DE ENTRADA (Interfaz de Usuario)
│   └── PrimaryController.java               # Traduce eventos de JavaFX y delega a los UseCases
│
└── vista/                                   <-- COMPONENTES DE VISTA GRÁFICA
    ├── App.java                             # Punto de entrada de la aplicación JavaFX (Stage/Scene)
    └── primary.fxml                         # Definición declarativa de la vista en XML
```

---

## ⚙️ 3. Desglose de Capas y Componentes

### A. Núcleo del Dominio (`domain`)
Contiene las entidades e invariantes clínicas esenciales:
* **`Examen`:** Clase base abstracta serializable que encapsula validaciones obligatorias (código no nulo/vacío, nombre de paciente obligatorio y costo base estrictamente mayor a 0).
* **`ExamenSangre`:** Especialización para pruebas hematológicas con grupo sanguíneo y factor Rh.
* **`DomainValidationException`:** Previene la creación o mutación de objetos con datos inconsistentes.

### B. Puertos de Entrada y Salida (`ports`)
* **Puertos de Entrada (`ports.in`):** Interfaces que exponen las intenciones de usuario hacia la aplicación (`Registrar`, `Listar`, `Guardar`, `Cargar`).
* **Puertos de Salida (`ports.out`):** Interfaz `ExamenRepositoryPort` que define las operaciones de guardado y recuperación sin atarse a una tecnología física concreta.

### C. Capa de Aplicación (`application.service`)
* **`ExamenApplicationService`:** Implementa los cuatro casos de uso de entrada. Verifica que no existan códigos de exámenes duplicados, ejecuta la validación del dominio y delega la persistencia física al puerto de salida.

### D. Adaptadores de Salida (`infrastructure.adapters.out`)
* **`FileSerializationAdapter`:** Gestiona el archivo binario local (`examenes_laboratorio.dat`) empleando flujos nativos `ObjectOutputStream` y `ObjectInputStream`.
* **`InMemoryExamenAdapter`:** Provee un almacenamiento en listas volátiles para pruebas automatizadas de alta velocidad.

### E. Adaptadores de Entrada (`controlador` y `vista`)
* **`PrimaryController`:** Actúa como adaptador de entrada. Captura las interacciones del usuario en los controles de JavaFX, invoca al caso de uso correspondiente y muestra las respuestas o excepciones en la consola visual (`txtAreaMensajes`), sin contener lógica de negocio ni I/O directo.

---

## 🔄 4. Regla de Dependencia y Flujo de Información

```text
[ primary.fxml / PrimaryController ] (Adaptador Entrada)
                │
                ▼
      [ UseCases (Puertos In) ]
                │
                ▼
 [ ExamenApplicationService ] (Capa de Aplicación) ──> [ Examen / Dominio ]
                │
                ▼
   [ ExamenRepositoryPort (Puerto Out) ]
                │
                ▼
[ FileSerializationAdapter ] (Adaptador Salida) ──> [ examenes_laboratorio.dat ]
```

---

## 📄 5. Entregables Asociados a esta Actividad
Diagrama de dominio Refactorizacion:

<img width="100%" height="70%" alt="Diagrama Dominio Refactorizacion" src="https://github.com/user-attachments/assets/d6901e77-fb80-448f-a43f-2102ddd06acd" />

Diagrama Aquitectura Hexagonal Refactorizacion:
<img width="100%" height="70%" alt="Diagrama Arquitectura Refactorizacion" src="https://github.com/user-attachments/assets/8b416de2-9f6b-458d-b424-62eb233be2bb" />

Informe:
[Informe de Refactorización.pdf](https://github.com/user-attachments/files/35127197/Informe.de.Refactorizacion.pdf)

