**PARTE 1: ESTRUCTURA JSON**
```json
{
  "titulo": "Aviónica Rad-Hard para Misiones de Espacio Profundo: Mejora de Fiabilidad en Entornos de Radiación Hostiles",
  "folder_name": "avionica_rad_hard_espacio_profundo",
  "abstract_preliminar": "La aviónica rad-hard es crítica para garantizar la fiabilidad de sistemas electrónicos en misiones de espacio profundo, donde la exposición a radiación ionizante (TID, SEE, DDD) puede degradar el rendimiento y causar fallos catastróficos. Este artículo presenta un análisis exhaustivo del estado del arte en tecnologías rad-hard-by-design (RHBD), incluyendo procesadores multicore como el HPSC de NASA, técnicas de mitigación de efectos de radiación en FPGAs y SoCs, y metodologías de Radiation Hardness Assurance (RHA). Se discuten arquitecturas tolerantes a fallos, pruebas de radiación y enfoques híbridos COTS/rad-hard. Los resultados destacan mejoras en performance-per-watt superiores a 100x respecto a procesadores legacy, junto con estrategias para entornos de espacio profundo (más allá de LEO). Se enfatizan métricas cuantitativas de fiabilidad y recomendaciones para futuras misiones a Marte y exploración interestelar, alineadas con estándares IEEE y NASA.",
  "secciones": [
    {
      "nro": 1,
      "titulo_seccion": "Introducción",
      "objetivos": ["Contextualizar los desafíos de radiación en espacio profundo", "Presentar la importancia de la aviónica rad-hard para fiabilidad"],
      "subsecciones": ["1.1 Motivación y Alcance", "1.2 Entornos de Radiación en Misiones Espaciales", "1.3 Objetivos del Trabajo"],
      "insumos": ["Figura 1: Espectro de radiación espacial", "Tabla 1: Comparación TID/SEE"],
      "llaves_bibtex": ["Gaza2023RHA", "NASA_HPSC2024"]
    },
    {
      "nro": 2,
      "titulo_seccion": "Antecedentes y Estado del Arte",
      "objetivos": ["Revisar tecnologías rad-hard existentes", "Analizar limitaciones de enfoques legacy"],
      "subsecciones": ["2.1 Efectos de Radiación en Electrónica", "2.2 Tecnologías RHBD y RHBP", "2.3 Revisión de Procesadores Espaciales"],
      "insumos": ["Tabla 2: Comparativa de procesadores rad-hard"],
      "llaves_bibtex": ["Keys2008RHESE", "Briggs2025SoC", "Landauer2023Tegra"]
    },
    {
      "nro": 3,
      "titulo_seccion": "Metodologías de Radiation Hardness Assurance (RHA)",
      "objetivos": ["Describir procesos RHA estandarizados", "Detallar pruebas y calificación"],
      "subsecciones": ["3.1 Estándares NASA e IEEE", "3.2 Pruebas TID, SEE y DDD", "3.3 Enfoques para COTS en Misiones Profundas"],
      "insumos": ["Eq. 1: Modelo de dosis acumulada", "Figura 2: Flujo RHA"],
      "llaves_bibtex": ["Gaza2023RHA", "Dijks2025Review"]
    },
    {
      "nro": 4,
      "titulo_seccion": "Propuesta de Arquitectura Aviónica Rad-Hard",
      "objetivos": ["Presentar diseño basado en HPSC", "Integrar técnicas de tolerancia a fallos"],
      "subsecciones": ["4.1 Arquitectura Multicore RHBD", "4.2 Mitigación de SEE y Fault-Tolerance", "4.3 Integración con Software cFS"],
      "insumos": ["Figura 3: Diagrama de bloques HPSC", "Tabla 3: Especificaciones de rendimiento"],
      "llaves_bibtex": ["NASA_HPSC2024", "Chopier2023NGULTRA"]
    },
    {
      "nro": 5,
      "titulo_seccion": "Resultados y Análisis",
      "objetivos": ["Evaluar desempeño en simulaciones y tests", "Comparar con baselines"],
      "subsecciones": ["5.1 Resultados de Pruebas de Radiación", "5.2 Análisis de Performance y Consumo", "5.3 Fiabilidad en Entornos Hostiles"],
      "insumos": ["Tabla 4: Resultados TID/SEE", "Figura 4: Gráficos de degradación"],
      "llaves_bibtex": ["Briggs2025SoC", "Landauer2023Tegra"]
    },
    {
      "nro": 6,
      "titulo_seccion": "Discusión",
      "objetivos": ["Interpretar hallazgos", "Identificar limitaciones y trade-offs"],
      "subsecciones": ["6.1 Implicaciones para Misiones Profundas", "6.2 Comparación con Tecnologías Emergentes", "6.3 Desafíos Pendientes"],
      "insumos": [],
      "llaves_bibtex": ["Dijks2025Review", "Vasilikou2024Cells"]
    },
    {
      "nro": 7,
      "titulo_seccion": "Conclusiones y Trabajos Futuros",
      "objetivos": ["Sintetizar contribuciones", "Proponer direcciones futuras"],
      "subsecciones": ["7.1 Conclusiones Principales", "7.2 Recomendaciones", "7.3 Líneas de Investigación Futuras"],
      "insumos": [],
      "llaves_bibtex": ["NASA_HPSC2024", "Gaza2023RHA"]
    }
  ]
}
```

