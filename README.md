# Observatorio BI: Seguridad Ciudadana y Eficiencia del Gasto Público en el Perú (2024–2026)

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/ETL-Power%20Query-217346?style=for-the-badge)
![DAX](https://img.shields.io/badge/Analytics-DAX-0078D4?style=for-the-badge)
![Power Pivot](https://img.shields.io/badge/Exploration-Power%20Pivot-107C41?style=for-the-badge)
![RLS](https://img.shields.io/badge/Governance-Row--Level%20Security-B81D24?style=for-the-badge)
![Open Data](https://img.shields.io/badge/Data-Datos%20Abiertos%20Per%C3%BA-0A66C2?style=for-the-badge)

> Solución integral de Business Intelligence que integra datos abiertos oficiales del Estado peruano para evaluar la relación territorial entre criminalidad registrada, victimización y ejecución del gasto público en seguridad ciudadana (**Programa Presupuestal PP0030**).

---

## 1. Problema de negocio y decisión habilitada

Las entidades responsables de seguridad ciudadana y asignación presupuestal (MININTER, Gobiernos Regionales y MEF) suelen analizar denuncias, percepción de inseguridad y ejecución financiera en silos separados, y basándose en conteos absolutos que distorsionan la comparación entre departamentos con distinta población.

**Pregunta central de decisión:**
> *¿En qué departamentos y modalidades delictivas se debe priorizar el patrullaje y reasignar la ejecución del presupuesto PP0030 para maximizar la reducción de la tasa delictiva y de victimización?*

**Preguntas analíticas que responde el tablero:**
1. ¿Cómo evolucionan las denuncias policiales y las tasas ajustadas por población entre 2024 y 2026?
2. ¿Qué departamentos presentan simultáneamente altas tasas de denuncias/victimización (ENAPRES) y baja ejecución o eficiencia del gasto PP0030?
3. ¿Qué modalidades delictivas concentran el mayor volumen e impacto territorial?
4. ¿Cuál es el ritmo mensual de ejecución presupuestal y dónde existen brechas críticas de gestión?

---

## 2. Fuentes oficiales e integración (ETL)

Se integraron **4 fuentes oficiales heterogéneas** mediante limpieza y normalización documentada en **Power Query**, estandarizando formatos de fecha, tratamiento de nulos/duplicados y códigos **Ubigeo** (departamento–provincia–distrito) para evitar errores de cruce:

| Fuente / Dataset | Entidad Oficial | Cobertura | Propósito en el modelo |
| :--- | :--- | :---: | :--- |
| **Denuncias Policiales** | PNP / MININTER (Datos Abiertos) | 2024 – 2026 | Volumen y modalidades delictivas a nivel territorial y temporal |
| **Ejecución del Gasto PP0030** | MEF (Consulta Amigable) | 2024 – 2026 | Presupuesto y devengado mensual y departamental en seguridad ciudadana |
| **Victimización y Percepción (ENAPRES)** | INEI | Departamental | Contraste entre cifra oficial denunciada y victimización real |
| **Proyecciones de Población** | INEI | 2018 – 2026 | Denominador demográfico para tasas por cada 100,000 habitantes |
| **Cartografía Departamental** | GeoPerú / GeoJSON | Nacional | Mapa coroplético interactivo en Power BI |

---

## 3. Arquitectura de datos: Modelo Estrella Multi-Hecho

Para respetar las distintas granularidades (denuncias por ubigeo/modalidad, gasto mensual, gasto departamental y ENAPRES departamental) sin generar duplicación ni relaciones muchos-a-muchos, se diseñó un **esquema constelación (estrella multi-hecho)** con **4 tablas de hechos** y **5 dimensiones conformadas**, validado previamente en **Power Pivot**:

| Tipo | Tabla | Rol / Granularidad |
| :--- | :--- | :--- |
| **Fact** | `Fact_Denuncias` | Registro de denuncias por periodo, ubigeo y modalidad |
| **Fact** | `Fact_Gasto_PP0030_Depto` | Ejecución presupuestal anual/departamental del PP0030 |
| **Fact** | `Fact_Gasto_PP0030_Mensual` | Seguimiento mensual de ejecución financiera PP0030 |
| **Fact** | `Fact_ENAPRES_Depto` | Indicadores de victimización y percepción por departamento |
| **Dim** | `Dim_Tiempo` | Jerarquía calendario para inteligencia de tiempo (YoY, YTD) |
| **Dim** | `Dim_Departamento` | Dimensión geográfica conformada a nivel regional |
| **Dim** | `Dim_Ubigeo` | Jerarquía territorial Departamento → Provincia → Distrito |
| **Dim** | `Dim_Modalidad` | Catálogo estandarizado de tipos y modalidades delictivas |
| **Dim** | `Dim_Perfil_IA` | Segmentación analítica y perfiles territoriales de riesgo |

![Modelo Dimensional](assets/04_modelo_estrella.png)

---

## 4. Vistas del tablero en Power BI

### Resumen Ejecutivo y KPIs
Panel orientado a alta dirección con indicadores de denuncias, tasas ajustadas por población, ejecución presupuestal PP0030 y variación interanual.

![Resumen Ejecutivo](assets/01_resumen_ejecutivo.png)

### Análisis Territorial y Mapa Coroplético (GeoJSON)
Exploración geográfica con *drill-down* (Departamento → Provincia → Distrito) y cruce entre carga delictiva y gasto ejecutado por región.

![Análisis Territorial](assets/02_analisis_territorial.png)

### Detalle, Tendencias y Control de Acceso (RLS)
Evolución temporal por modalidad, alertas territoriales y vistas filtradas dinámicamente según rol de usuario.

![Detalle y Alertas](assets/03_detalle_alertas_rls.png)

---

## 5. Capa semántica (DAX) y KPIs clave

El modelo incorpora medidas **DAX** orientadas a decisiones comparables y seguimiento de gestión:

* **Tasas ajustadas por población:** Denuncias por cada 100,000 habitantes y gasto PP0030 per cápita.
* **Inteligencia de tiempo:** Variación interanual (% YoY), acumulados (YTD) y tendencias mensuales.
* **Eficiencia y brecha:** Porcentaje de ejecución presupuestal (Devengado / PIM) vs. tasa delictiva y tasa de victimización ENAPRES.
* **Validación exploratoria previa:** Tablas dinámicas y medidas base contrastadas en `Power Pivot/Exploracion_PowerPivot.xlsx` antes de pasar a visualización ejecutiva.

---

## 6. Gobernanza y Seguridad de la Información

El proyecto incorpora controles alineados a buenas prácticas de analítica gubernamental y privacidad:

* **Row-Level Security (RLS):** Roles configurados y probados en Power BI Desktop para restringir la visibilidad de registros según jurisdicción (ej. analista regional con acceso exclusivo a su departamento vs. vista nacional ejecutiva).
* **Clasificación de activos:** Categorización de fuentes en niveles (*Público*, *Interno*, *Confidencial*).
* **Privacidad y cumplimiento legal:** Tratamiento de datos agregados/anonimizados sin información personal identificable, bajo los lineamientos de la **Ley N.° 29733 (Ley de Protección de Datos Personales del Perú)**.
* **Gestión de riesgos:** Matriz de amenazas, impacto y controles operativos documentada en el informe técnico.

---

## 7. Hallazgos clave y recomendaciones

> *(Actualiza estas 3 líneas con los números exactos que muestra tu tablero)*

* **Concentración territorial:** `[Ej. Los 5 departamentos con mayor tasa por cada 100,000 hab. concentran el XX % de las denuncias registradas]`.
* **Brecha presupuesto vs. criminalidad:** `[Ej. Regiones como X e Y presentan alta tasa delictiva con una ejecución PP0030 inferior al XX %]`.
* **Priorización operativa:** `[Ej. Las modalidades de X e Y explican el XX % de los registros, habilitando patrullaje focalizado y redistribución presupuestal]`.

---

## 8. Estructura del repositorio

```text
bi-seguridad-ciudadana-peru/
├── assets/                                        # Capturas del dashboard y modelo estrella
├── Bases de datos/                                # Fuentes oficiales, metadatos e inventario
├── Informe/
│   └── Informe.docx                               # Documentación técnica, KPIs, RLS y matriz de riesgos
├── Power BI/
│   ├── MODELO ESTRELLA/                           # 4 tablas Fact_* y 5 dimensiones Dim_*
│   └── POWER BI TRABAJO/
│       ├── Observatorio_Seguridad_PP0030.pbix     # Tablero interactivo (DAX, GeoJSON y RLS)
│       └── peru_departamental_simple.json         # Mapa geoespacial del Perú
├── Power Pivot/
│   └── Exploracion_PowerPivot.xlsx                # Exploración y validación previa en Excel
├── Presentacion/
│   └── Presentacion_Ejecutiva_BI.pptx             # Presentación ejecutiva de resultados
└── README.md
```

### Cómo explorar el proyecto
1. Clona el repositorio:
   ```bash
   git clone [https://github.com/joseluis02678/bi-seguridad-ciudadana-peru.git](https://github.com/joseluis02678/bi-seguridad-ciudadana-peru.git)
   ```
2. Abre `Power BI/POWER BI TRABAJO/Observatorio_Seguridad_PP0030.pbix` con **Power BI Desktop**.
3. Para probar la seguridad a nivel de filas, ve a **Modelado → Ver como** y selecciona uno de los roles configurados.

---

## 9. Autor

**José Luis Garay Ramos**  
Estudiante de Ingeniería Estadística e Informática (UNALM — Décimo Superior)  
Enfoque en Business Intelligence, Data Analytics, Machine Learning y Cloud (AWS)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/jose-l-garay)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/joseluis02678)
