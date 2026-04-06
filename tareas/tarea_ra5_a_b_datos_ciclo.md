# Práctica RA5 · a+b — Datos e información

## 1) Caso
- **Sistema:** App de Streaming de Música (SoundStream).
- **Contexto:** Plataforma que registra el comportamiento de millones de oyentes para optimizar el servicio y las recomendaciones.

## 2) Datos 
- `312`: Un número entero sin contexto.
- `06/04/2026`: Una fecha aislada.
- `"True"`: Un valor booleano.
- `4.5`: Un valor decimal.
- `"Rock Alternativo"`: Una cadena de texto (string).

## 3) Información 
- **Popularidad:** La canción con ID `312` ha sido escuchada por 50,000 usuarios en las últimas 24 horas.
- **Preferencia:** El usuario ha marcado como `"True"` la opción de "Descarga automática", lo que indica un perfil de uso offline.
- **Análisis temporal:** El `06/04/2026` se registró el pico más alto de tráfico debido al lanzamiento de un nuevo álbum de "Rock Alternativo".

## 4) Diferencia 
La diferencia radica en el contexto y la utilidad. 
Un dato es una representación mínima (número, letra, símbolo) que por sí sola no comunica nada. 
La información es el resultado de procesar y organizar esos datos para que tengan un significado y permitan tomar decisiones.

## 5) Ciclo del dato 
- **Captura:** La app registra cada clic del usuario y cuánto tiempo escucha cada pista.
- **Almacenamiento:** Los registros se guardan en servidores en la nube (AWS/Azure) estructurados en bases de datos.
- **Procesamiento:** Se filtran los datos brutos para eliminar ruidos (ej. reproducciones accidentales de 1 segundo).
- **Análisis:** Se comparan los hábitos del usuario con patrones de otros usuarios para encontrar similitudes.
- **Uso:** El sistema genera una "Playlist" diaria personalizada que aparece en la pantalla de inicio del usuario.
- **Eliminación o archivo:** Los datos de uso detallado se anonimizan después de 1 año y se eliminan tras 5 años para cumplir con la privacidad.

## 6) Aplicación práctica 
- **Decisiones:** Determinar qué artistas deben recibir mayor pago por regalías o decidir qué servidores reforzar según la ubicación geográfica de los oyentes.
- **Si solo hay datos sin procesar:** Tendríamos millones de líneas de texto inútiles; el sistema no sabría qué recomendar, perdería dinero pagando por errores y el usuario se iría por falta de personalización.
- **Valor:** El valor es estratégico; transformar datos en información permite la fidelización del cliente y la rentabilidad del negocio.

## 7) Tabla obligatoria 
| Dato | Información |
|------|-------------|
| 180 | La duración promedio en segundos de las canciones favoritas del usuario. |
| "Premium" | El 65% de la base de usuarios actual paga la suscripción sin anuncios. |
| 0 | El número de veces que se ha interrumpido la conexión del servidor hoy. |

## 8) Diagrama 
`Usuario` → `App` → `Base de datos` → `Procesamiento` → `Análisis` → `Decisión`

## 9) Problemas y soluciones 
- **Problema 1 (Datos incompletos):** Registros donde falta la ubicación del usuario porque el GPS estaba apagado.
- **Solución 1 (Limpieza/Estimación):** Usar la dirección IP para asignar una región aproximada y no dejar el campo vacío.
- **Problema 2 (Datos erróneos):** El sistema registra duraciones negativas o imposibles debido a un bug en la app móvil.
- **Solución 2 (Validación):** Implementar reglas de validación en la entrada que descarten cualquier registro que no cumpla con los rangos lógicos (ej. tiempo > 0).

## 10) Fuente oficial 
- **Enlace:** [Qué es el análisis de datos - Oracle España](https://www.oracle.com/es/big-data/what-is-data-analytics/)