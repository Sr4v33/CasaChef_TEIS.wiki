# Módulo: Procesamiento de Pedidos 

**Problema:** La creación de pedidos implicaba validar la disponibilidad de platos, gestionar la reserva de inventario en tiempo real y enviar confirmaciones, tareas que se encontraban mezcladas y acopladas dentro de la lógica de la vista.


**Solución Arquitectónica:**

- **Service Layer:** Se creó OrderService para orquestar el flujo completo del caso de uso, separando la lógica de aplicación de la infraestructura.

- **Factory:** NotifierFactory decide dinámicamente si enviar correos electrónicos reales o imprimir en la consola de desarrollo (MOCK), dependiendo de la variable de entorno ENV_TYPE.

- **Builder:** OrderBuilder permite construir el pedido de manera incremental (Fluent Interface), garantizando que el objeto sea válido y cuente con existencias reservadas antes de ser persistido.

## Snippet Clave:

```
#apps/orders/services.py
def create_order(self, user, data) -> int:
    # El Builder construye la entidad y valida disponibilidad
    order_entity = (OrderBuilder(self._production_repo)
        .for_user(user.id)
        .with_items(data["items"]) 
        .to_address(data["address"])
        .for_date(data["date"])
        .build())

    # El Repositorio persiste y la Factory gestiona la notificación
    order_id = self._order_repo.save(order_entity)
    self._notifier.send_order_confirmation(order_id)

    return order_id
```