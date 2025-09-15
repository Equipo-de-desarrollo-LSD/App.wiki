# Diagrama de Clases
![Diagrama de Clases](https://github.com/DucretDamian/App/blob/main/Diagrama%20de%20Clases.jpeg)

# Explicando cada clase detalladamente:
## Usuario
* Estereotipo: Aggregate Root

Es una de las entidades principales del dominio. Necesita persistir y coordinar otras entidades y value objects relacionados (ej. preferencias de notificación).

## PreferenciasNotificacion
* Estereotipo: Value Object

Representa datos inmutables que describen las preferencias del usuario. No tiene identidad propia fuera del Usuario.

## LogSistema
* Estereotipo: Aggregate Root

Permite registrar acciones o eventos importantes del sistema. Se elige como aggregate root porque tiene identidad propia y puede consultarse por separado.

## ListaSeguimiento
*  Estereotipo: Aggregate Root

Agrupa destinos que un usuario sigue. Se maneja de forma independiente y necesita consistencia en su ciclo de vida.

## Notificacion
* Estereotipo: Aggregate Root

Representa un mensaje enviado al usuario. Tiene identidad, persiste y debe gestionarse individualmente.

## DestinoTuristico
* Estereotipo: Aggregate Root

Entidad central del dominio que concentra atributos, coordenadas y calificaciones. Coordina entidades y value objects relacionados.

## Calificacion
* Estereotipo: Entity

Es parte del ciclo de vida de un destino turístico. Tiene identidad, pero depende del aggregate root DestinoTuristico.

## Pais
* Estereotipo: Value Object

Describe información estática de un país (_nombre_ y _población_). Se usa como parte de DestinoTuristico, no persiste por sí solo.

## Coordenadas
* Estereotipo: Value Object

Define _latitud_ y _longitud_ de un destino. No tiene identidad propia y se asocia al DestinoTuristico.

## EventoAgregadoDestino
* Estereotipo: Domain Event

Representa la ocurrencia de un evento relevante en el sistema (ej. cuando se agrega un destino). Es inmutable y solo comunica información.

## UsuarioRepository
* Estereotipo: Repository

Abstracción que permite gestionar la persistencia y consulta de Usuario a un sistema externo.

## DestinoTuristicoRepository
* Estereotipo: Repository

Encargado de gestionar la persistencia y recuperación de DestinoTuristico a un sistema externo.

## UsuarioFactory
* Estereotipo: Factory

Centraliza la creación de Usuario asegurando reglas de inicialización.

## DestinoTuristicoFactory
* Estereotipo: Factory

Crea instancias de DestinoTuristico cumpliendo con las reglas de construcción.

## UsuarioAppService
* Estereotipo: Service

Orquesta casos de uso relacionados al Usuario (_registro_, _perfil_, _preferencias_).

## PanelAdministradorService
* Estereotipo: Service

Centraliza operaciones de administración como métricas, logs y gestión de usuarios.

## DestinoAppService
* Estereotipo: Service

Gestiona operaciones relacionadas con la búsqueda y almacenamiento de destinos.

## TipoFrecuencia
* Estereotipo: Enum

Enumera opciones de frecuencia para las notificaciones.

## Rol
* Estereotipo: Enum

Define los roles posibles de un usuario (ej. administrador, usuario).