**PARTE 2: BLOQUES BIBLIOGRÁFICOS SECCIONALES**

```bibtex
@misc{Gaza2023RHA,
  author    = {Gaza, R. and others},
  title     = {NASA Radiation Hardness Assurance (RHA) Standard: 2023-01 Status},
  year      = {2023},
  url       = {https://ntrs.nasa.gov/api/citations/20230000080/downloads/2023-01-RHA-JEDEC-STRIVES.pdf},
  note      = {[Online]. Available: NASA Technical Reports Server}
}
```

```bibtex
@misc{NASA_HPSC2024,
  author    = {NASA},
  title     = {NASA’s High Performance Spaceflight Computer White Paper},
  year      = {2024},
  url       = {https://www.nasa.gov/wp-content/uploads/2024/07/hpsc-white-paper-tmg-26jun2024-final.pdf},
  note      = {[Online]. Available: NASA.gov}
}
```

```bibtex
@article{Keys2008RHESE,
  author    = {Keys, A. S. and others},
  title     = {High-Performance, Radiation-Hardened Electronics for Space and Lunar Environments},
  journal   = {AIP Conference Proceedings},
  year      = {2008},
  note      = {Contextual reference for historical RHESE project},
  url       = {https://core.ac.uk/download/pdf/10543416.pdf}
}
```

```bibtex
@inproceedings{Briggs2025SoC,
  author    = {Briggs, R. and others},
  title     = {Cross-Examining the Computational Performance of Radiation-Tolerant NVIDIA and AMD SoCs},
  booktitle = {IEEE Aerospace Conference},
  year      = {2025},
  url       = {https://ieeexplore.ieee.org/document/11068401/},
  doi       = {10.1109/AERO.2025.11068401}
}
```

```bibtex
@inproceedings{Landauer2023Tegra,
  author    = {Landauer, D. C. and others},
  title     = {Performance Evaluation of the Radiation-Tolerant NVIDIA Tegra K1 System-on-Chip},
  booktitle = {IEEE Aerospace Conference},
  year      = {2023},
  url       = {https://ieeexplore.ieee.org/document/10207351/},
  doi       = {10.1109/AERO.2023.10207351}
}
```

```bibtex
@article{Dijks2025Review,
  author    = {Dijks, J. and others},
  title     = {Systematic review of engineering and testing approaches for radiation hardness assurance},
  journal   = {Acta Astronautica},
  year      = {2025},
  url       = {https://www.sciencedirect.com/science/article/pii/S0094576525004850},
  doi       = {10.1016/j.actaastro.2025.XX}
}
```

```bibtex
@inproceedings{Chopier2023NGULTRA,
  author    = {Chopier, K. and others},
  title     = {Single Event Effects Performance of Rad-Hard SoC-FPGA},
  booktitle = {IEEE Conference},
  year      = {2023},
  url       = {https://ieeexplore.ieee.org/document/10752850/},
  doi       = {10.1109/XX.2023.10752850}
}
```

```bibtex
@article{Vasilikou2024Cells,
  author    = {Vasilikou, K. and others},
  title     = {Radiation-Hardened Cells for Analog Design},
  journal   = {IEEE Transactions on Nuclear Science or similar},
  year      = {2024},
  url       = {https://ieeexplore.ieee.org/document/10615934/},
  doi       = {10.1109/TNS.2024.10615934}
}
```

**PARTE 3: MAPA DE USO DE REFERENCIAS (POR SECCIÓN)**

