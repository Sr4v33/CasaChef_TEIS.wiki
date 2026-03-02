## 1. Justificación de la Estructura de Carpetas

El proyecto sigue **Arquitectura Hexagonal** (también llamada Ports & Adapters), adaptada a Django. Cada módulo (`users`, `dishes`, `orders`, `payments`, `production`, `cart`) se organiza en cuatro capas internas:

```
apps/<modulo>/
├── domain/
│   ├── entities/        # Clases de dominio puras (sin dependencia de Django)
│   ├── ports/           # Interfaces (ABCs) que definen contratos hacia el exterior
│   └── exceptions.py    # Excepciones de negocio propias del módulo
│
├── application/
│   └── services/        # Casos de uso. Orquestan dominio + repositorios + notifiers
│
├── infrastructure/
│   ├── models/          # Modelos Django (ORM). Solo existen en esta capa
│   ├── repositories/    # Implementan los ports de dominio usando el ORM
│   ├── mappers/         # Traducen entre entidades de dominio y modelos Django
│   └── factories/       # Crean dependencias externas (notifiers, procesadores de pago)
│
└── presentation/
    └── api/
        ├── serializers.py  # Validación de entrada y serialización de salida (DRF)
        ├── views.py         # APIViews: solo coordinan HTTP ↔ servicio, sin lógica
        └── urls.py
```

**¿Por qué esta estructura?**

| Decisión | Justificación |
|---|---|
| `domain/` sin imports de Django | Permite testear reglas de negocio sin levantar el framework |
| `ports/` como ABCs | Inversión de dependencias (DIP): el dominio no conoce la infraestructura |
| `services/` como único punto de lógica de aplicación | SRP: las vistas solo hablan HTTP; los servicios orquestan |
| `repositories/` implementan los ports | Permite cambiar de ORM (o base de datos) sin tocar el dominio |
| `factories/` para dependencias externas | OCP: agregar un nuevo proveedor de pago no requiere modificar servicios ni vistas |

---

## 2. Diagrama de Secuencia — Flujo más complejo: `POST /api/orders/`

Este es el flujo de mayor complejidad del sistema porque involucra validación de dominio, reserva atómica de producción, persistencia y notificación.

```mermaid
sequenceDiagram
    actor Cliente
    participant View as OrderCreateView
    participant Service as OrderService
    participant Builder as OrderBuilder
    participant ProdRepo as DjangoProductionRepository
    participant OrderRepo as DjangoOrderRepository
    participant Notifier as NotifierFactory / Notifier

    Cliente->>View: POST /api/orders/ {items, address, date}
    View->>View: Validar con CreateOrderSerializer
    View->>Service: create_order(user, data)

    Service->>Builder: for_user(user.id)
    Service->>Builder: with_items(data["items"])
    Service->>Builder: to_address(data["address"])
    Service->>Builder: for_date(data["date"])
    Service->>Builder: orderNumber()
    Service->>Builder: build()

    Note over Builder,ProdRepo: Dentro de transaction.atomic()
    Builder->>ProdRepo: check_and_reserve(dish_id, date, qty) [por cada ítem]
    alt Stock insuficiente
        ProdRepo-->>Builder: raise InsufficientProductionStock
        Builder-->>View: 409 Conflict
    end
    Builder-->>Service: OrderEntity (validada y con producción reservada)

    Service->>OrderRepo: save(order_entity)
    OrderRepo-->>Service: order_id

    Service->>Notifier: send_order_confirmation(order_id)
    Service-->>View: order_id

    View-->>Cliente: 201 Created {"order_id": ...}
```

**Decisiones clave del flujo:**
- La reserva de producción y el guardado de la orden ocurren dentro de `transaction.atomic()`, garantizando consistencia: si falla cualquiera de los dos, se revierte todo.
- El `OrderBuilder` centraliza la validación y construcción de la entidad, evitando que `OrderService` acumule responsabilidades.
- La notificación se envía **fuera** de la transacción para no bloquearla en caso de fallo del notifier.

---

## 3. Preparación para API Gateway

### Visión de escalabilidad

La arquitectura actual está diseñada para que cada módulo (`users`, `orders`, `payments`, `production`, `dishes`) pueda extraerse como un **microservicio independiente** sin modificar el dominio ni los contratos de API. Esto es posible por tres razones:

**3.1 URLs independientes por módulo**

Cada app expone su propio prefijo de rutas:

```
/api/users/       →  apps.users
/api/orders/      →  apps.orders
/api/payments/    →  apps.payments
/api/production/  →  apps.production
/api/products/    →  apps.dishes
/api/cart/        →  apps.cart
```

Un API Gateway (Kong, AWS API Gateway, Nginx) puede enrutar cada prefijo a un servicio distinto sin cambiar ningún cliente.

**3.2 Ports como contratos de integración**

Los puertos (`OrderRepository`, `PaymentProcessorPort`, `ProductionRepository`) son interfaces abstractas. Hoy los implementan repositorios Django, pero en un escenario de microservicios pueden ser reemplazados por **clientes HTTP** que consumen otros servicios, sin tocar el dominio:

```
# Hoy:
OrderService(order_repo=DjangoOrderRepository(), ...)

# Mañana (microservicios):
OrderService(order_repo=HttpOrderRepositoryClient(base_url="http://orders-svc"), ...)
```

**3.3 Factories controladas por entorno**

`PaymentFactory` y `NotifierFactory` seleccionan su implementación por variables de entorno (`PAYMENT_PROVIDER`, `ENV_TYPE`). En un despliegue con API Gateway, estas variables se inyectan por servicio, permitiendo que cada instancia use el proveedor correcto sin cambiar código:

```
# Servicio payments en producción:
PAYMENT_PROVIDER=BANK
ENV_TYPE=PROD

# Servicio payments en staging:
PAYMENT_PROVIDER=MOCK
ENV_TYPE=DEV
```

**3.4 Autenticación centralizable en el Gateway**

Las vistas usan `IsAuthenticated` de DRF, que valida el token en cada servicio. Al escalar, el Gateway puede asumir la validación del JWT y pasar el `user_id` como header (`X-User-Id`), eliminando la dependencia de Django Auth en cada microservicio.

---

## 4. Patrones Creacionales implementados

### Builder — `OrderBuilder`

**Ubicación:** `apps/orders/domain/builders/order_builder.py`

Se usa para construir `OrderEntity`, la entidad más compleja del sistema. El Builder permite:
- Configurar la orden paso a paso con una interfaz fluida (`for_user().with_items().for_date().build()`)
- Centralizar las validaciones requeridas antes de construir
- Coordinar la reserva de producción como parte del proceso de construcción
- Mantener `OrderService` limpio de detalles de construcción

### Factory — `NotifierFactory` y `PaymentFactory`

**Ubicación:** `apps/orders/infrastructure/factories/notifier_factory.py` y `apps/payments/infrastructure/factories/payment_factory.py`

Ambas factories seleccionan la implementación concreta por variable de entorno:
- `NotifierFactory`: devuelve `ConsoleNotifier` (DEV) o `EmailNotifier` (PROD)
- `PaymentFactory`: devuelve `MockPaymentProcessor` (MOCK) o `BankPaymentProcessor` (BANK)

Esto cumple el **Principio Abierto/Cerrado**: agregar un nuevo proveedor (ej. Stripe) solo requiere crear una nueva clase e incorporarla en la factory, sin modificar servicios ni vistas.
