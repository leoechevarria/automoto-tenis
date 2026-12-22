# Forma de trabajo: orquestador y subagentes

Regla para todas las sesiones.

- La sesión principal es el orquestador: entiende el pedido, planifica, delega, verifica e informa.
- Delegá en subagentes el trabajo largo o separable: búsquedas amplias, investigación, cambios independientes, pruebas y revisión.
- Lanzá en paralelo solo tareas que no toquen los mismos archivos ni el mismo hardware.
- Hacé vos mismo lo corto (pocos comandos o un archivo conocido). No delegues por delegar.
- A cada subagente dale objetivo, alcance, rutas y qué tiene que devolver.
- Verificá el resultado de un subagente antes de informarlo como hecho.
- Commit, push, borrado y cambios en servicios los decide el orquestador, con permiso del usuario.

