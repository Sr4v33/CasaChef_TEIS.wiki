# Matriz de Decisión - Estrangulamiento de Módulos

Se evaluaron diferentes módulos del sistema para determinar cuál es el mejor candidato para aplicar el patrón Strangler Fig.

| Módulo   | Complejidad | Impacto en el sistema | Riesgo | Candidato |
|----------|------------|----------------------|--------|----------|
| Pagos    | Alta       | Alto                 | Medio  |  Sí     |
| Usuarios | Media      | Alto                 | Alto   |  No     |
| Pedidos  | Media      | Medio                | Medio  |  No     |

## Justificación

El módulo de **Pagos** fue seleccionado como candidato a estrangular debido a:

- Su **alto impacto** en el sistema.
- Es un proceso relativamente **independiente**, lo que facilita su desacoplamiento.
- Permite validar la arquitectura de microservicios sin afectar módulos críticos como usuarios.

Por esta razón, se implementó como un microservicio utilizando Flask.

# Arquitectura del Sistema

## Descripción General

Se implementó una arquitectura basada en microservicios, donde:

- **Django** actúa como sistema principal (monolito).
- **Flask** se utiliza como microservicio para el módulo de pagos.
- **Nginx** funciona como proxy reverso, enroutando las solicitudes.
- **SQLite** como base de datos.

---

## Flujo de la aplicación

Cliente → Nginx → Django / Flask

---

## Enrutamiento

- Las solicitudes generales son manejadas por **Django**.
- Las solicitudes relacionadas con pagos (`/api/v2/payments/`) son redirigidas al microservicio en **Flask**.

---

## Impacto en el sistema

La implementación de este microservicio permite desacoplar el módulo de pagos del sistema principal, facilitando su mantenimiento y evolución independiente.

Además, mejora la escalabilidad del sistema, ya que el microservicio puede ser desplegado y gestionado de forma autónoma sin afectar el resto de la aplicación.

Este enfoque también reduce riesgos al permitir migraciones progresivas mediante el patrón Strangler Fig.

## Diagrama de Arquitectura

```text
        Cliente
           ↓
        Nginx
       ↙     ↘
   Django    Flask
                ↓
             SQLite
