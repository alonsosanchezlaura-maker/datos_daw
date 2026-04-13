# Práctica RA5 · c+d — Big Data e IA

## 1) Caso
- Sistema: Sistema de recomendación de contenidos de Netflix.
  Contexto: Netflix gestiona millones de usuarios que generan interacciones constantes (clics, tiempo de visualización, búsquedas).

## 2) Conceptos
- Big Data:
  Conjunto de datos masivos que superan la capacidad del software convencional para ser procesados en tiempo razonable.
  
- Análisis de datos:
  Proceso de examinar, limpiar y transformar datos para extraer conclusiones.
  
- Machine Learning:
  Subcampo de la IA que permite a las máquinas aprender patrones a partir de datos sin ser programadas explícitamente.
  
- Deep Learning:
  Evolución del ML basada en redes neuronales profundas, ideal para reconocer imágenes o lenguaje complejo.

- IA:
  Simulación de procesos de inteligencia humana por parte de sistemas informáticos.

## 3) Relación
-El Big Data proporciona la materia prima (datos). El Análisis organiza esos datos. El ML/DL encuentra patrones en esos datos analizados,  y la IA utiliza esos patrones para ejecutar una acción inteligente.

## 4) Pipeline
1-Datos masivos: Logs de millones de reproducciones.
2-Procesamiento: Limpieza de datos con Apache Spark o similar.
3-Análisis: Identificación de géneros más vistos.
4-Modelo ML/DL: Redes neuronales que agrupan usuarios con gustos similares.
5-IA: Generación de una lista personalizada.
6-Decisión: Mostrar la película "X" en la portada del usuario.

## 5) 5V del Big Data
- Volumen:
- Petabytes de datos de video e historial de 200+ millones de usuarios.
  
- Velocidad:
- Los datos se recogen y procesan en tiempo real mientras navegas.
  
- Variedad:
- Datos estructurados (perfil de usuario) y no estructurados (pausas en videos, búsquedas).
  
- Veracidad:
- Necesidad de filtrar visualizaciones accidentales de 2 segundos.
  
- Valor:
- El ahorro de millones de dólares al retener usuarios mediante contenido relevante.

## 6) Ejemplo aplicado
- Datos:
  Tiempo de visualización, dispositivo usado, hora del día.
- Análisis:
  Correlación entre "Ver serie de terror" y "Viernes noche".
- Modelo:
  Filtrado colaborativo (si a A y B les gusta X, y a A le gusta Y, sugerimos Y a B).
- Decisión:
  Reordenar el catálogo del usuario automáticamente.

## 7) Tabla
- Concepto:
Big Data,Almacenamiento y gestión de los datos masivos del historial.
Análisis,Descubrimiento de tendencias de consumo generales. 
- Función
ML/DL,Predicción de qué contenido gustará más a un perfil concreto.
IA,Personalización autónoma de la interfaz del usuario.

## 8) Diagrama
Usuario → Interacción (Datos) → Ingesta en Hadoop/Cloud (Big Data) → Limpieza (Análisis) → Entrenamiento de modelos (ML/DL) → Sistema Experto (IA) → Recomendación personalizada (Decisión)
## 9) Problemas
- Problema 1:
  Datos corruptos o incompletos por fallos de conexión.
- Solución 1:
  Implementar etapas de validación de datos (data cleaning) en el procesamiento.
  
- Problema 2:
  Sesgo de burbuja (el usuario solo recibe lo mismo siempre).
- Solución 2:
  Introducir algoritmos de "exploración" que sugieran contenido aleatorio popular para diversificar.

## 10) Fuente
- Enlace:
  IBM - What is Big Data?

