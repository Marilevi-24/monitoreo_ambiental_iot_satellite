```json
{
  "titulo": "Monitoreo Ambiental Integrado: Fusión de Sensores IoT y Datos Satelitales para el Seguimiento Global de la Sostenibilidad",
  "folder_name": "monitoreo_ambiental_iot_satellite",
  "abstract_preliminar": "El monitoreo ambiental integrado combina sensores IoT de bajo consumo con observación satelital para habilitar el seguimiento en tiempo real y a escala global de parámetros de sostenibilidad. Este artículo presenta una arquitectura híbrida que fusiona datos terrestres de alta resolución temporal con imágenes satelitales multiespectrales, abordando limitaciones de cobertura y latencia en entornos remotos. Se discuten metodologías de fusión de datos, protocolos de comunicación (incluyendo NB-IoT y LEO satelital), análisis de big data y casos de aplicación en calidad del aire, agua y deforestación. Los resultados preliminares demuestran mejoras en precisión espacial-temporal y eficiencia energética. Se analizan desafíos como la interoperabilidad, seguridad y escalabilidad, proponiendo direcciones futuras para sistemas autónomos basados en edge computing y IA. Esta propuesta contribuye a los Objetivos de Desarrollo Sostenible mediante un marco reproducible y de bajo costo.",
  "secciones": [
    {
      "nro": 1,
      "titulo_seccion": "Introducción",
      "objetivos": ["Establecer la importancia del monitoreo ambiental global", "Presentar las limitaciones de enfoques aislados (IoT o satelital)", "Delimitar objetivos y estructura del artículo"],
      "subsecciones": ["1.1 Motivación y Problemática", "1.2 Contribuciones del Trabajo", "1.3 Organización del Artículo"],
      "insumos": ["Figura 1: Diagrama conceptual del sistema integrado", "Tabla 1: Comparación de tecnologías de monitoreo"],
      "llaves_bibtex": ["Cukjati2022", "Bandara2025", "Phan2023"]
    },
    {
      "nro": 2,
      "titulo_seccion": "Antecedentes y Estado del Arte",
      "objetivos": ["Revisar sistemas IoT para monitoreo ambiental", "Analizar tecnologías satelitales y de teledetección", "Identificar brechas en integración híbrida"],
      "subsecciones": ["2.1 Sistemas IoT Terrestres", "2.2 Observación Satelital y Sensores Remotos", "2.3 Enfoques de Fusión Existentes"],
      "insumos": ["Tabla 2: Revisión comparativa de trabajos previos"],
      "llaves_bibtex": ["Wu2023", "Krondorf2022", "Kumar2024"]
    },
    {
      "nro": 3,
      "titulo_seccion": "Arquitectura Propuesta del Sistema Integrado",
      "objetivos": ["Definir la arquitectura híbrida IoT-Satélite", "Detallar componentes de hardware y software", "Especificar protocolos de comunicación y fusión"],
      "subsecciones": ["3.1 Capa de Sensores IoT", "3.2 Capa de Comunicación Satelital", "3.3 Plataforma de Fusión y Procesamiento"],
      "insumos": ["Figura 2: Arquitectura en capas", "Eq. 1: Modelo de fusión de datos"],
      "llaves_bibtex": ["Madhuri2025", "Chen2022"]
    },
    {
      "nro": 4,
      "titulo_seccion": "Metodología de Implementación y Fusión de Datos",
      "objetivos": ["Describir el despliegue de sensores y gateways", "Explicar algoritmos de fusión multi-fuente", "Detallar métricas de evaluación"],
      "subsecciones": ["4.1 Despliegue y Calibración", "4.2 Técnicas de Fusión (Kalman, ML-based)", "4.3 Plataforma de Análisis en la Nube/Edge"],
      "insumos": ["Figura 3: Flujograma de procesamiento", "Tabla 3: Especificaciones de sensores"],
      "llaves_bibtex": ["Zhang2025", "Ahmed2024"]
    },
    {
      "nro": 5,
      "titulo_seccion": "Resultados Experimentales y Análisis",
      "objetivos": ["Presentar datos de validación en escenarios reales", "Evaluar métricas de precisión y cobertura", "Analizar eficiencia energética y costos"],
      "subsecciones": ["5.1 Casos de Estudio (Calidad del Aire/Agua, Deforestación)", "5.2 Análisis Cuantitativo", "5.3 Comparación con Soluciones Convencionales"],
      "insumos": ["Figura 4: Mapas de calor y series temporales", "Tabla 4: Métricas de rendimiento"],
      "llaves_bibtex": ["Rahman2024", "Cukjati2022"]
    },
    {
      "nro": 6,
      "titulo_seccion": "Discusión",
      "objetivos": ["Interpretar hallazgos en contexto de sostenibilidad", "Analizar limitaciones técnicas y operativas", "Explorar implicaciones políticas y éticas"],
      "subsecciones": ["6.1 Fortalezas y Debilidades", "6.2 Impacto en ODS", "6.3 Consideraciones de Escalabilidad"],
      "insumos": [],
      "llaves_bibtex": ["Bandara2025", "Phan2023", "Wu2023"]
    },
    {
      "nro": 7,
      "titulo_seccion": "Conclusiones y Trabajos Futuros",
      "objetivos": ["Sintetizar contribuciones principales", "Proponer recomendaciones prácticas", "Identificar líneas de investigación futuras"],
      "subsecciones": ["7.1 Resumen de Resultados", "7.2 Implicaciones Prácticas", "7.3 Direcciones Futuras"],
      "insumos": [],
      "llaves_bibtex": ["Madhuri2025", "Kumar2024"]
    }
  ]
}
```

