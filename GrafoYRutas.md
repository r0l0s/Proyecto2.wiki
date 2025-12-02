# Grafo y Cálculo de Rutas

## Introducción
Este módulo construye un grafo basado en las **personas** del árbol genealógico, utilizando sus **coordenadas geográficas** para generar conexiones (aristas) con distancias reales entre nodos.  
El grafo permite calcular rutas óptimas entre personas según distancia geográfica, y funciona de forma completamente independiente de la lógica genealógica.

---

## Componentes del módulo

### **GraphNode**
Representa un nodo dentro del grafo.

**Atributos:**
- `Id`: ID de la persona asociada.
- `Latitude` y `Longitude`: coordenadas geográficas.
- `Neighbors`: lista de nodos conectados junto con sus distancias.

**Responsabilidades:**
- Ser la unidad mínima del grafo.
- Mantener información geográfica y conexiones.
- Exponer las relaciones con nodos vecinos.

---

### **Graph**
Estructura completa del grafo.

**Responsabilidades:**
- Crear nodos a partir de los objetos `Person` del árbol.
- Generar todas las conexiones necesarias entre nodos.
- Registrar distancias (pesos) entre nodos.
- Proveer acceso eficiente a sus nodos y aristas.

**Métodos comunes:**
- `AddNode(GraphNode node)`
- `AddEdge(GraphNode a, GraphNode b, double distance)`
- `BuildFromPersons(IEnumerable<Person> persons)`
- `GetNode(string id)`
- `GetNeighbors(string id)`

---

### **DistanceService**
Servicio encargado de calcular distancias reales mediante la fórmula de Haversine.

**Responsabilidades:**
- Implementar cálculos de distancia precisa entre dos coordenadas.
- Proveer un método tipo:

```csharp
double CalculateDistance(double lat1, double lon1, double lat2, double lon2);
