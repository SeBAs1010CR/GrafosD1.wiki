
<img width="1039" height="527" alt="Diagrama de arquitectura" src="https://github.com/user-attachments/assets/7e5db35f-f3e7-4378-9850-8af3ac5fdec7" />

La arquitectura del sistema está organizada en capas con responsabilidades claras.

## 1. Capa de Presentación (UI)
Encargada de toda la interacción con el usuario.  
Incluye:

- Ventana principal para agregar miembros.
- Paneles para ingresar datos personales.
- Ventana del mapa mundial donde se muestran:
  - Fotografías encima de cada ubicación.
  - Distancias al hacer clic sobre un miembro.
- Ventana de estadísticas.

## 2. Capa de Lógica del Negocio
Coordina las operaciones principales:

- Construcción del árbol genealógico.
- Manejo del grafo de residencias.
- Cálculo de rutas y distancias.
- Actualización del mapa mundial.
- Generación de estadísticas.

## 3. Capa de Datos
Contiene las estructuras del proyecto:

- **Árbol genealógico:** relaciones padre–hijo.
- **Grafo:** nodos = personas; aristas = conexiones geográficas.
- **Modelo Persona**, con:
  - Nombre
  - Foto
  - Cédula
  - Fecha de nacimiento
  - Residencia (latitud/longitud)
  - Edad

## 4. Utilidades
Funciones independientes que apoyan a la lógica:

- Cálculo de distancia entre coordenadas (fórmula de Haversine).
- Conversión y escalado de coordenadas a posiciones en el mapa.
- Procesamiento de imágenes.

