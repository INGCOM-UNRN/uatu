# Changelog

Todos los cambios notables de este proyecto se documentan en este archivo.
Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/);
versiones según la política uniforme `<año-release.minor>` (`AAAA-L.M`).

## [2027-A.0] - 2026-12-02

Primera versión con registro de cambios; lo anterior está en el historial de git.

### Agregado

- **extension**: descifrar el examen del estudiante al llegar la clave (Ola 47) (`cacebe6`)
- **extension**: verificación del entorno antes del examen (check-env, Ola 28) (`5b1e598`)
- **extension**: traer la consigna liberada y verificar su hash al entrar en sesión (`9421ebf`)
- **monitoreo**: reglas de configuración del editor y lista de extensiones permitidas, portadas de grid (N-GRID-01) (`92faec1`)
- **vscode**: panel lateral Uatu con vistas de monitoreo y bitácora (`86c3f6f`)
- **views**: modelo del panel lateral independiente de la API de VS Code (`0ceb66d`)
- **session**: exponer la bitácora completa y las métricas de los monitores (`8400381`)

### Documentación

- **readme**: actualizar información de contacto (`40aedba`)
- **propuesta**: liberación de consignas implementada, desde uatu-admin y sin secretos en los repositorios (`c7d1ffb`)
- **propuesta**: liberación de consignas con bloqueo de tiempo (`2efac9c`)
- **manual**: enlaces a docs/ y templates/ relativos a la raíz del repositorio (N-ECO-17) (`7968866`)
- incorporar manual de uso integral y referencia tecnica (uatu) (`e4af0c5`)
- manual completo de uatu y READMEs con el panel lateral y el almacén de claves (`c2ce34a`)

### Mantenimiento

- **workflows**: actualizar actions a versiones con Node.js 24 (`c0eb457`)
- **workflows**: actualizar organización de uatu y uatu-tools a INGCOM-UNRN (`f7af487`)
