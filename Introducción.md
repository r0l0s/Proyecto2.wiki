# Introducción

Este proyecto integra diversos conceptos de programación, estructuras de datos, algoritmos y desarrollo de interfaces gráficas para construir un sistema completo que permite manejar un **árbol genealógico** y un **grafo geográfico**, todo dentro de una aplicación desarrollada en **C# con WinForms**, utilizando además la librería **GMap.NET** para visualización de mapas.

El propósito principal del sistema es brindar al usuario una herramienta para:

- Registrar personas y relaciones familiares.
- Visualizar la estructura jerárquica del árbol genealógico.
- Determinar distancias geográficas reales entre individuos.
- Calcular rutas óptimas mediante algoritmos de grafos.
- Interactuar con todo el sistema mediante una interfaz gráfica intuitiva.

---

## Objetivos del Proyecto

1. **Modelar un árbol genealógico** con integridad de datos  
   Asegurando relaciones válidas, sin ciclos y con una estructura clara entre padres, madres e hijos.

2. **Construir un grafo geográfico funcional**  
   Donde cada persona se convierta en un nodo y las distancias se calculen con fórmulas precisas (Haversine).

3. **Integrar algoritmos clásicos**  
   Como **Dijkstra**, para encontrar la ruta más corta entre dos personas.

4. **Ofrecer una interfaz visual amigable**  
   Utilizando WinForms junto con **GMap.NET** para la visualización de mapas y elementos gráficos.

5. **Mantener una arquitectura modular**  
   Para facilitar mantenimiento, escalabilidad y comprensión del código fuente.

---

## Tecnologías utilizadas

- **C#** – Lenguaje principal del proyecto.  
- **WinForms** – Interfaz gráfica del usuario.  
- **GMap.NET** – Visualización de mapas y rutas.  
- **JSON** – Almacenamiento de datos persistentes.  
- **Mermaid (GitHub)** – Diagramas UML en la wiki.  
- **Patrones de diseño básicos** – Separación lógica por módulos.

---

## Estructura general del proyecto

El sistema se divide en cuatro módulos principales:

### 🧬 1. Árbol Genealógico (`FamilyTree`)
Encargado de administrar todo lo relacionado con:
- Personas  
- Relaciones de parentesco  
- Validación de ciclos  
- Manejo de nodos internos

### 🌐 2. Grafo Geográfico (`GeographicGraph`)
Genera un grafo con:
- Distancias entre personas  
- Nodos basados en coordenadas  
- Rutas óptimas mediante Dijkstra  

### 🖼️ 3. Interfaz Gráfica (`UI`)
Capa visual que interactúa con:
- Árbol genealógico  
- Grafo  
- Mapas  

Incluye formularios, controles personalizados y elementos dinámicos.

### 💾 4. Persistencia (`Persistence`)
Gestiona:
- Carga y guardado en JSON  
- Herramientas de validación  
- Conexión con los módulos internos

---

## Qué encontrará en esta wiki

Esta wiki contiene toda la documentación necesaria para comprender el sistema:

1. **Arquitectura del sistema**  
2. **Diagramas UML (clases, arquitectura, flujo)**  
3. **Manual de usuario detallado con capturas**  
4. **Aprendizajes obtenidos durante el desarrollo**

Cada sección explica tanto el concepto como la implementación, con ejemplos claros y diagramas integrados.

---

## Conclusión

Este proyecto combina varios elementos del desarrollo moderno: datos estructurados, algoritmos, mapas, visualización y diseño modular. Con él se buscó ir más allá de un simple CRUD, integrando lógica compleja (como rutas y distancias) con una interfaz accesible para cualquier usuario.

La intención de esta documentación es servir como una guía completa para entender cómo funciona el sistema tanto a nivel conceptual como técnico.
