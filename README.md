# Gestor de Tareas (CRUD con Flask y SQLite)

Aplicación web de gestión de tareas con autenticación y operaciones CRUD sobre API REST, acompañada de pruebas automatizadas con Selenium.

## Requisitos
- Python 3.10 o superior
- Google Chrome

## Instalación y ejecución
1. Instalar dependencias:
   ```bash
   pip install -r requirements.txt
   ```
2. Ejecutar la aplicación:
   ```bash
   python app.py
   ```
3. Abrir `http://127.0.0.1:5000` en el navegador.

## Pruebas automatizadas (Selenium)
Para correr la suite completa (19 pruebas con Chrome visible, capturas por escenario y reporte HTML):
```bash
pytest
```
En PowerShell, si usas Python de Microsoft Store:
```powershell
python3 -m pytest
```
- Reporte HTML generado: `reports/report.html`
- Capturas de pantalla: `reports/screenshots/`

## Historias de Usuario (Jira)
Tablero: https://orlandoe.atlassian.net/jira/software/projects/SCRUM/boards/1

| Clave | Historia de Usuario | Archivo de prueba |
| --- | --- | --- |
| [SCRUM-5](https://orlandoe.atlassian.net/browse/SCRUM-5) | HU-05: Registro de usuario | `tests/test_hu01_register.py` |
| [SCRUM-6](https://orlandoe.atlassian.net/browse/SCRUM-6) | HU-06: Inicio y cierre de sesión | `tests/test_hu02_login.py` |
| [SCRUM-7](https://orlandoe.atlassian.net/browse/SCRUM-7) | HU-07: Crear nueva tarea | `tests/test_hu03_create_task.py` |
| [SCRUM-8](https://orlandoe.atlassian.net/browse/SCRUM-8) | HU-08: Listar y filtrar tareas | `tests/test_hu04_list_filter_tasks.py` |
| [SCRUM-9](https://orlandoe.atlassian.net/browse/SCRUM-9) | HU-09: Actualizar tarea y cambiar estado | `tests/test_hu05_update_task.py` |
| [SCRUM-10](https://orlandoe.atlassian.net/browse/SCRUM-10) | HU-10: Eliminar tarea con confirmación | `tests/test_hu06_delete_task.py` |
