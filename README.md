# 🌐 Dynamic Pre-Forking HTTP Web Server

![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![POSIX](https://img.shields.io/badge/OS-POSIX%20%2F%20FreeBSD-firebrick?style=for-the-badge&logo=freebsd&logoColor=white)
![Concurrency](https://img.shields.io/badge/Architecture-Pre--Forking%20Pool-success?style=for-the-badge)

Servidor web HTTP concurrente desarrollado en C sobre sistemas POSIX (FreeBSD/Unix). El sistema implementa una arquitectura elástica **Maestro-Trabajador (*Pre-forking*)** similar a Apache HTTP Server, gestionando un *pool* dinámico de procesos hijos mediante memoria compartida (`mmap`) y señales asíncronas para atender múltiples clientes simultáneos sin sobrecarga de creación de procesos.

---

## 🎯 Problema de Ingeniería Resuelto

En servidores de red de alto rendimiento, atender peticiones secuencialmente bloquea el servicio ante esperas de E/S en disco, mientras que crear un proceso por conexión (`fork()` al vuelo) degrada la CPU bajo picos de tráfico. Este proyecto resuelve ambos cuellos de botella mediante:

- **Pool dinámico y reutilización de procesos:** Pre-asignación de procesos trabajadores (`P_ini`) que atienden múltiples peticiones sucesivas por conexión persistente antes de volver al estado de escucha, eliminando la latencia de `fork()` por petición.
- **Autoescalado elástico basado en demanda:** El proceso maestro audita cada segundo el estado de los trabajadores en memoria compartida y escala dinámicamente el *pool* (creando procesos si hay menos de `P_inact_min` o enviando `SIGTERM` si superan `P_inact_max`, respetando el límite `P_max`).
- **Sincronización sin condiciones de carrera ni procesos zombi:** Enmascaramiento de señales (`sigprocmask`) en secciones críticas de la tabla de procesos y recolección asíncrona de hijos mediante `SIGCHLD` y `waitpid(..., WNOHANG)`.

---

## 🏗️ Arquitectura del Sistema

El sistema sigue un diseño modular estándar en C basado en separación estricta de responsabilidades entre unidades de traducción (`.c`), interfaces públicas en cabeceras (`.h`) y fronteras de aislamiento entre procesos UNIX:

```text
concurrent-systems-posix-c/
├── include/                    # Contratos e interfaces públicas entre módulos
│   ├── http.h                  # Primitivas de red (sockets TCP), parser HTTP y códigos de estado
│   └── param.h                 # Estructuras de configuración y prototipos de validación CLI
├── src/                        # Unidades de traducción e implementación
│   ├── servidorWeb.c           # Proceso Maestro: ciclo de vida, autoescalado, mmap() y señales
│   ├── trabajador.c            # Proceso Trabajador: bucle accept()/HTTP y reporte de estado IPC
│   └── param.c                 # Parsing de flags (-p, -b, -Pini, -Pmax, -Imin, -Imax)
└── Makefile                    # Reglas de compilación separada (.o), flags de advertencia y enlazado
```
---

## 🛠️ Stack Técnico y Conceptos Aplicados

- **Lenguaje y Entorno:** C (C99/C11), Sistemas POSIX (FreeBSD / Linux).
- **Llamadas al Sistema (*Syscalls*):** `fork()`, `waitpid()`, `mmap()`, `munmap()`, `kill()`, `sigaction()`, `sigprocmask()`, `open()`, `read()`, `close()`, `stat()`.
- **Patrones de Concurrencia:** *Pre-forking Worker Pool*, *Shared Memory IPC*, *Asynchronous Signal Handling* y *Graceful Shutdown*.
- **Protocolos y Benchmarking:** HTTP/1.1 (conexiones persistentes, cabeceras, recursos estáticos), Sockets TCP/IP y pruebas de estrés concurrente (`http_load`, `wget`).

---

## 🔍 Guía Rápida de Revisión de Código

- **`src/servidorWeb.c`**: Implementación del proceso maestro, mapeo de memoria compartida (`mmap`), algoritmo de autoescalado cada segundo y recolección sin zombis en `SIGCHLD`.
- **`src/trabajador.c`**: Ciclo de atención de clientes HTTP, gestión de descriptores de fichero y transición de estados en la tabla compartida.
- **`Makefile`**: Reglas de compilación y enlazado modular del ejecutable.

---

## 📈 Posibles Mejoras Futuras (Roadmap)

- [ ] Migrar del modelo bloqueante por proceso a multiplexación de E/S asíncrona basada en eventos (`kqueue` en FreeBSD / `epoll` en Linux) para escalar al problema *C10K*.
- [ ] Incorporar *timeouts* de lectura a nivel de socket (`SO_RCVTIMEO`) para mitigar ataques de denegación de servicio por inactividad (*Slowloris*).
- [ ] Exponer un endpoint interno (`/estadisticas`) con métricas en tiempo real de uso de CPU (`getrusage`), memoria virtual y tasa de peticiones atendidas.
