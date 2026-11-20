# Actividad 3: Implementación de Patrones de Diseño GoF

> **Asignatura:** Ingeniería de Software II  
> **Institución:** Politécnico Grancolombiano  
> **Estudiante:** Jostin Santiago Perez Agudelo  
> **Entregables Asociados:** `dominio3` (Imagen UML), `actividad3.pdf` (Documento de Justificación)

---

## 📌 1. Introducción y Selección de Patrones

Sobre la base de la **Arquitectura Hexagonal (Ports & Adapters)** consolidada en la Actividad 2, esta fase incorpora tres patrones de diseño pertenecientes al catálogo canónico de **GoF (Gang of Four)**, seleccionando exactamente uno por cada categoría fundamental:

| Categoría | Patrón Seleccionado | Paquete en Dominio | Problema Principal que Resuelve |
|:---:|:---:|:---:|:---|
| **Creacional** | **Builder** | `co.edu.poli.Examen2.domain.builder` | Antipatrón del constructor telescópico y riesgo de objetos en estado inconsistente o incompleto. |
| **Estructural** | **Decorator** | `co.edu.poli.Examen2.domain.decorator` | Explosión combinatoria de subclases por herencia al agregar servicios clínicos opcionales. |
| **Comportamiento** | **Strategy** | `co.edu.poli.Examen2.domain.strategy` | Lógica condicional rígida (`switch/if-else`) en el cálculo de tarifas y políticas de descuento. |

### Flujo Unificado de los Tres Patrones
Los tres patrones no operan de forma aislada, sino que se articulan en una **cadena de valor de negocio coherente**:
1. **BUILDER:** Ensambla y valida rigurosamente la entidad base `ExamenSangre`.
2. **DECORATOR:** Envuelve el examen agregando dinámicamente servicios adicionales (`UrgenciaDecorator` y `DomicilioDecorator`) acumulando los recargos.
3. **STRATEGY:** Aplica polimórficamente la política de liquidación y descuento (`TarifaParticularStrategy`, `TarifaTerceraEdadStrategy`, `TarifaConvenioEpsStrategy`) sobre el costo acumulado final.

---

## 🔵 2. Patrón Creacional: Builder

### a) Problema de Diseño que Resuelve
La instanciación de un `ExamenSangre` requiere un mínimo de cinco atributos obligatorios: `codigo`, `nombrePaciente`, `costoBase`, `tipoSangre` y `factorRH`. Los constructores tradicionales sufren de:
* **Constructor Telescópico:** Parámetros consecutivos del mismo tipo (`String`, `double`) generan confusión posicional sin advertencia del compilador.
* **Estados Inconsistentes:** El uso de setters permite que una entidad exista en memoria sin haber validado sus invariantes de negocio (ej. costo $\le 0$ o código vacío).

### b) Justificación y Solución
El patrón **Builder** separa la construcción de un objeto complejo de su representación. A través de una interfaz fluida (`.conCodigo()`, `.conNombrePaciente()`, etc.), acumula los atributos y centraliza la validación en el método `.build()`. Si alguna regla falla, lanza `DomainValidationException` impidiendo la creación del objeto. La clase `ExamenDirector` encapsula la secuencia estándar de ensamblado.

### c) Participantes GoF
* **Builder (Interfaz):** `ExamenBuilder` — Define el contrato de pasos de construcción.
* **ConcreteBuilder:** `ExamenSangreBuilder` — Implementa los pasos y valida en `build()`.
* **Director:** `ExamenDirector` — Orquesta el orden canónico de llamadas al builder.
* **Product:** `ExamenSangre` — Entidad compleja resultante.

### d) Fragmento de Código Clave
```java
// Orquestación mediante el Director y el ConcreteBuilder:
ExamenDirector director = new ExamenDirector(new ExamenSangreBuilder());
ExamenSangre examenBase = director.construirExamenSangre(
    txtCodigoExamen.getText(),             // Código obligatorio
    txtNombrePaciente.getText(),            // Nombre del paciente
    Double.parseDouble(txtCosto.getText()), // Costo base > 0
    TipoSangre.fromString(cmbTipoSangre.getValue()), // Sistema ABO
    rbPositivo.isSelected() ? FactorRH.POSITIVO : FactorRH.NEGATIVO // Factor Rh
);
// Si los datos son inválidos, build() lanza DomainValidationException y el objeto NUNCA se crea.
```

---

## 🟢 3. Patrón Estructural: Decorator

### a) Problema de Diseño que Resuelve
En el laboratorio clínico, a un examen se le pueden añadir servicios opcionales como **Atención de Urgencia (+25% sobre costo base)** y **Toma a Domicilio (+$25.00 fija)**. Si se modelara mediante herencia pura, se produciría una **explosión combinatoria de subclases**:
* `ExamenSangre`
* `ExamenSangreUrgente`
* `ExamenSangreDomicilio`
* `ExamenSangreUrgenteDomicilio` (y $2^n$ clases ante cada nuevo servicio).

### b) Justificación y Solución
El patrón **Decorator** favorece la **composición sobre la herencia**. `ExamenDecorator` extiende de `Examen` (manteniendo conformidad de tipo) y contiene una referencia hacia el componente decorado. Los servicios adicionales se encadenan dinámicamente en tiempo de ejecución, sumando sus recargos de forma acumulativa y transparente.

