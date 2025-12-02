# Arquitectura del Sistema

## Introducción
El sistema está estructurado bajo una arquitectura modular que separa claramente la lógica del árbol genealógico, el grafo geográfico, la interfaz visual y la persistencia de datos.  
Este diseño facilita el mantenimiento, la escalabilidad y la capacidad de extender funcionalidades sin modificar el núcleo del proyecto.

La arquitectura sigue un enfoque por capas:

- **Capa de Dominio (Lógica Interna):** Árbol genealógico y grafo.
- **Capa de Aplicación:** Controladores utilizados por la UI.
- **Capa de Presentación:** WinForms y controles visuales.
- **Capa de Persistencia:** Sistema de guardado y carga en JSON.

---

## Módulos Principales

### 1. Módulo: Árbol Genealógico (FamilyTree)
Responsable de administrar toda la lógica relativa a relaciones familiares.

**Responsabilidades principales:**
- Manejo de relaciones: padre, madre, hijos y cónyuges.
- Validación de reglas biológicas y lógicas (edad mínima para ser padre/madre, no permitir ciclos familiares).
- Búsqueda y obtención de miembros.
- Gestión interna de nodos del árbol.
- Prevención de estructuras inválidas (por ejemplo, asignar un hijo como padre de su padre).

**Clases involucradas:**
- `Person`  
- `FamilyTreeNode`  
- `FamilyTree`  
- `ITreeDataManager`  
- `FileTreeDataManager`  

---

### 2. Módulo: Grafo Geográfico (GeographicGraph)
Este módulo representa a cada persona como un nodo dentro de un grafo basado en coordenadas geográficas.

**Responsabilidades principales:**
- Crear y administrar un grafo completo entre personas.
- Calcular distancias reales usando la fórmula de Haversine.
- Mantener una lista de adyacencia para distancias entre todos los miembros.
- Encontrar:
  - El par de personas más cercano.
  - El par de personas más lejano.
  - Distancia promedio entre todos los nodos.
  - Miembros dentro de un radio específico.
- Generar matrices de distancia.

**Clase principal:**
- `GeographicGraph`

Este módulo se alimenta de los datos del árbol genealógico (`FamilyMember`).

---

### 3. Módulo: Interfaz de Usuario (UI – WinForms)
Es la capa visual del proyecto. Permite que el usuario interactúe sin necesidad de conocer la lógica interna.

**Responsabilidades principales:**
- Crear, editar y eliminar miembros.
- Asignar relaciones familiares.
- Visualizar el árbol.
- Mostrar análisis geográficos del grafo.
- Guardar y cargar datos con JSON.
- Controlar los eventos de la aplicación y comunicarse con la lógica interna.

**Clases principales:**
- `MainForm`
- `FamilyManagerControl`
- `FamilyDataControl`
- `MemberManagerControl`
- `Program`

---

### 4. Módulo: Persistencia (JSON)
Encargado de almacenar la información en disco y recuperarla.

**Responsabilidades:**
- Serializar los datos del árbol a JSON.
- Cargar los datos desde archivos JSON.
- Reconstruir nodos, relaciones y atributos.
- Integrarse con la UI mediante `FileTreeDataManager`.

**Clases:**
- `ITreeDataManager`
- `FileTreeDataManager`

---

## Flujo de Comunicación Entre Módulos

### **UI → Árbol**
La interfaz envía las acciones del usuario al núcleo del sistema.  
Ejemplos:
- `tree.AddChildToFather(...)`
- `tree.AssignMother(...)`
- `tree.AddSpouse(...)`

### **Árbol → Grafo**
Cuando se necesita información geográfica:
- La UI obtiene miembros desde `FamilyTree`.
- La lista se pasa a `GeographicGraph`.
- El grafo calcula distancias, rutas y estadísticas.

### **Árbol ↔ Persistencia**
- La UI solicita guardar:  
  `FileTreeDataManager.Save(tree)`
- La UI solicita cargar:  
  `FileTreeDataManager.Load()`

El árbol reconstruido es devuelto a la UI.

---

## Relación entre Módulos (Visión General)

- La **UI** depende de:
  - `FamilyTree`
  - `GeographicGraph`
  - `FileTreeDataManager`

- El **Árbol Genealógico** depende de:
  - `FamilyTreeNode`
  - `Person`

- El **Grafo** depende de:
  - `FamilyMember` proveniente del árbol.

- La **Persistencia** depende de:
  - `FamilyTree`
  - `Person`

---

## Diagrama de Arquitectura
Consulta la siguiente página para ver el diagrama visual del sistema:  
[DiagramaArquitectura](DiagramaArquitectura)

---

## Notas Finales
La arquitectura fue diseñada para permitir:
- Separación clara de responsabilidades.
- Facilidad de mantenimiento.
- Extensibilidad futura (por ejemplo, integración con bases de datos, gráficos más avanzados o nuevos algoritmos).
- Aislamiento total entre UI, lógica interna y persistencia.

Esta organización garantiza que el proyecto pueda crecer sin conflictos o dependencia excesiva entre componentes.
