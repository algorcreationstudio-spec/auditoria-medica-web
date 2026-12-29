# Auditoría médica preliminar

Abrir: https://algorcreationstudio-spec.github.io/auditoria-medica-web/

Compara lo facturado con lo autorizado y con las tarifas del convenio, y propone glosas. Funciona en Edge o Chrome recientes, sin instalar nada.

- Los archivos se leen solo en la memoria del navegador. La página tiene bloqueadas las conexiones de red (`connect-src 'none'`).
- En el equipo solo guarda el tema, el nombre del revisor y las opciones.
- Para seguir otro día, use **Guardar avance** y después **Abrir avance**. Si cierra la pestaña sin guardar, se pierde la revisión. El archivo contiene datos de la cuenta: cuídelo.
- Versión inicial, probada solo con datos ficticios. El resultado es preliminar: un auditor debe revisar cada glosa.
- Para usarla con cuentas reales, pida antes la autorización de su empresa.

Aquí solo se publica la página. No suba a este repositorio, que es público, facturas, historias clínicas ni tarifarios.

## Opciones y ayuda

- **Opciones** enciende o apaga cada revisión. Lo que esté apagado no se busca, y el resultado lo avisa.
- Si aparece una franja amarilla, pulse **Ver qué falta**: cada punto trae un botón para ir a corregirlo.
- **Ayuda** explica el uso en cinco pasos.