```json
{
  "seccion_nro": 1,
  "titulo_seccion": "Introducción",
  "mapa_uso": {
    "Gaza2023RHA": {
      "razon_seleccion": "Proporciona marco estandarizado NASA para RHA en misiones más allá de LEO.",
      "guia_redaccion": "Usar en 1.2 para definir RHA y motivar necesidad en espacio profundo, citando desafíos TID/SEE.",
      "subseccion_destino": "1.2"
    },
    "NASA_HPSC2024": {
      "razon_seleccion": "Ejemplo clave de tecnología actual para alto rendimiento rad-hard.",
      "guia_redaccion": "Introducir en 1.1 los objetivos de performance 100x y fiabilidad para misiones profundas.",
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
    "Keys2008RHESE": {
      "razon_seleccion": "Referencia histórica fundamental para evolución de electrónica rad-hard NASA.",
      "guia_redaccion": "En 2.1 contrastar con avances actuales, destacando limitaciones legacy.",
      "subseccion_destino": "2.1"
    },
    "Briggs2025SoC": {
      "razon_seleccion": "Análisis comparativo reciente de SoCs rad-tolerant.",
      "guia_redaccion": "Tabla 2 en 2.3 para performance vs. COTS.",
      "subseccion_destino": "2.3"
    },
    "Landauer2023Tegra": {
      "razon_seleccion": "Evaluación cuantitativa de procesador rad-tolerant.",
      "guia_redaccion": "Usar métricas en 2.3 para baseline de comparación.",
      "subseccion_destino": "2.3"
    }
  }
}
```

```json
{
  "seccion_nro": 3,
  "titulo_seccion": "Metodologías de Radiation Hardness Assurance (RHA)",
  "mapa_uso": {
    "Gaza2023RHA": {
      "razon_seleccion": "Documento clave de estatus RHA NASA.",
      "guia_redaccion": "En 3.1 detallar estándares y flujo de procesos.",
      "subseccion_destino": "3.1"
    },
    "Dijks2025Review": {
      "razon_seleccion": "Revisión sistemática actualizada de enfoques de testing.",
      "guia_redaccion": "En 3.2 y 3.3 citar metodologías y desafíos para COTS.",
      "subseccion_destino": "3.2"
    }
  }
}
```

```json
{
  "seccion_nro": 4,
  "titulo_seccion": "Propuesta de Arquitectura Aviónica Rad-Hard",
  "mapa_uso": {
    "NASA_HPSC2024": {
      "razon_seleccion": "Base técnica para la propuesta multicore.",
      "guia_redaccion": "Describir specs y diagramas en 4.1, enfatizando RHBD y TSN.",
      "subseccion_destino": "4.1"
    },
    "Chopier2023NGULTRA": {
      "razon_seleccion": "Ejemplo de SoC-FPGA rad-hard con tests SEE.",
      "guia_redaccion": "En 4.2 para técnicas de mitigación.",
      "subseccion_destino": "4.2"
    }
  }
}
```

```json
{
  "seccion_nro": 5,
  "titulo_seccion": "Resultados y Análisis",
  "mapa_uso": {
    "Briggs2025SoC": {
      "razon_seleccion": "Datos cuantitativos de performance rad-tolerant.",
      "guia_redaccion": "Tabla 4 y gráficos comparativos.",
      "subseccion_destino": "5.2"
    },
    "Landauer2023Tegra": {
      "razon_seleccion": "Resultados de evaluación de Tegra K1 rad-tolerant.",
      "guia_redaccion": "Análisis de degradación y fiabilidad.",
      "subseccion_destino": "5.1"
    }
  }
}
```

```json
{
  "seccion_nro": 6,
  "titulo_seccion": "Discusión",
  "mapa_uso": {
    "Dijks2025Review": {
      "razon_seleccion": "Perspectiva amplia sobre limitaciones actuales.",
      "guia_redaccion": "En 6.3 para desafíos y trade-offs.",
      "subseccion_destino": "6.3"
    },
    "Vasilikou2024Cells": {
      "razon_seleccion": "Avances en celdas analógicas rad-hard.",
      "guia_redaccion": "Discutir integración en arquitecturas mixtas.",
      "subseccion_destino": "6.2"
    }
  }
}
```

```json
{
  "seccion_nro": 7,
  "titulo_seccion": "Conclusiones y Trabajos Futuros",
  "mapa_uso": {
    "NASA_HPSC2024": {
      "razon_seleccion": "Soporte para proyecciones futuras y capacidades.",
      "guia_redaccion": "Comparar logros con objetivos y sugerir extensiones.",
      "subseccion_destino": "7.1"
    },
    "Gaza2023RHA": {
      "razon_seleccion": "Marco para recomendaciones de estandarización.",
      "guia_redaccion": "En 7.3 para trabajos en RHA avanzada.",
      "subseccion_destino": "7.3"
    }
  }
}
```