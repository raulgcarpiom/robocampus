# RoboCampus™

Recursos públicos de los proyectos de robótica educativa virtual de RoboCampus en GearsBot.
Aquí solo están los archivos que GearsBot necesita para abrir cada proyecto; el contenido educativo
y la información de la empresa son privados.

## Organización

| Carpeta | Contenido |
|---|---|
| `recursos/escenarios/nivel_N/modulo_K/nNmKpP.json` | Mundo (escenario) de cada proyecto |
| `recursos/robots/nivel_N/modulo_K/nNmKpP.json` | Robot de cada proyecto |
| `recursos/programas/nivel_N/modulo_K/nNmKpP_<nombre>.xml` | Programa de solución de cada proyecto (bloques de GearsBot) |
| `recursos/robots/` | Robots generales |
| `recursos/imagenes/` | Imágenes de apoyo |

Código de proyecto `nNmKpP`: nivel N, módulo K, proyecto P (por ejemplo, `n1m1p1`).

## Abrir un proyecto

Cada proyecto se abre con un enlace de GearsBot que carga su mundo y su robot:

`https://gears.aposteriori.com.sg/index.html?worldJSON=<enlace raw del mundo>&robotJSON=<enlace raw del robot>`

## Abrir un programa de solución

Descarga el archivo `.xml` del programa y, en GearsBot, usa **File › Load from your computer**.
Los bloques traen comentarios con lo que hace cada paso y el resultado probado.

© RoboCampus. Contenido exclusivo para instituciones del Programa RoboCampus. Prohibida su copia,
modificación o distribución sin autorización escrita.
