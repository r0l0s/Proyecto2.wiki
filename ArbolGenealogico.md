# Árbol Genealógico

## Introducción
El módulo **Árbol Genealógico** administra la estructura lógica de las relaciones familiares dentro del sistema.  
Permite crear personas, establecer conexiones entre ellas y garantizar que la información sea coherente, válida y libre de ciclos.  
Este módulo es utilizado por la interfaz gráfica y por el sistema de grafos para la generación de rutas geográficas.

---

## Objetivos del Módulo
- Representar personas y su información fundamental.  
- Administrar relaciones familiares (padre, madre, hijos y cónyuges).  
- Mantener integridad estructural:  
  - Solo un padre y una madre por individuo.  
  - Validación de edades.  
  - Prevención de ciclos genealógicos.  
- Proveer acceso eficiente mediante un índice interno de nodos.  
- Servir como fuente de datos para la UI, la persistencia y el grafo geográfico.

---

## Componentes del Módulo

### Person
Representa a un individuo dentro del sistema.

**Atributos**
- `Id`
- `Name`
- `BirthDate`
- `Latitude`
- `Longitude`

**Responsabilidades**
- Almacenar información personal relevante.  
- Proveer datos para el árbol, la UI y el grafo.

---

### FamilyTreeNode
Nodo interno del árbol genealógico asociado a una persona.

**Atributos**
- `Person`
- `Father`
- `Mother`
- `Spouse`
- `Children` (lista)

**Responsabilidades**
- Representar un nodo del árbol con sus relaciones.  
- Mantener conexiones con padres, hijos y cónyuge.  
- Evitar duplicación de relaciones.

---

### FamilyTree
Clase principal encargada de gestionar el árbol.

**Atributos**
- Índice interno basado en `Dictionary<string, FamilyTreeNode>`  
- Conjunto de nodos por Id

**Funciones principales**
- Crear personas y agregarlas al sistema  
- Asignar padre o madre  
- Registrar hijos  
- Asignar esposo(a)  
- Evitar ciclos genealógicos  
- Validar edades y relaciones  
- Obtener todos los miembros  
- Consultar un nodo por Id

**Responsabilidades**
- Mantener la coherencia y validez del árbol.  
- Asegurar integridad en todas las relaciones genealógicas.  
- Proveer información a la interfaz y al módulo de grafos.

---

## Integración con Otros Módulos

### Con la UI
La interfaz utiliza los métodos públicos de `FamilyTree` para:
- Crear personas  
- Registrar relaciones  
- Mostrar información familiar  

### Con el Grafo
El árbol es la fuente de datos para generar los nodos geográficos mediante:
```csharp
tree.GetAllMembers();
