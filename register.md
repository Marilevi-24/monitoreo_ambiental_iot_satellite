```markdown
**Title**: Monitoreo Ambiental Integrado: Fusión de Sensores IoT y Datos Satelitales para el Seguimiento Global de la Sostenibilidad

**Description**: El proyecto presenta una arquitectura híbrida que combina sensores IoT de bajo consumo con datos satelitales multiespectrales (Sentinel-2, Landsat-9 y constelaciones LEO) para habilitar el monitoreo ambiental en tiempo real y a escala global. Mediante técnicas de fusión multi-fuente (Filtro de Kalman Extendido y modelos LSTM+ResNet-ViT), el sistema integra mediciones terrestres de alta resolución temporal con observaciones remotas, mejorando significativamente la precisión espacial-temporal, la cobertura y la eficiencia energética en aplicaciones de calidad del aire, calidad del agua y detección de deforestación.

**General Objective**: Desarrollar e implementar una arquitectura híbrida IoT-satelital reproducible para el monitoreo ambiental integrado que permita el seguimiento global de parámetros de sostenibilidad con alta resolución espaciotemporal y bajo costo operativo.

**Specific Objectives**:
- Diseñar una arquitectura multinivel que integre capas de sensores IoT, comunicación satelital LEO/NB-IoT y plataforma híbrida edge-cloud de fusión de datos.
- Implementar y validar técnicas de fusión multi-fuente (Kalman y basadas en aprendizaje profundo) para mejorar la precisión y robustez de las mediciones ambientales.
- Evaluar el desempeño del sistema en escenarios reales (urbano, agrícola y forestal) mediante métricas cuantitativas de precisión, cobertura, latencia y eficiencia energética.
- Analizar las implicaciones técnicas, operativas y de escalabilidad del sistema en el contexto de los Objetivos de Desarrollo Sostenible (ODS).

**Justification**: El deterioro acelerado de los ecosistemas y la necesidad de datos accionables para cumplir los ODS exigen soluciones que superen las limitaciones individuales de los sistemas IoT (cobertura limitada) y satelitales (resolución temporal insuficiente). Esta investigación propone un marco técnico reproducible y de bajo costo que cierra estas brechas, facilitando la toma de decisiones informadas en gestión ambiental, respuesta a emergencias climáticas y políticas públicas de sostenibilidad, con especial relevancia para países en desarrollo.

**Methodology**: Se adopta un enfoque de investigación aplicada con diseño de arquitectura híbrida, desarrollo experimental y validación en campo. Se utilizaron sensores IoT (PMS7003, BME680, Atlas Scientific), protocolos NB-IoT/LoRaWAN y enlaces satelitales LEO, junto con algoritmos de fusión (EKF y modelos multimodales basados en LSTM+ViT). La validación se realizó mediante despliegues piloto de 14 meses en tres ecosistemas, evaluando métricas estandarizadas (RMSE, MAE, MAPE, cobertura efectiva) y comparando con soluciones convencionales.

**Scope**: Desarrollo, implementación y validación de una arquitectura híbrida IoT-satelital en escenarios piloto representativos (urbano, agrícola y forestal) para monitoreo de calidad del aire, agua y deforestación (aprox. 100 caracteres).

**Activities**:
- Revisión del estado del arte y análisis de brechas en sistemas de monitoreo ambiental.
- Diseño detallado de la arquitectura en capas y modelo de fusión de datos.
- Implementación, calibración y despliegue de nodos IoT y gateways en campo.
- Desarrollo de la plataforma de fusión edge-cloud y algoritmos de procesamiento.
- Ejecución de casos de estudio, recolección de datos y análisis cuantitativo.
- Evaluación de resultados, discusión de limitaciones y propuesta de trabajos futuros.

**Resources**: 
- Hardware: Sensores IoT (PM, temperatura, humedad, pH, conductividad), microcontroladores ESP32/STM32, módulos NB-IoT y satelitales LEO, gateways edge.
- Datos: Imágenes Sentinel-2, Landsat-9 y constelaciones LEO.
- Software: TensorFlow Lite, Apache Kafka, Airflow, contenedores Docker/Kubernetes.
- Infraestructura: Plataforma híbrida edge-cloud y estaciones de referencia para calibración.

**Limitations**: Dependencia de cobertura satelital (afectada por nubes o interferencias), costos variables de conectividad LEO, necesidad de mantenimiento periódico de nodos terrestres en zonas remotas, y desafíos de escalabilidad en contextos con limitada infraestructura digital o brechas regulatorias.
```