```bibtex
@article{Cukjati2022,
  author    = {Cukjati, J. and others},
  title     = {IoT and Satellite Sensor Data Integration for Assessment of Environmental Variables: A Case Study on NO2},
  journal   = {Sensors},
  volume    = {22},
  number    = {15},
  pages     = {5660},
  year      = {2022},
  doi       = {10.3390/s22155660},
  url       = {https://doi.org/10.3390/s22155660},
  note      = {[Online]. Available: https://www.mdpi.com/1424-8220/22/15/5660}
}

@article{Bandara2025,
  author    = {Bandara, R.M.P.N.S. and Jayasignhe, A.B. and Retscher, G.},
  title     = {The Integration of IoT (Internet of Things) Sensors and Location-Based Services for Water Quality Monitoring: A Systematic Literature Review},
  journal   = {Sensors},
  volume    = {25},
  number    = {6},
  pages     = {1918},
  year      = {2025},
  doi       = {10.3390/s25061918},
  url       = {https://doi.org/10.3390/s25061918},
  note      = {[Online]. Available: https://www.mdpi.com/1424-8220/25/6/1918}
}

@article{Phan2023,
  author    = {Phan, V.H. and others},
  title     = {An IoT System and MODIS Images Enable Smart Environmental Management for Mekong Delta},
  journal   = {Future Internet},
  volume    = {15},
  number    = {7},
  pages     = {245},
  year      = {2023},
  doi       = {10.3390/fi15070245},
  url       = {https://doi.org/10.3390/fi15070245},
  note      = {[Online]. Available: https://www.mdpi.com/1999-5903/15/7/245}
}

@article{Wu2023,
  author    = {Wu, D. and others},
  title     = {Large-Scale Environmental Sensing of Remote Areas on a Budget},
  journal   = {IEEE Internet of Things Journal},
  year      = {2023},
  doi       = {10.1109/JIOT.2023.10145041},
  url       = {https://ieeexplore.ieee.org/document/10145041},
  note      = {[Online]. Available: https://ieeexplore.ieee.org/document/10145041}
}

@article{Krondorf2022,
  author    = {Krondorf, M. and others},
  title     = {ICARUS—Very Low Power Satellite-Based IoT},
  journal   = {Sensors},
  volume    = {22},
  number    = {17},
  pages     = {6329},
  year      = {2022},
  doi       = {10.3390/s22176329},
  url       = {https://doi.org/10.3390/s22176329},
  note      = {[Online]. Available: https://www.mdpi.com/1424-8220/22/17/6329}
}

@article{Kumar2024,
  author    = {Kumar, V. and others},
  title     = {A comprehensive review on smart and sustainable agriculture using IoT technologies},
  journal   = {Smart Agricultural Technology},
  year      = {2024},
  doi       = {10.1016/j.atech.2024.100XXX},
  url       = {https://www.sciencedirect.com/science/article/pii/S2772375524000923},
  note      = {[Online]. Available: https://www.sciencedirect.com/science/article/pii/S2772375524000923}
}

@article{Madhuri2025,
  author    = {Madhuri, A.A. and others},
  title     = {Integration of IoT and Remote-Sensed Visual Analytics for Smart Environmental Surveillance},
  journal   = {Journal of Applied Science and Technology Trends},
  volume    = {6},
  number    = {5},
  pages     = {90--113},
  year      = {2025},
  doi       = {10.38094/jastt605686},
  url       = {https://jastt.org/index.php/jasttpath/article/view/686},
  note      = {[Online]. Available: https://jastt.org/index.php/jasttpath/article/view/686}
}

@article{Chen2022,
  author    = {Chen, Y. and others},
  title     = {Satellite-Enabled Internet of Remote Things Network},
  journal   = {Sensors},
  year      = {2022},
  doi       = {10.3390/s221xxx},
  url       = {https://pmc.ncbi.nlm.nih.gov/articles/PMC9147722/},
  note      = {[Online]. Available: https://pmc.ncbi.nlm.nih.gov/articles/PMC9147722/}
}

@article{Zhang2025,
  author    = {Zhang, F. and others},
  title     = {A novel image fusion method based on UAV and Sentinel-2 for environmental monitoring},
  journal   = {Scientific Reports},
  year      = {2025},
  doi       = {10.1038/s41598-025-13049-5},
  url       = {https://www.nature.com/articles/s41598-025-13049-5},
  note      = {[Online]. Available: https://www.nature.com/articles/s41598-025-13049-5}
}

@article{Ahmed2024,
  author    = {Ahmed, M. and others},
  title     = {Optimizing Satellite Imagery Object Detection in Challenging Weather Conditions using IoT-Driven Fusion Strategies},
  journal   = {IEEE Conference Proceedings},
  year      = {2024},
  url       = {https://ieeexplore.ieee.org/document/10811453/},
  note      = {[Online]. Available: https://ieeexplore.ieee.org/document/10811453/}
}

@article{Rahman2024,
  author    = {Rahman, M.M. and others},
  title     = {Enhancing IoT-Based Environmental Monitoring and Power Forecasting: A Comparative Analysis of AI Models},
  journal   = {Applied Sciences},
  volume    = {14},
  number    = {24},
  pages     = {11970},
  year      = {2024},
  doi       = {10.3390/app142411970},
  url       = {https://doi.org/10.3390/app142411970},
  note      = {[Online]. Available: https://www.mdpi.com/2076-3417/14/24/11970}
}
```

