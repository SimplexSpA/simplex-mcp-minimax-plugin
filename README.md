# Simplex MCP para MiniMax Code

Simplex MCP conecta MiniMax Code con los datos y documentos tributarios de una empresa Simplex mediante autorización OAuth del usuario.

## Capacidad

- Tipo: App / Connector con equipo MCP remoto.
- Transporte: `streamable-http`.
- URL de producción: `https://mcp.simplex.spa/mcp`.
- Provider propuesto: `simplex` (pendiente de confirmación por MiniMax).
- Herramientas: 44 herramientas de consulta, análisis, documentación y emisión.
- Recursos: 7 guías de documentación en `simplex://docs` y `simplex://docs/<tema>`.
- Autenticación: OAuth 2.1 Authorization Code + PKCE S256, registro dinámico de clientes y refresh tokens. El usuario inicia sesión en Simplex con su credencial y no se incluyen credenciales en el plugin.
- Scopes: `mcp:read` y `mcp:emit`.
- Límites: 60 solicitudes por minuto por IP y 120 por minuto por tenant.

## Descubrimiento OAuth

- Issuer: `https://mcp.simplex.spa`
- Recurso protegido: `https://mcp.simplex.spa/.well-known/oauth-protected-resource`
- Autorización: `https://mcp.simplex.spa/.well-known/oauth-authorization-server`
- Autorización de usuario: `https://mcp.simplex.spa/oauth/authorize`
- Registro dinámico: `https://mcp.simplex.spa/oauth/register`
- Token: `https://mcp.simplex.spa/oauth/token`
- Revocación: `https://mcp.simplex.spa/oauth/revoke`
- Resource: `https://mcp.simplex.spa/mcp`

## Uso

1. Instala el plugin desde el Marketplace de MiniMax Code.
2. Conecta la cuenta de Simplex cuando MiniMax solicite autorización.
3. Pide una consulta como: "Resume las ventas, compras y alertas del mes".
4. Para emisiones, confirma explícitamente los datos antes de ejecutar.

La Skill incluida guía al agente para consultar la documentación de cada herramienta, respetar los límites de rango y paginación, y confirmar las emisiones.

## Datos y privacidad

- El plugin no contiene credenciales, tokens ni secretos.
- La credencial del usuario se cifra en reposo en el servicio de Simplex.
- Política de privacidad: https://mcp.simplex.spa/privacidad
- Términos de uso: https://mcp.simplex.spa/terminos
- Contacto: contacto@simplex.spa

## Verificación antes de publicar

- `initialize`, `tools/list`, `tools/call` y `resources/read` verificados en producción.
- `tools/list` devuelve 44 herramientas.
- `resources/list` devuelve 7 recursos.
- El flujo OAuth con PKCE S256 y el redirect a `https://claude.ai/api/mcp/auth_callback` fueron verificados en producción.

© Simplex SpA