### c) Participantes GoF
* **Component (Abstracto):** `Examen` — Contrato base con el método `calcularCostoTotal()`.
* **ConcreteComponent:** `ExamenSangre` — Componente base sin servicios extra.
* **Decorator (Abstracto):** `ExamenDecorator` — Mantiene la referencia envuelta `examenDecorado`.
* **ConcreteDecorator A:** `UrgenciaDecorator` — Adiciona recargo porcentual (+25%).
* **ConcreteDecorator B:** `DomicilioDecorator` — Adiciona tarifa logística fija (+$25.00).

### d) Fragmento de Código Clave (Composición en Cadena)
```java
// Examen base de $100.00
Examen examenFinal = examenBase;

// Si el usuario marca Urgencia (+25%):
if (chkUrgente.isSelected()) {
    examenFinal = new UrgenciaDecorator(examenFinal); // Costo: $125.00
}

// Si el usuario marca Domicilio (+$25.00):
if (chkDomicilio.isSelected()) {
    examenFinal = new DomicilioDecorator(examenFinal); // Costo: $150.00
}

// Invocación polimórfica transparente:
double costoAcumulado = examenFinal.calcularCostoTotal(); // $150.00
String servicios = examenFinal.getServiciosAplicados();  // "Urgencia (+25%) + Domicilio (+$25.00)"
```

---

## 🟠 4. Patrón Comportamental: Strategy

### a) Problema de Diseño que Resuelve
El laboratorio maneja diferentes políticas de descuento según la categoría del paciente:
* **Particular:** Paga el 100% (sin descuento).
* **Tercera Edad:** Recibe un 15% de descuento preferencial.
* **Convenio EPS:** Recibe un 25% de descuento corporativo.

Implementar estas variantes con bloques `if-else` o `switch` dentro de la lógica del negocio viola directamente el principio **Open/Closed (OCP)**: ante cualquier nuevo convenio, habría que modificar código existente.

### b) Justificación y Solución
El patrón **Strategy** encapsula cada algoritmo de liquidación en una clase concreta intercambiable bajo la interfaz `TarifaStrategy`. Se introdujo además la abstracción `TarifaConDescuentoStrategy` para centralizar la fórmula matemática y garantizar **0.0% de duplicación de código**. El cliente/controlador delega la operación a la estrategia seleccionada en tiempo de ejecución.

### c) Participantes GoF
* **Strategy (Interfaz):** `TarifaStrategy` — Define `calcularPrecioFinal(costoAcumulado)`.
* **AbstractStrategy:** `TarifaConDescuentoStrategy` — Reutiliza la deducción porcentual sin duplicidad.
* **ConcreteStrategy A:** `TarifaParticularStrategy` — Retorna el 100% sin deducción.
* **ConcreteStrategy B:** `TarifaTerceraEdadStrategy` — Aplica 15% de descuento.
* **ConcreteStrategy C:** `TarifaConvenioEpsStrategy` — Aplica 25% de descuento.
* **Context:** `PrimaryController` — Resuelve la estrategia y ejecuta el cálculo.

### d) Fragmento de Código Clave
```java
// Resolución de la estrategia según selección del usuario:
TarifaStrategy estrategia;
switch (cmbTarifa.getValue()) {
    case "Convenio EPS (25% desc)": estrategia = new TarifaConvenioEpsStrategy(); break;
    case "Tercera Edad (15% desc)":  estrategia = new TarifaTerceraEdadStrategy(); break;
    default:                         estrategia = new TarifaParticularStrategy(); break;
}

// Liquidación polimórfica sobre el costo decorado:
// Si costoAcumulado = $150.00 y estrategia es Convenio EPS (25% desc):
double precioFinal = estrategia.calcularPrecioFinal(costoAcumulado); // $112.50
```

---

## 🗺️ 5. Diagrama de Dominio con los Tres Patrones (Entregable: `dominio3`)

A continuación se presenta el diagrama UML de clases completo que integra el modelo de dominio con los tres patrones GoF implementados:

<img width="100%" height="70%" alt="DiagramaDominioPatrones" src="https://github.com/user-attachments/assets/87678fa3-1f8a-42e4-82eb-a89153169e8f" />


---

## 📊 6. Tabla Comparativa: Antes vs. Después de los Patrones GoF

| Dimensión Técnica | Diseño Anterior (Pasos 1-2) | Diseño Refactorizado con Patrones GoF (Paso 3) |
|---|---|---|
| **Creación del Examen** | Constructores con 5 argumentos propensos a desorden de parámetros. | **Builder + Director:** Semántico, fluido, con validación centralizada en `build()`. |
| **Servicios Adicionales** | Explosión de subclases combinatorias por herencia rígida. | **Decorator:** Envoltorios dinámicos transparentes encadenados en tiempo de ejecución. |
| **Políticas de Precio** | `if/else` condicionales acoplados al controlador. | **Strategy:** Clases autónomas intercambiables respetando el principio Open/Closed. |
| **Duplicación de Código** | Algoritmos repetidos en clases derivadas. | **0.0% Duplicación** mediante la abstracción `TarifaConDescuentoStrategy`. |
| **Testeabilidad** | Acoplado al flujo gráfico de la interfaz JavaFX. | **100% Testeable:** 39 pruebas unitarias automatizadas con JUnit 5. |

---

## 📥 7. Documento Oficial de la Entrega

Informe:
[actividad3.pdf](https://github.com/user-attachments/files/35127390/actividad3.pdf)


