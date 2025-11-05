## Actualizaciones de la Entrega 2

A continuación, se detallan los cambios, correcciones y nuevas funcionalidades implementadas para este entregable, siguiendo la retroalimentación del docente y los requisitos de la entrega.

---

### 1. Diagramas de Arquitectura y Clases

Ambos diagramas han sido actualizados para reflejar el estado actual del proyecto:

* **Diagrama de Arquitectura:** Actualizado para incluir los nuevos servicios de integración. Muestra gráficamente cómo nuestra aplicación interactúa con APIs externas (la API de tasas de cambio y la API del equipo precedente) y cómo provee su propia API para el equipo siguiente.
* **Diagrama de Clases:** Sincronizado con el código base. Se incluyen las nuevas clases de servicio.

---

### 2. Correcciones de Retroalimentación

Se implementaron las siguientes correcciones indicadas por el docente:

* **Lógica de Stock:** Se corrigió el flujo de inventario. El stock de un producto **ya no se descuenta al añadirlo al carrito**. Ahora, el stock solo se consume exitosamente cuando la orden es **procesada y confirmada** (simulación de pago).
* **Usabilidad del Carrito:** Se mejoró la interfaz de usuario en la página del carrito, ajustando la **distancia y alineación de los botones** (ej. "Eliminar", "Actualizar") para evitar clics accidentales y mejorar la legibilidad.

---

### 3. Implementación de Servicios (APIs)

Se completó el ciclo de consumo y provisión de APIs:

* **Provisión de API Propia:** Se desarrolló y desplegó un *endpoint* de API (en `/api/productos/`) que expone el listado de productos de AntioMarket en formato JSON, listo para ser consumido por el equipo siguiente.
* **Consumo de API Aliada:** Se creó la vista `/productos-aliados/`, la cual consume la API del equipo precedente. Esta implementación utiliza una capa de servicio (`IntegrationsService`) que gestiona la llamada, el manejo de errores y el **cacheo de la respuesta** para mejorar el rendimiento.
* **Consumo de API Externa (Terceros):** Se integró una API de tasas de cambio (ExchangeRate-API). Esta se utiliza en la página de detalle del producto para mostrar un precio de referencia en dólares (USD) junto al precio principal en COP, ofreciendo un contexto financiero adicional.