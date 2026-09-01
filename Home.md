# ActivityUml

Repositorio con ejercicios de diagramas de clases UML desarrollados como práctica del curso.

## Autores

| Nombre              | Código de estudiante |
|---------------------|-----------------------|
| Jhon Olivera        | 2220241070            |
| Sebastian Rodriguez | 2220241004            |

## Contenido

Este repositorio contiene dos ejercicios de diseño de clases:

### 1. Sistema de Pedidos y Pagos

Modela un sistema de comercio con las siguientes relaciones principales:

- **Usuario** es la clase base, extendida por **Cliente** y **Administrador**.
- Un **Cliente** puede realizar múltiples **Pedidos** (1 a 0..*).
- Cada **Pedido** se compone de varios **DetallePedido** (composición), y cada detalle referencia un **Producto**.
- El **Catálogo** agrupa los **Productos** disponibles (composición 1 a 0..*).
- Cada **Pedido** genera un **Pago**, que se procesa mediante distintos métodos definidos por la interfaz **MetodoPago** (implementada por **TarjetaCredito**, **Paypal** y **TransferenciaBancaria**).

### 2. Sistema de Simulación de Robots

Modela un entorno de simulación con las siguientes relaciones:

- Un **Equipo** agrupa varios **Robot** (composición 1 a 0..*).
- Cada **Robot** tiene una **Coordenada**, una **Orientacion** (enumeración: NORTE, SUR, ESTE, OESTE) y puede tener varios **Sensor** asociados.
- Un **Robot** puede tener asignadas varias **Tarea**.
- El **Escenario** contiene **Equipos**, **Robots** y **Obstaculos**, delimitado por coordenadas de esquina inferior y superior.
- La clase **Sistema** coordina la asignación de tareas a los robots dentro de los escenarios.

## Diagramas

Consulta el menú lateral (sidebar) para ver los diagramas completos de cada sistema.