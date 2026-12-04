# lab-microservicios

Práctica de Laboratorio 3: Diseño y Simulación de Microservicios en Entorno Cloud (Codespaces).

Dos microservicios en Python (solo librería estándar) que se comunican por HTTP:

- `tareas_service.py` (puerto 8001): `GET /tareas` y `POST /tareas`. Al crear una tarea avisa al servicio de notificaciones.
- `notif_service.py` (puerto 8002): `POST /notificar` y `GET /notificaciones`.

## Cómo correrlo (y qué captura sacar en cada paso)

1. **Captura 1.** En la terminal de Codespaces:
   ```bash
   mkdir -p lab-microservicios   # si abriste el Codespace desde este repo, ya estás en la carpeta
   cd lab-microservicios
   pwd
   ```
2. **Captura 2.** Abre `notif_service.py` en el editor.
3. **Captura 3.** Abre `tareas_service.py` en el editor.
4. **Captura 4.** Terminal 1: `python3 notif_service.py`. Terminal 2 (ícono +): `python3 tareas_service.py`. Captura las dos terminales con el mensaje "escuchando en...".
5. **Captura 5.** Terminal 3:
   ```bash
   curl -X POST http://127.0.0.1:8001/tareas -H "Content-Type: application/json" -d '{"titulo": "Configurar pipeline CI"}'
   curl http://127.0.0.1:8001/tareas
   curl http://127.0.0.1:8002/notificaciones
   ```
6. **Captura 6.** En la Terminal 1 presiona Ctrl+C. En la Terminal 3:
   ```bash
   curl -X POST http://127.0.0.1:8001/tareas -H "Content-Type: application/json" -d '{"titulo": "Revisar logs"}'
   curl http://127.0.0.1:8001/tareas
   ```
   Debe salir `"notificacion": "error: <urlopen error [Errno 111] Connection refused>"`.
