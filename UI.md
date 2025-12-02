# Interfaz de Usuario (UI)

## Introducción
La Interfaz de Usuario constituye la capa visual del sistema y es el puente entre el usuario y la lógica interna del proyecto.  
Fue desarrollada en **C# con WinForms**, utilizando controles personalizados y el mapa interactivo de **GMap.NET** para presentar información del árbol genealógico y del grafo geográfico.

El objetivo principal es ofrecer una experiencia clara, intuitiva y separada de la lógica central, garantizando que los cambios en la UI no afecten la estructura interna del sistema.

---

## Componentes principales de la UI

La capa de presentación está compuesta por varios formularios y controles especializados:

### **● MainForm**
Es la ventana principal de la aplicación.  
Desde aquí se coordinan todas las acciones del usuario:

- Acceso a la creación y edición de personas.  
- Visualización general del mapa.  
- Mostrar rutas calculadas por el grafo.  
- Acceso al administrador de miembros y familias.

También contiene instancias compartidas de:
- `FamilyTree`
- `GeographicGraph`
- `FileTreeDataManager`
- El control visual del mapa de **GMap.NET**

---

### **● FamilyManagerControl**
Control encargado de:

- Crear nuevas personas  
- Editar información básica  
- Mostrar distancias y relaciones  
- Agregar padre, madre, hijo o pareja  
- Mostrar detalles individuales  

Se comunica con:
- `FamilyTree` para todo lo relacionado con parentescos  
- `GeographicGraph` para actualizar posiciones y recalcular distancias  
- El mapa para visualizar ubicaciones

---

### **● MemberManagerControl**
Enfocado en la gestión directa de miembros del árbol, permite:

- Seleccionar personas existentes  
- Mostrar relaciones inmediatas  
- Editar ubicación geográfica (latitud/longitud)  
- Actualizar el grafo automáticamente  
- Ver distancias desde un nodo en particular

---

### **● FamilyDataControl**
Control destinado exclusivamente a mostrar información estructurada, tales como:

- Árbol genealógico textual  
- Listas ordenadas de miembros  
- Información analítica (número de relaciones, distancias, etc.)

Este control **no modifica datos**: solo muestra la información proveniente del modelo.

---

## Integración con otras capas

### **1. Integración con `FamilyTree`**
La UI interactúa únicamente con métodos **públicos**, de forma segura y controlada.  
Ejemplos:

```csharp
tree.AddChildToFather(fatherId, childId);
tree.AddChildToMother(motherId, childId);
tree.AssignFather(childId, fatherId);
tree.AssignMother(childId, motherId);
tree.AddSpouse(personId, spouseId);
var members = tree.GetAllMembers();

