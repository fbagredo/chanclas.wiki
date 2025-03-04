# Procesamiento de pago eficiente

"Como cliente, quiero que el pago se procese en menos de 1 segundo para completar mi compra sin frustración."

# Soporte de alta concurrencia en pedidos

"Como administrador, quiero que la plataforma soporte hasta 500 pedidos simultáneos sin degradación en el rendimiento para garantizar la estabilidad en días de alta demanda."

# Notificaciones sin retraso

"Como cliente, quiero recibir la confirmación de mi pedido en menos de 5 segundos después del pago para estar seguro de que mi compra fue exitosa."

Ejemplo: Black Friday con Kafka
🔹 Escenario:

Miles de usuarios comprando al mismo tiempo.
La API recibe picos de tráfico.
Kafka mantiene los eventos en cola sin sobrecargar los microservicios.
🔹 Beneficio del Event-Driven Architecture

"Si el ERP no responde por alta demanda, Kafka mantiene los eventos en cola hasta que pueda procesarlos, garantizando que ningún pedido se pierda."

