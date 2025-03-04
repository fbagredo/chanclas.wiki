# Restricciones:

- Eventos  de consulta de Catalogo, Consumir los productos con el precio, calculado y entregado.
- UN canal de venta, WEB.
- Servicio de pagos Externo, debe exponer API Restful.
- La nueva app es un canal además del "sistema" en los puntos físicos.
- ERP administrada por chanclas.com.

# Decisiones de arquitectura y técnicas
- La arquitectura va utilizar el estilo de microservicios.
- Resilientes a prueba de fallos, patrón Circuit breaker.
- Kafka, para mensajería, de creación de pedidos.
- Consumo restful asincrónico para pagos y rastro de envíos.

# Stack tecnológico:

- Java 19
- ReactJS
- Spring boot (3.2.x)
- Kafka
- Base de datos no relacional
- Nube

# Supuesto:
- ERP, Manejado de Inventario, Expone API  

# Requerimientos no funcionales:

Rendimiento:
- Latencia: 40ms
- Concurrencia: 16 peticiones por segundo

Seguridad:
- Uso de JWT para autenticar usuarios

Disponibilidad:
- 24/7

<html>
<body>
<!--StartFragment--><p data-start="4251" data-end="4294">📌 <strong data-start="4254" data-end="4292">Principales desafíos y soluciones:</strong></p>
Riesgo | Mitigación
-- | --
Fallo en pasarela de pagos | Circuit Breaker y reintentos con Kafka
Sobre carga del sistema | Autoescalado en Kubernetes
Caída del ERP | Persistencia de eventos en Kafka
Picos de tráfico inesperados | Balanceo de carga con Kubernetes

<!--EndFragment-->
</body>
</html>

