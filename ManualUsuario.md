# Manual de Usuario

Este manual explica paso a paso cómo utilizar el sistema, incluyendo capturas de pantalla (se indica el lugar con: **---captura de pantalla---**).

---

# 1. Inicio de la aplicación

Al ejecutar el programa, aparecerá la ventana principal donde se pueden gestionar personas, el árbol genealógico y las rutas del grafo.

---captura de pantalla---

---

# 2. Crear una nueva persona

1. Ir al panel **"Crear Persona"**.
2. Completar los datos:
   - Nombre
   - Fecha de nacimiento
   - Coordenadas (latitud y longitud)
   - Fotografía (opcional)

---captura de pantalla---

3. Presionar **Guardar persona**.

La persona quedará registrada en el sistema.

---

# 3. Agregar relaciones familiares

## 3.1 Agregar un padre
1. Seleccionar la persona hija.
2. Clic en **Asignar Padre**.
3. Elegir la persona que será el padre.
4. Confirmar.

---captura de pantalla---

---

## 3.2 Agregar una madre

Proceso idéntico al anterior.

---captura de pantalla---

---

## 3.3 Agregar un hijo

1. Seleccionar al padre o la madre.
2. Clic en **Agregar Hijo**.
3. Elegir o crear al hijo.
4. Confirmar.

---captura de pantalla---

---

## 3.4 Agregar un esposo(a)

1. Seleccionar la persona.
2. Clic en **Asignar Esposo(a)**.
3. Elegir la pareja.

---captura de pantalla---

---

# 4. Visualizar el árbol genealógico

En la sección **"Vista del Árbol"**, el sistema muestra la estructura de relaciones.

- Se ven padres, madres, hijos y esposos.
- No se muestran duplicados.
- Los nodos están organizados por generaciones.

---captura de pantalla---

---

# 5. Guardar el árbol en JSON

1. Ir al menú **Archivo → Guardar en JSON**.
2. Elegir un nombre de archivo.
3. Confirmar guardado.

---captura de pantalla---

---

# 6. Cargar un árbol desde JSON

1. Ir a **Archivo → Cargar JSON**.
2. Seleccionar el archivo previamente guardado.
3. El sistema reconstruirá todas las relaciones.

---captura de pantalla---

---

# 7. Uso del mapa (GMap.NET)

1. Ir a la sección **Mapa** o **Grafo**.
2. Se mostrará el mapa centrado en la ubicación inicial.

---captura de pantalla---

### 7.1 Ver ubicación de una persona
1. Seleccionar una persona.
2. Mostrar en mapa.
3. Aparecerá un marcador en su ubicación.

---captura de pantalla---

---

# 8. Calcular rutas y distancias

1. Seleccionar las dos personas entre las que se desea calcular la distancia.
2. Presionar **Calcular ruta más corta**.
3. El sistema usa Dijkstra y muestra el camino.

---captura de pantalla---

---

# 9. Exportar el cálculo o generar reporte (si se implementa)

---captura de pantalla---

---

# 10. Errores comunes y cómo solucionarlos

- **"No se puede agregar otro padre"**  
  El sistema solo permite un padre biológico.

- **"Coordenadas inválidas"**  
  Asegúrate de usar números en formato decimal.

- **"No aparece en el mapa"**  
  La persona no tiene latitud/longitud.

- **"No se puede cargar JSON"**  
  Archivo corrupto o estructura no válida.

---

# 11. Cerrar el programa

Clic en **Salir** o cerrar la ventana.

