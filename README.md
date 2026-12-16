# Lumen · Vault Agent Registry

> **En profundidad.** Este laboratorio entra en el detalle de la configuración, notebook a notebook, y acompaña al
> [artículo de merchan.info](https://merchan.info/es/articulos/vault-agent-registry/). La primera aproximación, con una
> demo completa, está en [Agentic_IAM_Vault](https://github.com/jm-merchan/Agentic_IAM_Vault).

La serie reúne diez notebooks y un portal bilingüe para explorar las decisiones de Vault. Alice prepara solicitudes, Bob consulta sus datos protegidos y un Validador independiente aprueba por CIBA. El instalador usa las mismas celdas que el recorrido manual. El entorno de esta entrega es macOS con Podman, un perfil Minikube exclusivo y acceso directo a OpenAI.

## Arranque

Desde este directorio puedes revisar el plan, comprobar los requisitos y desplegar la serie.

```bash
./demo.sh start --dry-run
./demo.sh check
./demo.sh start --provider openai --llm-mode openai=direct --mcp-mode off
./demo.sh verify --provider openai
```

`./demo.sh` y `./demo.sh up` también arrancan el entorno. Abre el [portal](http://localhost:28088/) y entra con Alice o Bob. El [laboratorio](http://localhost:28088/laboratorio) reúne las pruebas y permite abrir sus trazas. Para la [aprobación CIBA](http://localhost:28088/laboratorio?caso=ciba), Alice necesita una solicitud propia guardada y el Validador confirma en Verify la referencia que ve en el portal.

## Requisitos

Todo lo que la serie necesita está en esta sección. El repositorio no depende de ningún otro proyecto ni de rutas de tu equipo: los notebooks y el lanzador solo leen esta carpeta y el directorio privado `~/.local/state/vault-agentic-serie` (o `$XDG_STATE_HOME/vault-agentic-serie`). `./demo.sh check` comprueba las herramientas, las entradas privadas y el acceso a Verify antes de desplegar nada.

**Equipo.** macOS, porque el portal se mantiene con launchd. Minikube arranca con el driver Podman, 4 GB de memoria y 2 CPU. Deben estar libres los puertos locales 28443 (Vault), 23306 (MySQL), 28088 (portal) y 29876 (callback de `oauth2c`), además del 28888 si abres Jupyter Lab. Hace falta salida a internet hacia el tenant de Verify, la API de OpenAI, `container-registry.oracle.com` y los repositorios de los que se descargan charts, imágenes y paquetes. Vault se instala con el chart oficial de HashiCorp y la imagen `josemerchan/vault-xai:2.2.0-ent` de Docker Hub, que es Vault Enterprise 2.2.0 con el plugin xAI que usará el siguiente artículo de la serie; MySQL usa la imagen `mysql/enterprise-server` 8.3.0 del registro de Oracle.

**Herramientas en el `PATH`.**

| Herramienta | Para qué se usa | Versión |
| --- | --- | --- |
| Podman, con su servicio en ejecución | Driver de Minikube y login en el registro de Oracle | |
| Minikube y kubectl | Clúster del perfil `vault-agentic-serie` | |
| Helm | Instalación de Vault | 4.x; el lanzador rechaza otra |
| Vault CLI | Configuración y consultas en todos los notebooks | |
| uv | Crea los entornos de Python 3.12 del directorio privado | |
| Node y npm | Compilación del portal (Astro 7) | Node 22.23.4 o posterior |
| jq, OpenSSL y curl | Llamadas a las API, certificados y lectura de JSON | |
| oauth2c | Logins de Alice y Bob en el 02 y el 03 | Referencia 1.21.1 (`brew install cloudentity/tap/oauth2c`) |
| python3 | Lanzador `./demo.sh` | 3.9 o posterior |

El lanzador comprueba también `bash`, `lsof`, `rsync`, `perl`, `launchctl` y `uuidgen`, que macOS ya incluye.

**Lo que no hay que instalar.** El cliente `mysql` se ejecuta dentro del pod de MySQL. Jupyter, el kernel Bash y el kernel **Python · Vault Agentic** se crean con `uv` en `venv` y `venv-agente`, dentro del directorio privado: lo hacen `./demo.sh start` o las celdas del 01, el 04 y el 05. Esas mismas celdas instalan los paquetes de Python con versión fijada (`deepagents`, `langchain-openai`, `pymysql`, `playwright` con su Chromium, `fastapi`, `uvicorn` y `PyJWT`) y `npm ci` instala los del portal a partir de `package-lock.json`.

**Cuentas, licencias y entradas privadas.** Todas se indican en el `.env` privado, cuya plantilla es `.env.example`, o como archivos en el directorio privado.

| Qué necesitas | Cómo se indica | Notas |
| --- | --- | --- |
| Licencia de Vault Enterprise con KMIP y Transform | `vault.hclic` o `VAULT_LICENSE` | |
| Cuenta de Oracle con acceso a la imagen `mysql/enterprise-server` | `oracle.json` (`podman login --authfile`) o `ORACLE_REG_EMAIL` y `ORACLE_REG_PASSWORD` | |
| Tenant de IBM Verify y un cliente administrativo | `VERIFY_TENANT`, `VERIFY_ADMIN_CLIENT_ID` y `VERIFY_ADMIN_CLIENT_SECRET` | El cliente gestiona aplicaciones OIDC, clientes STS, usuarios y grupos estándar, contraseñas y asignaciones, y consulta tipos RAR. Si el tenant no tiene `vault:path_access`, necesita además permiso para crearlo. |
| Validador CIBA: una cuenta de Verify existente y activa, distinta de Alice y Bob | `CIBA_VALIDADOR_SCIM`, `CIBA_VALIDADOR_CORREO` y `CIBA_VALIDADOR_REALM` | Solo interviene en el 10, pero `check` y `start` la exigen. Recibe un correo real de aprobación. |
| Clave de OpenAI | `OPENAI_API_KEY`, o bien `OPENAI_PROJECT_ID` y `OPENAI_ADMIN_API_KEY` | Se usa desde el 04. El modelo por defecto es `gpt-4.1-mini`; `SERIE_OPENAI_MODEL` lo cambia. |

Si sigues los notebooks a mano, sin el lanzador, los requisitos son los mismos: el 01 comprueba `vault.hclic` y `oracle.json`, el 02 carga las variables `VERIFY_*` del `.env` privado o las pide en la terminal, y el 04 pide la clave de OpenAI si no la encuentra.

## Primera instalación

Empieza por cubrir los [requisitos](#requisitos). El notebook 01 detalla el acceso a la imagen MySQL Enterprise y la licencia Vault Enterprise con KMIP y Transform.

El lanzador lee `.env` en la carpeta del proyecto cuando existe. El archivo local de este laboratorio carga los valores privados desde fuera de Google Drive. Git ignora `.env` y permite versionar `.env.example`. Si falta el archivo del proyecto, el lanzador lee directamente el del directorio privado. Ambos archivos admiten permisos `0600` o `0400`. Si ya tienes configurado el laboratorio, puedes pasar a `./demo.sh check`.

```bash
umask 077
serie_dir="${XDG_STATE_HOME:-$HOME/.local/state}/vault-agentic-serie"
mkdir -p "$serie_dir"
test -e "$serie_dir/.env" || install -m 600 .env.example "$serie_dir/.env"
```

- **IBM Verify.** Completa las tres variables `VERIFY_*` para el tenant y su cliente administrativo. Los notebooks crean clientes propios, dos cuentas de laboratorio y sus grupos. El Validador CIBA se identifica por el ID SCIM, el correo y el realm de una cuenta federada existente. Un nombre de recurso que ya pertenezca a otra instalación detiene el aprovisionamiento.
- **Vault y Oracle.** Puedes preparar `vault.hclic` y `oracle.json` como en el [notebook 01](01-vault-y-mysql.ipynb) o indicar `VAULT_LICENSE`, `ORACLE_REG_EMAIL` y `ORACLE_REG_PASSWORD` en la configuración privada.
- **OpenAI.** Se reutiliza `openai-serie.json`. En una instalación nueva, `OPENAI_API_KEY` permite importar una clave de proyecto. Con `OPENAI_PROJECT_ID` y `OPENAI_ADMIN_API_KEY`, `./demo.sh prepare-openai` prepara una cuenta exclusiva de inferencia. Tras preparar la clave puedes retirar la credencial administrativa de la configuración. `start` prepara estos requisitos cuando faltan.

| Acción | Qué comprueba o cambia |
| --- | --- |
| `start`, `up` | Aprovisionan Vault, MySQL con KMIP, Verify, los agentes, las ACL y los laboratorios. Compilan el portal, lo arrancan con launchd y prueban el despliegue. Al republicar el proceso se cierran sus sesiones web. |
| `check`, `status` | `check` comprueba herramientas, entradas, aislamiento y acceso a Verify. `status` identifica los procesos que sirven los puertos. |
| `verify --provider openai` | Comprueba los dos idiomas del portal, el keyring de MySQL, el cifrado de las tablas, las identidades y el 200/403 de Vault con sus eventos de auditoría. Lee el catálogo con una credencial SQL temporal, la revoca y hace una inferencia real de pocos tokens. También ejecuta las pruebas del portal. |
| `blocks`, `block`, `unblock` | Consultan o modifican los controles de Vault del notebook 10. Los recursos disponibles son `database-read`, `database-write` y `decrypt`. Por ejemplo, `./demo.sh block decrypt` y `./demo.sh unblock decrypt`. |
| `stop` | Detiene el portal y sus dos túneles. Conserva el clúster, las solicitudes y Verify. |
| `delete --dry-run`, `remove --dry-run` | Muestran el perfil, los pods y los PVC de Vault y MySQL, los procesos locales y los recursos de Verify que se retirarían. |
| `delete`, `remove` | Detienen el portal y sus túneles, eliminan los recursos propios de Verify y ejecutan `minikube delete -p vault-agentic-serie`. Se eliminan el clúster de la serie, sus pods y sus volúmenes locales, incluidas las solicitudes de MySQL y la auditoría de Vault. Se conservan el Validador real, el tipo RAR compartido, la cuenta OpenAI, las entradas privadas para reinstalar y los informes. |

La sintaxis de proveedores y rutas sigue a la demo de referencia. Esta entrega admite `--provider auto|openai`, `--llm-mode openai=direct` y `--mcp-mode off`. `./demo.sh --help` muestra las acciones y `./demo.sh start --help` detalla los flags.

## Ejecutar los notebooks 05–10

Completa el 04, selecciona **Python · Vault Agentic** en Cursor o Jupyter y pulsa **Ejecutar todo** en cada notebook, en orden. Las celdas `%%bash_lab` conservan las variables y funciones en una sesión Bash privada. Los logins de Alice y Bob, las pruebas del portal y los resultados de Vault se siguen desde las celdas.

El 05 reutiliza el portal activo. Elige `republicar = True` para recompilarlo y reiniciarlo. El 10 arranca en modo `preparar`. Cambia `modo_ciba` a `portal` para pedir aprobación sobre una solicitud de Alice, o a `protocolo` para seguir el intercambio OAuth directamente. En ambos casos, el Validador toma la decisión desde el correo de Verify.

## Estado y diagnóstico

El perfil es `vault-agentic-serie`. Vault escucha en `127.0.0.1:28443`, MySQL en `127.0.0.1:23306` y el portal en `127.0.0.1:28088`. El 02 y el 03 usan el callback local `29876`. El 04, el 07 y el 08 recogen ese callback dentro del navegador del notebook. El 05, el 09 y el 10 inician sesión a través del portal en `28088`. Jupyter puede abrirse en `28888`. El instalador usa el kubeconfig privado y no cambia el contexto de la demo de referencia.

`last-run.json` y `reports/` registran las fases terminadas en el directorio privado. `logs/` contiene el diagnóstico por ejecución. Tras una interrupción recupera la conexión y repite `./demo.sh start`. El instalador vuelve a comprobar los recursos y sus identificadores. Las celdas de login, inferencia interactiva, envío de correo CIBA y modificación temporal de identidades siguen siendo ejercicios explícitos en los notebooks.