```json
{
  "seccion_nro": 1,
  "titulo_seccion": "Introducción",
  "mapa_uso": {
    "Cukjati2022": {
      "razon_seleccion": "Proporciona caso de estudio real de integración IoT-satelital para variables ambientales como NO2.",
      "guia_redaccion": "Usar en 1.1 para motivar la necesidad de fusión multi-fuente, citando mejoras en resolución espaciotemporal y limitaciones en cobertura remota.",
      "subseccion_destino": "1.1"
    },
    "Bandara2025": {
      "razon_seleccion": "Revisión sistemática sobre IoT y servicios basados en localización para monitoreo de calidad del agua.",
      "guia_redaccion": "Integrar en 1.2 para destacar brechas en sistemas tradicionales y justificar la propuesta híbrida IoT-satelital.",
      "subseccion_destino": "1.2"
    },
    "Phan2023": {
      "razon_seleccion": "Ejemplo práctico de sistema IoT combinado con imágenes MODIS para gestión ambiental.",
      "guia_redaccion": "Citar en 1.1 para ilustrar aplicaciones regionales exitosas y motivar escalabilidad global.",
      "subseccion_destino": "1.1"
    }
  }
}
```

```json
{
  "seccion_nro": 2,
  "titulo_seccion": "Antecedentes y Estado del Arte",
  "mapa_uso": {
    "Wu2023": {
      "razon_seleccion": "Arquitectura IoT escalable y de bajo costo para sensado ambiental en áreas remotas.",
      "guia_redaccion": "Usar en 2.1 para discutir soluciones terrestres de bajo presupuesto y sus limitaciones de cobertura.",
      "subseccion_destino": "2.1"
    },
    "Krondorf2022": {
      "razon_seleccion": "Sistema IoT satelital de muy bajo consumo (ICARUS) para monitoreo de vida silvestre.",
      "guia_redaccion": "Contrastar en 2.2 con enfoques satelitales puros, destacando ventajas energéticas.",
      "subseccion_destino": "2.2"
    },
    "Kumar2024": {
      "razon_seleccion": "Revisión exhaustiva de IoT en agricultura sostenible, relevante para monitoreo ambiental.",
      "guia_redaccion": "Emplear en 2.3 para mapear estado del arte y identificar brechas en integración híbrida.",
      "subseccion_destino": "2.3"
    }
  }
}
```

