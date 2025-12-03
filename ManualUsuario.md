# Manual de Usuario

Este manual explica paso a paso cómo utilizar el sistema, incluyendo capturas de pantalla.

---

# 1. Inicio de la aplicación

Al ejecutar el programa, aparecerá la ventana principal donde se pueden gestionar personas, el árbol genealógico y las rutas del grafo.

<img width="1014" height="532" alt="Screenshot 2025-12-03 123749" src="https://github.com/user-attachments/assets/d8ad314f-c311-4e8c-9752-c38d84f4b11f" />

---

# 2. Crear una nueva persona

1. Ir al panel **"Crear Persona"**.
2. Completar los datos:
   - Nombre
   - Fecha de nacimiento
   - Coordenadas (latitud y longitud)
   - Fotografía (opcional)

<img width="1012" height="535" alt="Screenshot 2025-12-03 123830" src="https://github.com/user-attachments/assets/c091c53a-4c21-4273-b859-81d8bcba4f79" />

3. Presionar **Guardar persona**.

La persona quedará registrada en el sistema.
<img width="1014" height="532" alt="Screenshot 2025-12-03 123749" src="https://github.com/user-attachments/assets/0f2457b2-2a21-4217-85cf-1fc6516d9273" />

---

# 3. Agregar relaciones familiares

## 3.1 Agregar un padre
1. Seleccionar la persona hija.
2. Clic en **Asignar Padre**.
3. Elegir la persona que será el padre.
4. Confirmar.


---

## 3.2 Agregar una madre

Proceso idéntico al anterior.

---


---

# 4. Visualizar el árbol genealógico

En la sección **"Vista del Árbol"**, el sistema muestra la estructura de relaciones.

- Se ve toda la familia.
- No se muestran duplicados.
- Los nodos están organizados por generaciones.


---

# 5. Guardar el árbol en JSON

1. Ir al menú **Archivo → Guardar en JSON**.
2. Elegir un nombre de archivo.
3. Confirmar guardado.

---

# 6. Cargar un árbol desde JSON

1. Ir a **Archivo → Cargar JSON**.
2. Seleccionar el archivo previamente guardado.
3. El sistema reconstruirá todas las relaciones.


---

# 7. Uso del mapa (GMap.NET)

1. Ir a la sección **Mapa** o **Grafo**.
2. Se mostrará el mapa centrado en la ubicación inicial.


### 7.1 Ver ubicación de una persona
1. Seleccionar una persona.
2. Mostrar en mapa.
3. Aparecerá un marcador en su ubicación.


---

# 8. Calcular rutas y distancias

1. Seleccionar las dos personas entre las que se desea calcular la distancia.
2. Presionar **Calcular ruta más corta**.
3. El sistema usa Dijkstra y muestra el camino.


---

# 9. Exportar el cálculo o generar reporte (si se implementa)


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

