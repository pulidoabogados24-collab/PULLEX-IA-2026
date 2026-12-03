# PULLEX IA — Audiencia Live
> Módulo experimental de apoyo a litigación penal colombiana, desarrollado de manera aislada de PULLEX IA principal.

## Alcance
Audiencia simulada con el testigo ficticio Boris; declaraciones previas, transcripción manual o mediante Web Speech API si el navegador lo soporta; contraste local explicable de horarios, prendas y ampliaciones; hallazgos con fuente, revisión humana, preguntas editables y exportación.

**Estado: MVP experimental.** No es un sistema de valoración probatoria, no detecta mentiras, no reemplaza el criterio jurídico ni una transcripción oficial. Repositorio **público**: NO subir expedientes, nombres reales, audio judicial, tokens o datos reservados.

## Ejecutar
Desde esta carpeta:
```bash
npm install
npm run dev
npm test
npm run build
```
La aplicación principal usa React + TypeScript + Vite. También puedes abrir `demo.html` directamente para consultar una versión autónoma sin instalar dependencias. Ambas usan datos ficticios y guardan en el almacenamiento local del navegador, que no está cifrado. No cargar expedientes auténticos.

## Desarrollo con Codex
Leer [AGENTS.md](./AGENTS.md), [Arquitectura](./docs/ARCHITECTURE.md), [Plan de entregas](./docs/CODEX_TASKS.md) y [Modelo de dominio](./docs/DATA_MODEL.md) antes de editar. Mantener todos los cambios dentro de esta carpeta, en rama separada y con PR de revisión.

## Modo demostración
1. Abrir Audiencia Live y reproducir la simulación de Boris.
2. Debe aparecer una posible diferencia horaria entre 21:00 y 23:00, coincidencia textual de chaqueta negra y ampliación por motocicleta.
3. Seleccionar un hallazgo para consultar los fragmentos anterior y actual y marcarlo como revisado o descartarlo.
4. Introducir una declaración manual o dictarla cuando el navegador lo permita; consultar hallazgos.
5. Exportar revisión como JSON. Las fuentes textuales deben coincidir exactamente con los documentos cargados.

## Próxima fase
Auth MFA, PostgreSQL/RLS, storage privado, STT profesional bajo contrato, recuperación híbrida y pipeline de evaluación. Requiere revisión de seguridad y de cumplimiento de confidencialidad judicial. El MVP nunca debe tratar como apta para producción una configuración local.

