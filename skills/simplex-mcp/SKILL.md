---
name: simplex-mcp
description: Usa las herramientas de Simplex MCP para consultar, analizar y emitir documentos tributarios de una empresa Simplex, respetando límites de fechas, paginación, permisos y confirmación antes de emitir.
---

Usa Simplex MCP para responder preguntas sobre documentos, ventas, compras, cobranza, caja, inventario, producción, contabilidad, datos SII y análisis de negocio.

Antes de usar una herramienta cuyos parámetros no conozcas, consulta su ficha con `consultar_documentacion` indicando el nombre de la herramienta. Para la guía general usa `consultar_documentacion` sin argumentos o lee el recurso `simplex://docs`. Las áreas disponibles son `documentos`, `maestros`, `gestion`, `analisis`, `sii` y `emision`.

Sigue estas reglas:

- Parte por `consultar_contexto` cuando necesites identificar sucursales, bodegas o tipos de documento.
- Para una visión general del período usa `resumen_periodo` y `alertas_operativas`.
- Para informes y análisis respeta el máximo de 366 días de rango y 100 registros por página. Revisa `completo`, `truncado` y `siguiente_pagina`; pide otra página solo si es necesario.
- Usa los identificadores de documento tal como fueron entregados, sin modificarlos ni deducirlos del folio.
- No inventes cifras ni interpretes errores o listas vacías como ausencia de datos. Indica filtros, período y si la respuesta quedó truncada.
- Las herramientas de emisión (`emitir_documento`, `emitir_documento_archivo`, `emitir_documento_desde_origen`) tienen efecto legal y tributario real. Úsalas solo si el usuario lo solicita explícitamente y confirma tipo de documento, receptor, líneas y totales. Reutiliza la misma `peticion` al reintentar una emisión desde origen.
- No solicites ni muestres credenciales, tokens ni datos de autenticación en la conversación.
