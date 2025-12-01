<img width="1665" height="835" alt="Diagrama de Clases" src="https://github.com/user-attachments/assets/3100d401-4b0e-41af-a27c-1872f59dbbc3" />

A continuación se describen las clases principales utilizadas en el proyecto.

## Clase Persona
Representa a un miembro del árbol genealógico.

Atributos:
- Nombre
- Cédula
- FechaNacimiento
- Edad
- RutaFoto
- Latitud
- Longitud
- EstaViva

## Clase NodoArbol
Representa un nodo dentro del árbol genealógico.

Atributos:
- Persona
- Padre
- Lista de hijos

## Clase ArbolGenealogico
Estructura de datos principal para modelar el linaje familiar.

Métodos:
- AgregarPersona()
- BuscarPersona()
- ValidarRelación()

## Clase GrafoResidencias
Representa la red geográfica entre los familiares.

Atributos:
- Lista de nodos
- Matriz o lista de adyacencias

Métodos:
- AgregarNodo()
- Conectar()
- CalcularDistancia()

## Clase ControladorMapa
Encargada de toda la lógica relacionada con la visualización del mapa.

Métodos:
- DibujarLocalizaciones()
- MostrarDistancias()

## Clase Estadisticas
Genera cálculos requeridos:
- Par más cercano
- Par más lejano
- Distancia promedio
