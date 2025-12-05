
<img width="1077" height="906" alt="Diagrama de Clases" src="https://github.com/user-attachments/assets/483f43a4-b1c9-468e-814f-da74f688cd89" />

# Descripción del Diagrama de Clases

A continuación se describen las clases principales utilizadas en el proyecto, basadas estrictamente en la implementación real del repositorio.

# Clase Persona
Representa a un miembro del árbol genealógico y del grafo geográfico.

Atributos:
- Nombre
- Cédula
- FechaNacimiento
- FechaDefuncion
- Latitud
- Longitud
- FotoPath
- Foto (Texture2D)
- Position (posición para árbol genealógico)
- Padre
- Madre
- Pareja
- Hijos (lista)
- Edad (calculada)
- EstaVivo (calculado)

Métodos principales:
- AgregarHijo(Persona)
- ValidarDatos()
- EsAscendienteDe(Persona)
- EsDescendienteDe(Persona)

# Clase Familia
Administra relaciones genealógicas coherentes dentro del proyecto.

Atributos:
- Raiz (opcional)
- _personasPorCedula (diccionario)

Métodos:
- AgregarPersona(Persona p, padre, madre)
- BuscarPorCedula(string)
- ObtenerAncestros(Persona)
- ObtenerDescendientes(Persona)
- EstablecerPareja(Persona, Persona)
- TotalPersonas

# Clase ArbolGenealogicoService
Servicio que gestiona la lógica genealógica y la persistencia.

Atributos:
- Diccionario interno de personas cargadas desde JSON

Métodos:
- AgregarPersona(...)
- BuscarPersona(...)
- ObtenerAncestros(...)
- ObtenerDescendientes(...)
- Guardar()
- Cargar()
- Validaciones del árbol (coherencia, fechas, ciclos)

# Clase GrafoResidencias
Representa la red geográfica donde cada persona es un nodo.

Atributos:
- _adyacencias (diccionario Persona → lista de conexiones)
- Lista interna de personas registradas

Métodos:
- AgregarNodo(Persona)
- Conectar(Persona, Persona)
- CalcularDistancia(Persona, Persona)
- DistanciasDesde(Persona)
- ParMasCerca()
- ParMasLejos()
- DistanciaPromedio()
- ListarPersonas()
- BuscarPorNombre(string)
- AsignarPosicionesJerarquicas() (para dibujar árbol)

# Clase Game1
Administrador principal del ciclo del juego (MonoGame).

Atributos:
- GrafoResidencias
- ArbolGenealogicoService
- FormAgregarPersona
- AvatarSelector
- Texturas, fuentes y elementos UI

Métodos:
- Update()
- Draw()
- ConvertirCoordenadas()
- DrawSmoothLine()
- DrawNameTag()
- ElegirUbicacion()

# Clase FormAgregarPersona
Formulario interactivo para registrar nuevas personas.

Atributos:
- Campos de entrada (nombre, cédula, fechas, coordenadas…)
- GrafoResidencias
- AvatarSelector

Métodos:
- Update()
- Draw()
- SetSelector()
- SetUbicacion()
- ResetCampos()

# Clase AvatarSelector
Selector visual de avatares disponibles.

Atributos:
- Lista de texturas
- Estado de visibilidad

Métodos:
- Mostrar()
- Ocultar()
- Update()
- Draw()
- Callback OnAvatarSelected

# Clase UIManager
Maneja elementos superficiales de la UI.

Atributos:
- Ninguno relevante (placeholder actualmente)

Métodos:
- LoadContent()
- Update()
- Draw()

