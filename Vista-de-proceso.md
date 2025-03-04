


![sequence_diagram_updated drawio](https://github.com/user-attachments/assets/9f362f9c-8bfe-4c96-aafb-e7787964ed11)
[zoom](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&dark=auto#G1cURE3-69cHcv8iOqxSJ7SemWzobuJK14#%7B%22pageId%22%3A%22sequenceDiagram%22%7D)

- En verde, Servicios a desarrollar nuevos
- En morado, API Restful expuestos en aplicaciones externas

Optimización del rendimiento con eventos

"Con Kafka, eliminamos esperas innecesarias. Mientras un servicio procesa una acción, los demás avanzan sin bloqueos, reduciendo latencia y mejorando escalabilidad."

🔹 Manejo de fallos con Kafka y Circuit Breaker

"Si el servicio de pagos falla, Kafka reintentará un evento de fallo. Esto permite procesar pedidos pendientes sin perder información."

