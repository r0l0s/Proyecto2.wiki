# Manual de Usuario — Sistema de Gestión Genealógica y Geográfica

Este manual describe el funcionamiento completo del sistema, desde la creación de familias hasta la visualización del árbol genealógico, estadísticas y grafo geográfico.

---

# 1. Pantalla Inicial

Al iniciar la aplicación, se carga la pantalla **Gestión de Familias**, donde se pueden:

* Crear nuevas familias
* Seleccionar una familia existente
* Entrar a la configuración de cada familia

El panel central es dinámico y cambia según lo que el usuario seleccione.

Pantalla al iniciar:
<img width="1264" height="712" alt="Screenshot 2025-12-04 113643" src="https://github.com/user-attachments/assets/bb38a5b8-8333-47c9-a750-beef2d97eddc" />


---

# 2. Crear una Familia

1. Ingrese el nombre de la familia en el campo correspondiente.
2. Presione **Crear Familia**.
3. La familia aparecerá en la lista de familias disponibles.

Cada familia tiene su propio árbol genealógico y miembros independientes.

Pantalla cuando se crea la familia (en este caso Angulo):
<img width="1268" height="708" alt="Screenshot 2025-12-04 113813" src="https://github.com/user-attachments/assets/219e91fe-0d7f-435b-9eba-9abe77a04167" />


---

# 3. Configurar una Familia

Para configurarla:

1. Seleccione una familia en la lista.
2. Presione **Configurar Familia**.

El sistema mostrará el panel de gestión con:

* El nombre de la familia
* Botón **Agregar miembro**
* Botón **Ver estadísticas**
* Botón **Ver grafo/mapa** (si está habilitado)
* Árbol genealógico en un **TreeView**

Pantalla de configuración de la familia:
<img width="1267" height="710" alt="Screenshot 2025-12-04 113841" src="https://github.com/user-attachments/assets/6aaf2ecb-d6ed-475f-af5d-a1ee623bed61" />


---

# 4. Crear un Miembro

Para agregar un miembro a la familia:

1. Presione **Agregar miembro**.
2. Complete los datos:

   * Nombre
   * Fecha de nacimiento
   * Fotografía (opcional)
   * Estado (vivo o fallecido)
   * Ubicación en mapa (doble clic para seleccionar latitud/longitud)
3. Si ya existe un miembro raíz, el sistema pedirá seleccionar el **padre/madre** del nuevo miembro.
4. Presione **Crear miembro**.

El miembro aparecerá automáticamente en el árbol genealógico.

Pantalla de la creación del miembro:
<img width="1264" height="708" alt="Screenshot 2025-12-04 113944" src="https://github.com/user-attachments/assets/78ac3493-a902-45d8-bfec-4be0faaac9b3" />

pantalla de miembro en el arbol (raíz):
<img width="1266" height="712" alt="Screenshot 2025-12-04 114004" src="https://github.com/user-attachments/assets/24eff6d0-b638-42f0-ab0a-9b5c14e7435d" />


---

# 5. Agregar un Hijo ("Hijo de")

Si ya hay miembros en la familia:

1. Presione **Agregar miembro**.
2. Complete información del nuevo miembro.
3. En la lista desplegable de **Padre/Madre**, seleccione el miembro que será su progenitor.
4.Configure la ubicación haciendo doble click en alguna parte del mapa
5. Confirme la creación.

El hijo será añadido bajo el padre seleccionado en el árbol genealógico.

---

# 6. Ver el Árbol Genealógico

El árbol:

* Muestra la estructura completa de hijos y descendientes.
* No duplica miembros.
* Se reconstruye cada vez que se vuelve a la pantalla o se crea un miembro nuevo.

El miembro raíz siempre aparece en la parte superior.


Dos hijos de Alex visualizados:
<img width="1276" height="711" alt="Screenshot 2025-12-04 115829" src="https://github.com/user-attachments/assets/5ddc5ac9-f415-4cd6-8321-562018554369" />

---

# 8. Estadísticas Geográficas

Presione **Ver estadísticas** en la pantalla de familia.

El sistema calcula automáticamente:

### • Par más cercano

* Miembro A ↔ Miembro B
* Distancia en km

### • Par más lejano

* Miembro A ↔ Miembro B
* Distancia

### • Distancia promedio

Promedio de todas las distancias entre miembros.

Estos valores se calculan usando la fórmula de **Haversine**.

---

Pantalla de estadísticas:
<img width="606" height="431" alt="Screenshot 2025-12-04 115849" src="https://github.com/user-attachments/assets/bf5135ba-37a5-4d50-acf1-8058e30ad655" />


# 9. Visualizar el Grafo Geográfico

Si el sistema tiene activado el módulo del mapa:

1. Presione **Ver grafo/mapa**.
2. Se mostrarán los miembros como puntos en el mapa.
3. Las distancias calculadas se representan como aristas entre nodos.

El grafo es **completo**, es decir, cada miembro está conectado con todos los demás mediante sus distancias.

foto de grafo:
<img width="523" height="383" alt="Screenshot 2025-12-04 115141" src="https://github.com/user-attachments/assets/7e43b8d9-29b4-4fbe-85a0-4a29279af749" />


---

# 10. Flujo Completo del Sistema

El uso recomendado del sistema sigue este orden:

1. Crear familia
2. Configurar familia
3. Crear miembro raíz
4. Crear hijos y descendientes
5. Visualizar árbol genealógico
6. Ver estadísticas
7. Ver grafo geográfico

---

# 11. Errores Comunes

### **"Debe seleccionar un padre o madre"**

Ocurre cuando intenta crear un hijo sin seleccionar un progenitor.

### **"Familia no encontrada"**

La familia fue eliminada o no está registrada.

### **"No se pueden generar estadísticas"**

Se requiere al menos **dos miembros** con ubicación definida.

### **"Coordenadas inválidas"**

Use el doble clic en el mapa para seleccionar la ubicación.

---

# 12. Cerrar la Aplicación

Cierre la ventana principal