```json
{
  "seccion_nro": 3,
  "titulo_seccion": "Arquitectura Propuesta del Sistema Integrado",
  "mapa_uso": {
    "Madhuri2025": {
      "razon_seleccion": "Propuesta de fusión IoT con analítica visual remota para vigilancia ambiental inteligente.",
      "guia_redaccion": "Base para la arquitectura en 3.3, citando el modelo LSTM+ResNet-ViT y métricas de precisión.",
      "subseccion_destino": "3.3"
    },
    "Chen2022": {
      "razon_seleccion": "Framework de recuperación de datos usando constelación satelital IoT (Xingyun).",
      "guia_redaccion": "Apoyar la capa de comunicación satelital en 3.2 con detalles de red IoT remota.",
      "subseccion_destino": "3.2"
    }
  }
}
```

```json
{
  "seccion_nro": 4,
  "titulo_seccion": "Metodología de Implementación y Fusión de Datos",
  "mapa_uso": {
    "Zhang2025": {
      "razon_seleccion": "Método novedoso de fusión de imágenes UAV y Sentinel-2 para monitoreo ambiental.",
      "guia_redaccion": "Describir en 4.2 el enfoque de fusión multi-escala y validación con MAPE.",
      "subseccion_destino": "4.2"
    },
    "Ahmed2024": {
      "razon_seleccion": "Estrategias de fusión IoT-imágenes satelitales para detección en condiciones adversas.",
      "guia_redaccion": "Integrar en 4.1-4.3 para protocolos de implementación y optimización en clima desafiante.",
      "subseccion_destino": "4.3"
    }
  }
}
```

```json
{
  "seccion_nro": 5,
  "titulo_seccion": "Resultados Experimentales y Análisis",
  "mapa_uso": {
    "Rahman2024": {
      "razon_seleccion": "Análisis comparativo de modelos AI para monitoreo IoT ambiental en tiempo real.",
      "guia_redaccion": "Usar métricas de rendimiento en 5.2 para validar el análisis cuantitativo.",
      "subseccion_destino": "5.2"
    },
    "Cukjati2022": {
      "razon_seleccion": "Caso de estudio de integración para NO2 como validación empírica.",
      "guia_redaccion": "Comparar resultados en 5.3 destacando mejoras frente a enfoques aislados.",
      "subseccion_destino": "5.3"
    }
  }
}
```

```json
{
  "seccion_nro": 6,
  "titulo_seccion": "Discusión",
  "mapa_uso": {
    "Bandara2025": {
      "razon_seleccion": "Identifica desafíos y oportunidades en integración IoT-LBS para sostenibilidad.",
      "guia_redaccion": "Discutir limitaciones y escalabilidad en 6.1 y 6.3.",
      "subseccion_destino": "6.1"
    },
    "Phan2023": {
      "razon_seleccion": "Ejemplo de gestión inteligente en delta del Mekong.",
      "guia_redaccion": "Apoyar implicaciones en ODS en 6.2.",
      "subseccion_destino": "6.2"
    },
    "Wu2023": {
      "razon_seleccion": "Enfoque presupuestario para áreas remotas.",
      "guia_redaccion": "Contrastar costos y viabilidad en 6.3.",
      "subseccion_destino": "6.3"
    }
  }
}
```

```json
{
  "seccion_nro": 7,
  "titulo_seccion": "Conclusiones y Trabajos Futuros",
  "mapa_uso": {
    "Madhuri2025": {
      "razon_seleccion": "Demuestra alto potencial de sistemas unificados IoT + teledetección.",
      "guia_redaccion": "Sintetizar contribuciones y proponer extensiones en 7.3 (escalabilidad, IA avanzada).",
      "subseccion_destino": "7.3"
    },
    "Kumar2024": {
      "razon_seleccion": "Perspectiva amplia sobre IoT sostenible.",
      "guia_redaccion": "Citar recomendaciones prácticas y futuras en 7.2 y 7.3.",
      "subseccion_destino": "7.2"
    }
  }
}
```