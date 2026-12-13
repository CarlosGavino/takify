# Fixtures de Jamendo

Respuestas de la API v3.0 de Jamendo (`/tracks`) para los tests de contrato del `JamendoAdapter` con WireMock. Obtenidas en el spike del M0 (issue #1), el 2026-12-12.

| Archivo | Origen | Para probar |
| --- | --- | --- |
| `tracks-search-popular.json` | Real: `order=popularity_week&include=musicinfo+licenses`, primeros 3 tracks | Mapeo completo al DTO |
| `tracks-missing-musicinfo.json` | Real: tracks recientes con `vocalinstrumental` o `speed` vacíos | Campos opcionales vacíos |
| `tracks-empty.json` | Construido con el formato real, sin resultados | Búsqueda sin resultados |
| `error-suspended-application.json` | Real: respuesta con `client_id` suspendido (código 11) | Errores del proveedor |

- El parámetro `from` de las URLs de audio es un token opaco distinto en cada respuesta; se reemplazó por `FIXTURE`.
- No contienen el `client_id` de la aplicación.
- Jamendo responde HTTP 200 también en los errores: el error viene en `headers.status` (`failed`) y `headers.code`.
