# Memoria Completa de Cambios y Funcionalidades: NanoFiles P2P
## Asignatura: Redes de Comunicación - Universidad de Murcia (Curso 25-26)

Este documento recoge **todos los cambios implementados en el código con respecto al esqueleto inicial de la práctica**, cubriendo tanto la implementación de los boletines base del proyecto (Boletines 1 al 8) como las cuatro funcionalidades ampliadas obligatorias para la Convocatoria III / Extraordinaria.

---

## Índice
1. [Arquitectura General del Sistema NanoFiles](#1-arquitectura-general-del-sistema-nanofiles)
2. [Evolución del Proyecto: De la Base a la Versión Final](#2-evolución-del-proyecto-de-la-base-a-la-versión-final)
3. [Cambios de la Práctica Base (Boletines 1 al 8)](#3-cambios-de-la-práctica-base-boletines-1-al-8)
   - [3.1. Comunicación UDP con el Directorio (Boletines 2, 3 y 4)](#31-comunicación-udp-con-el-directorio-boletines-2-3-y-4)
   - [3.2. Autómata de Estados del Shell (Boletín 5)](#32-autómata-de-estados-del-shell-boletín-5)
   - [3.3. Protocolo Binario P2P sobre TCP (Boletín 6)](#33-protocolo-binario-p2p-sobre-tcp-boletín-6)
   - [3.4. Servidor de Ficheros TCP y Concurrencia (Boletines 7 y 8)](#34-servidor-de-ficheros-tcp-y-concurrencia-boletines-7-y-8)
4. [Ampliaciones Obligatorias de la Convocatoria III / Extraordinaria](#4-ampliaciones-obligatorias-de-la-convocatoria-iii--extraordinaria)
   - [4.1. Requisito 1: Comando `quit` y desregistro garantizado en el directorio](#41-requisito-1-comando-quit-y-desregistro-garantizado-en-el-directorio)
   - [4.2. Requisito 2: Comando `peerdl *` con descarga secuencial round-robin y resumen de acciones](#42-requisito-2-comando-peerdl--con-descarga-secuencial-round-robin-y-resumen-de-acciones)
   - [4.3. Requisito 3: Tamaño de fragmento variable mediante `serve N`](#43-requisito-3-tamaño-de-fragmento-variable-mediante-serve-n)
   - [4.4. Requisito 4: Comando `whohas <filename_substring>` con detección de colisiones](#44-requisito-4-comando-whohas-filename_substring-con-detección-de-colisiones)
5. [Matriz Comparativa de Archivos Modificados](#5-matriz-comparativa-de-archivos-modificados)
6. [Guía de Compilación, Ejecución y Pruebas](#6-guía-de-compilación-ejecución-y-pruebas)

---

## 1. Arquitectura General del Sistema NanoFiles

El sistema NanoFiles es una red híbrida P2P compuesta por:
- **Servidor de Directorio Centralizado (UDP, puerto 6868)**:
  - Gestiona el censo de peers que están sirviendo ficheros activamente (`registeredPeers`).
  - Mantiene un catálogo de ficheros disponibles directamente en el directorio (`directoryFiles`, carpeta configurable mediante `-dir <ruta>`, por defecto `dir-shared`).
  - Simula pérdida de datagramas mediante `-loss <probability>` usando `receiveDatagram()`.
  - Protocolo basado en datagramas UDP con mensajes ASCII en formato `campo:valor` (codificados en UTF-8).
- **Peers / Clientes NanoFiles (Shell interactivo)**:
  - Actúan como **clientes UDP** frente al Directorio para publicar su presencia, consultar peers y listar ficheros.
  - Actúan como **servidores TCP multihilo** para compartir su carpeta local (`nf-shared`) sirviendo fragmentos de ficheros a otros pares.
  - Actúan como **clientes TCP** para descargar ficheros o fragmentos de ficheros desde otros peers hacia su carpeta compartida local (`NanoFiles.sharedDirname`, evitando colisiones mediante sufijos `.1`, `.2`, ...).

---

## 2. Evolución del Proyecto: De la Base a la Versión Final

El proyecto original proporcionado por el departamento constaba únicamente de esqueletos de clases con comentarios `// TODO:`, sin lógica de red, sin parseo de mensajes y sin gestión de sockets.

A lo largo del desarrollo se llevaron a cabo dos grandes etapas:
1. **Fase Base (Boletines 1 al 8)**: Implementación de sockets UDP con parada y espera + simulación de pérdidas (`-loss`), protocolo de mensajes ASCII, autómata de estados, servidor concurrente TCP, resolución de colisiones de nickname y protocolo binario de transferencia.
2. **Fase de Ampliación (Convocatoria III / Extraordinaria)**:
   - Desregistro en directorio al ejecutar `quit` o terminar el proceso, con finalización inmediata.
   - Descarga secuencial multitarea con `peerdl *` y reporte de métricas por servidor.
   - Parametrización del chunk del servidor mediante `serve N` (en KB).
   - Búsqueda distribuida por nombre con `whohas <substr>`, identificando fuentes y colisiones de hash `SHA-1`.

---

## 3. Cambios de la Práctica Base (Boletines 1 al 8)

### 3.1. Comunicación UDP con el Directorio (Boletines 2, 3 y 4)
- **`DirectoryConnector.java`**:
  - Creación del socket UDP (`DatagramSocket`) y resolución del destino (`directoryAddress = new InetSocketAddress(serverAddr, DIRECTORY_PORT)`).
  - Implementación de `sendAndReceiveDatagrams` con temporizador (`setSoTimeout(1000)`), búfer de recepción seguro y bucle de retransmisión hasta `MAX_NUMBER_OF_ATTEMPTS = 5`.
  - Extracción de bytes exactos del datagrama recibido evitando lecturas del búfer completo.
  - Pruebas `testSendAndReceive` (`"ping"` -> `"pingok"`) y `pingDirectoryRaw` (`"ping&PROTOCOL_ID"` -> `"welcome"`).
  - Actualización automática de `NanoFiles.peerNickname` si el directorio asigna un nickname alternativo ante colisión en `registerFileServer`.
- **`DirMessage.java` y `DirMessageOps.java`**:
  - Diseño del protocolo ASCII en formato `campo:valor\n` terminado en línea vacía `\n`.
  - Campos implementados: `operation`, `protocolid`, `status`, `nickname`, `serverport`, `filelist`, `peerlist`.
  - Métodos `fromString(String)` y `toString()` para parsear y serializar datagramas (con inicialización limpia `m = null` para compatibilidad con `-ea` y `serverPort = -1` por defecto).
- **`NFDirectoryServer.java`**:
  - Servidor UDP en el puerto 6868 capaz de responder a operaciones `ping`, `login`, `register_server`, `unregister_server`, `filelist` y `peerlist`.
  - Uso de `receiveDatagram()` en `run()` para respetar la probabilidad de descarte `-loss <probability>`.
  - Resolución de colisiones de nickname en `register_server` mediante `NickGenerator.variantWithDigit(...)`.
  - Carga recursiva de ficheros de la carpeta `dir-shared` mediante `FileInfo.loadFilesFromFolder`.

### 3.2. Autómata de Estados del Shell (Boletín 5)
- **`NFController.java`**:
  - Implementación de los tres estados del cliente:
    - `OFFLINE (0)`: Estado inicial. Solo permite `help`, `myfiles`, `nick`, `ping` y `quit` (además de `serve`/`peerdl` en modo prueba `testModeTCP`).
    - `CONNECTED_TO_DIR (1)`: Tras un `ping` exitoso. Desbloquea `dirfiles`, `dirdl`, `peers`, `peerfiles`, `peerdl`, `whohas` y `serve`.
    - `SERVER_RUNNING (2)`: Cuando el peer ha levantado su servidor TCP local y se ha registrado en el directorio (impide `nick` mientras está sirviendo).
  - Métodos `canProcessCommandInCurrentState()` y `updateCurrentState(boolean)`.

### 3.3. Protocolo Binario P2P sobre TCP (Boletín 6)
- **`PeerMessage.java` y `PeerMessageOps.java`**:
  - Mensajes codificados en binario mediante `DataInputStream` y `DataOutputStream`.
  - Opcodes registrados en `PeerMessageOps`:
    - `OPCODE_FILELIST_REQ (1)` / `OPCODE_FILELIST_RESP (11)`
    - `OPCODE_DOWNLOAD_REQ (2)` / `OPCODE_FILE_DATA (12)`
    - `OPCODE_ERR_NOT_FOUND (21)` / `OPCODE_ERR_AMBIGUOUS_HASH (22)`
  - Serialización de campos: `hash` (`writeUTF`), `name` (`writeUTF`), `size` (`writeLong`), datos binarios brutos (`write` / `readFully`), `chunkOffset` (`writeLong`), `chunkSize` (`writeInt`), y `totalFileSize` (`writeLong`).

### 3.4. Servidor de Ficheros TCP y Concurrencia (Boletines 7 y 8)
- **`NFServer.java`**:
  - Socket servidor TCP ligado al puerto 10000 (o fallback a puerto dinámico si está ocupado en la misma máquina).
  - Bucle de escucha `accept()` concurrente ejecutado en segundo plano en un hilo independiente `daemon` (`Runnable`).
  - Modo de prueba `test()` en primer plano cuando `NanoFiles.testModeTCP` es `true`.
- **`NFServerThread.java`**:
  - Para cada cliente conectado, crea y arranca un hilo trabajador `daemon` (`Thread`) que procesa la petición de forma independiente sin bloquear a otros clientes.
- **`NFConnector.java`**:
  - Cliente TCP que conecta con la IP:puerto del peer remoto, enviando solicitudes de ficheros/fragmentos o de listado y leyendo las respuestas binarias.

---

## 4. Ampliaciones Obligatorias de la Convocatoria III / Extraordinaria

A continuación se describen en detalle las modificaciones que dan soporte a los cuatro requisitos añadidos:

### 4.1. Requisito 1: Comando `quit` y desregistro garantizado en el directorio
- **Problema previo**: Un peer registrado que salía con `quit` o con `Ctrl+C` no notificaba su desconexión al directorio o podía dejar hilos bloqueando el cierre inmediato.
- **Solución implementada**:
  - En `NFControllerLogicDir.java`: se introdujo `registeredAsServer` y `isRegisteredAsServer()` para recordar si este nodo tiene un registro activo en el directorio.
  - En `NFController.java` (`COM_QUIT`): se invoca obligatoriamente `controllerPeer.stopFileServer(controllerDir)` y `controllerDir.unregisterFileServer()`.
  - En `NFServer.java`: los hilos `serverBackgroundThread` y `NFServerThread` son `daemon`, por lo que al ejecutar `quit` el proceso termina inmediatamente aunque haya clientes conectados.
  - En el constructor de `NFController.java`: se registró un `ShutdownHook` de la JVM para bajas automáticas ante salidas abruptas (`Ctrl+C`).
  - En `NFDirectoryServer.java`: desregistro exacto por nickname de forma idempotente ante retransmisiones UDP.

### 4.2. Requisito 2: Comando `peerdl *` con descarga secuencial round-robin y resumen de acciones
- **Problema previo**: La versión preliminar dividía el archivo en $N$ bloques fijos según el número de servidores (`totalSize / numServers`), lo que fallaba si cada servidor enviaba tamaños de chunk propios y no permitía tolerancia a fallos. Además, el resumen carecía de desglose cuantitativo.
- **Solución implementada**:
  - En `NFControllerLogicP2P.java`: se desarrolló `downloadFileFromServersSequential`:
    1. **Sondeo inicial**: Conexión de metadatos (offset 0, size 0) para obtener el nombre original, tamaño total (`totalSize`) y hash completo `SHA-1`.
    2. **Bucle secuencial round-robin**: Se descarga fragmento a fragmento (`chunkOffset`, `chunkSize = -1`), avanzando `currentOffset += bytesDescargados` y rotando el turno al siguiente servidor: `serverIndex = (serverIndex + 1) % numServers`.
    3. **Tolerancia a fallos**: Si el servidor en turno falla, se prueban automáticamente los demás servidores disponibles para ese mismo fragmento antes de fallar.
    4. **Integridad y refresco**: Comprobación `SHA-1` sobre el fichero final guardado sin colisiones de nombre (`FileNameUtil.chooseAvailableName`), y actualización de `NanoFiles.db.refresh()`.
    5. **Resumen de acciones obligatorio**: Se imprime una tabla estructurada con fichero, tamaño, hash verificado, ruta de guardado y desglose por cada servidor (dirección, bytes descargados, fragmentos y porcentaje).

### 4.3. Requisito 3: Tamaño de fragmento variable mediante `serve N`
- **Problema previo**: `serve` no admitía parámetros y el tamaño de transferencia era fijo o completo en un único mensaje.
- **Solución implementada**:
  - En `NFCommands.java`: se amplió la definición y ayuda de `serve` indicando el argumento opcional `[N]`.
  - En `NFShell.java`: se permite pasar `serve [<chunk_size_in_KB>]` y se valida que $N > 0$ sea un entero válido.
  - En `NFController.java`: se procesa el argumento (por defecto 10 KB si se omite) y se transfiere a `startFileServer(controllerDir, serverChunkSizeKB)`.
  - En `NFServer.java`: constructor `NFServer(int chunkSizeKB)` donde `chunkSize = chunkSizeKB * 1024` bytes.
  - En `NFServer.serveFilesToClientInternal`: al atender una petición `OPCODE_DOWNLOAD_REQ`, el servidor calcula:
    ```java
    int effectiveChunkSize = Math.min(requestedChunkSize > 0 ? requestedChunkSize : this.chunkSize, this.chunkSize);
    ```
    garantizando que nunca se transfieren más de $N$ KB por fragmento. Se utiliza `RandomAccessFile.seek` y `readFully` para leer el fragmento exacto del disco.

### 4.4. Requisito 4: Comando `whohas <filename_substring>` con detección de colisiones
- **Problema previo**: No existía funcionalidad para localizar ficheros por nombre en la red ni para contemplar colisiones entre ficheros con el mismo nombre y diferente contenido.
- **Solución implementada**:
  - En `NFCommands.java`: se definió el código de comando `COM_WHOHAS = 15`.
  - En `NFShell.java`: se parsea y valida el uso obligatorio de exactamente un argumento: `whohas <filename_substring>`.
  - En `NFController.java`: se valida el estado (requiere `ping` previo) y se delega en `controllerPeer.whoHas`.
  - En `NFControllerLogicP2P.java` (`whoHas`):
    1. Consulta ficheros servidos por el directorio (`dirLogic.fetchFileList()`) y registra como fuente `Directorio @ <ip>:<puerto>`.
    2. Consulta peers registrados en el directorio (`dirLogic.fetchPeerList()`), excluye el nodo propio solo si está registrado como servidor, conecta vía TCP con cada uno (`getPeerFileListData()`) y registra como fuente `<peerNick> @ <peerAddr>`.
    3. **Indexación por hash `SHA-1`**: Los resultados se almacenan en un `Map<String, WhoHasMatch>` usando como clave el hash.
    4. **Detección de colisiones**: Si un mismo nombre de archivo aparece con dos o más hashes distintos, se listan como entradas separadas e independientes y se muestra el aviso:
       `AVISO: Existe más de un fichero con este nombre y distinto hash.`

---

## 5. Matriz Comparativa de Archivos Modificados

| Paquete / Archivo | Estado Original (Esqueleto) | Estado Final Implementado |
|---|---|---|
| `shell.NFCommands` | Comandos básicos 1 al 14. Sin `whohas`. `serve` sin argumentos. | Añadido `COM_WHOHAS = 15`, `"whohas"`, y textos de ayuda actualizados para `quit`, `serve [N]`, `peerdl *` y `whohas`. |
| `shell.NFShell` | No aceptaba argumentos para `serve`. Desconocía `whohas`. | Soporte y validación estricta de parámetros para `serve [<N>]` (entero > 0) y `whohas <substr>` (1 argumento). |
| `logic.NFController` | Sin autómata completo ni manejo de `whohas` / `serve N` / `testModeTCP` en `peerdl`. | Autómata completo, gestión de `COM_WHOHAS`, parámetro `N` en `COM_SERVE`, desregistro obligado en `COM_QUIT`, `ShutdownHook` y refresco en `myfiles`. |
| `logic.NFControllerLogicDir` | Métodos sin implementar y sin estado de registro. | Lógica UDP completa, `isRegisteredAsServer()`, `fetchFileList()` y `getDirectoryAddress()`. |
| `logic.NFControllerLogicP2P` | Métodos sin implementar. | `downloadFileFromServersSequential` (round-robin por chunks con resumen completo), `whoHas` (búsqueda distribuida por hash `SHA-1`) y `startFileServer(dir, chunkSizeKB)`. |
| `tcp.server.NFServer` | Sin implementar. | `NFServer(int chunkSizeKB)`, modo `test()`, escucha concurrente en segundo plano con hilos `daemon` y fragmentación estricta a `N` KB con `RandomAccessFile`. |
| `tcp.server.NFServerThread` | Sin implementar. | Hilo trabajador que conserva la referencia a la instancia de `NFServer` para respetar su tamaño de chunk `N` KB configurado. |
| `tcp.client.NFConnector` | Sin implementar. | Descarga por fragmentos con `downloadFileChunk(hash, offset, size)`, modo `test()` y obtención de catálogo con `getPeerFileListData()`. |
| `tcp.message.PeerMessage` | Esbozada. | Serialización binaria segura de `chunkOffset`, `chunkSize`, `totalFileSize`, `hash`, `name` y datos binarios (`readFully`). |
| `tcp.message.PeerMessageOps` | Solo `OPCODE_INVALID_CODE` en arrays. | Todos los opcodes mapeados en `_valid_opcodes` y `_valid_operations_str`. |
| `udp.server.NFDirectoryServer` | Esqueleto incompleto. | Protocolo UDP completo, `-loss` operativo mediante `receiveDatagram()`, resolución de colisión de nickname, baja idempotente y UTF-8 explícito. |
| `udp.client.DirectoryConnector` | Sin implementar. | Parada y espera sobre UDP con timeout y reintentos, todos los comandos de directorio, sincronización de nickname y búsqueda por hash. |
| `udp.message.DirMessage` | Esbozada. | Formato `campo:valor`, parseo `fromString` seguro con `-ea` (`m = null`) y serialización limpia (`serverPort = -1`). |
| `util.FileDatabase` | Carga inicial estática en constructor. | Añadido método `refresh()` sincronizado para reflejar ficheros recién descargados. |

---

## 6. Guía de Compilación, Ejecución y Pruebas

### 6.1. Compilación y Empaquetado (Java 21 / Eclipse)
El proyecto está configurado para compilarse automáticamente en Eclipse (`.project` / `.classpath`) hacia la carpeta `bin/`, o desde terminal con JDK 21:
```bash
# Situados en: nanoFilesP2Palumnos/nanoFilesP2Palumnos-main/nanoFilesP2Palumnos/nanoFilesP2Palumnos
javac -d bin -sourcepath src src/es/um/redes/nanoFiles/application/*.java src/es/um/redes/nanoFiles/*/*/*.java
```
Para la entrega final (según sección "Detalles de la entrega" del PDF 1), deben exportarse desde Eclipse los JARs ejecutables `Directory.jar` y `NanoFiles.jar` compatibles con Java 21, junto con la memoria en PDF (incluyendo diagramas de autómatas y capturas de Wireshark).

### 6.2. Ejecución del Directorio
```bash
# Sin pérdida simulada
java -cp bin es.um.redes.nanoFiles.application.Directory

# Con simulación de pérdida del 50% de datagramas y carpeta personalizada
java -cp bin es.um.redes.nanoFiles.application.Directory -loss 0.5 -dir dir-shared
```

### 6.3. Ejecución de los Nodos Peers
En distintas ventanas de terminal (o distintos hosts Ubuntu en el laboratorio):
```bash
# Peer 1 (carpeta compartida nf-shared por defecto)
java -cp bin es.um.redes.nanoFiles.application.NanoFiles

# Peer 2 (otra carpeta compartida, ej. David)
java -cp bin es.um.redes.nanoFiles.application.NanoFiles David
```

### 6.4. Verificación de los Comandos Ampliados

1. **Prueba de `serve N` y `whohas`**:
   - En Peer 1:
     ```
     ping
     serve 4
     ```
   - En Peer 2:
     ```
     ping
     whohas fichero
     ```
     *Muestra el fichero `fichero1.txt`, su hash `SHA-1` y la lista de fuentes (Directorio y Peer 1).*

2. **Prueba de colisión de nombres en `whohas`**:
   - Crear en Peer 2 un fichero `fichero1.txt` con contenido diferente al de Peer 1.
   - En un Peer 3:
     ```
     ping
     whohas fichero1
     ```
     *Muestra dos entradas independientes para `fichero1.txt` con hashes diferentes y el mensaje de aviso de colisión.*

3. **Prueba de descarga secuencial con `peerdl *`**:
   - En Peer 3:
     ```
     peerdl * <subcadena_hash>
     ```
     *Descarga alternando fragmentos entre los servidores y muestra el resumen completo de la transferencia con métricas individuales.*

4. **Prueba de desregistro en `quit`**:
   - En Peer 1: ejecutar `quit`.
   - En Peer 2: ejecutar `peers`. El nickname de Peer 1 ya no aparece registrado.
