# Learning — La hora del evento 6008 no es la hora del cuelgue

- [Error] Diagnosticando un cuelgue duro del anfitrión, reporté al dueño la hora del cuelgue tomada del evento 6008 ("apagado inesperado a las 04:57") y concluí que el sistema estaba ocioso.
- [Causa raíz] El 6008 registra el último heartbeat guardado, no el instante del cuelgue. Los logs de Docker Desktop (`%LOCALAPPDATA%\Docker\log\vm\init.log*`) siguieron escribiendo hasta las 05:19:30, con 89 contenedores de Testcontainers vivos y carga sostenida. El "ocioso" era falso, y cambiaba la lectura (detonante = carga en el hipervisor).
- [Solución] Ante un cuelgue sin bugcheck, acota la hora real con un proceso que escriba sin parar (logs de Docker, de apps, LastWriteTime de archivos rotados) antes de afirmar hora o carga. Pregunta al dueño qué corría: su "solo Claude Code y Docker" fue lo que abrió la pista.
