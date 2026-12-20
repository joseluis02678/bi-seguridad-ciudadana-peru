# Observatorio BI: Seguridad Ciudadana y Eficiencia del Gasto Público en el Perú (2024–2026)

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/ETL-Power%20Query-217346?style=for-the-badge)
![DAX](https://img.shields.io/badge/Analytics-DAX-0078D4?style=for-the-badge)
![Power Pivot](https://img.shields.io/badge/Exploration-Power%20Pivot-107C41?style=for-the-badge)
![RLS](https://img.shields.io/badge/Governance-Row--Level%20Security-B81D24?style=for-the-badge)
![Open Data](https://img.shields.io/badge/Data-Datos%20Abiertos%20Per%C3%BA-0A66C2?style=for-the-badge)

> Solución integral de Business Intelligence que integra datos abiertos oficiales del Estado peruano para evaluar la relación territorial entre criminalidad registrada (**SIDPOL**), victimización y cifra oculta (**ENAPRES**) y ejecución del gasto público en seguridad ciudadana (**Programa Presupuestal PP0030**).

---

## 1. Problema de negocio y decisión habilitada

Las entidades responsables de seguridad ciudadana y asignación presupuestal (MININTER, Gobiernos Regionales y MEF) suelen analizar denuncias, percepción de inseguridad y ejecución financiera en silos separados, y con conteos absolutos que distorsionan la comparación entre departamentos con distinta población.

**Pregunta central de decisión:**
> *¿En qué departamentos, distritos y modalidades delictivas se debe focalizar el patrullaje y reasignar la ejecución del presupuesto PP0030 para maximizar la reducción de la tasa delictiva y cerrar la brecha de victimización?*

**Preguntas analíticas que responde el tablero:**
1. ¿Cómo evolucionan las denuncias policiales y la tasa anual por cada 10,000 habitantes entre 2024 y 2026, comparando zonas en Estado de Emergencia frente al resto del país?
2. ¿Qué distritos concentran el riesgo crítico según una curva Pareto y perfiles territoriales de alerta?
3. ¿Cuál es la brecha real entre denuncias oficiales y victimización (cifra oculta y confianza en la PNP)?
4. ¿Qué departamentos muestran mayor o menor eficiencia al cruzar el gasto ejecutado per cápita del PP0030 frente a su tasa delictiva?

---

## 2. Fuentes oficiales e integración (ETL)

Se integraron **4 fuentes oficiales heterogéneas** mediante limpieza y transformación documentada en **Power Query**, estandarizando formatos de fecha, nulos, duplicados y normalización de códigos **Ubigeo** (departamento–provincia–distrito):

| Fuente / Dataset | Entidad Oficial | Cobertura | Propósito en el modelo |
| :--- | :--- | :---: | :--- |
| **Denuncias Policiales (SIDPOL)** | PNP / MININTER (Datos Abiertos) | 2024 – 2026 | Volumen y modalidades delictivas a nivel territorial y mensual (2.67 millones de registros) |
| **Ejecución del Gasto PP0030** | MEF (Consulta Amigable) | 2024 – 2026 | PIM, devengado y avance presupuestal mensual y departamental |
| **Victimización y Confianza (ENAPRES)** | INEI | 2025 (Departamental) | Victimización real, cifra oculta y percepción/confianza ciudadana en la PNP |
| **Proyecciones de Población** | INEI | 2018 – 2026 | Denominador demográfico para tasas anuales por cada 10,000 habitantes y gasto per cápita |
| **Cartografía Departamental** | GeoPerú / GeoJSON | Nacional | Mapas coropléticos interactivos en Power BI |

---

## 3. Arquitectura de datos: Modelo Estrella Multi-Hecho

Para respetar distintas granularidades (denuncias por ubigeo y modalidad, ejecución mensual PP0030, ejecución departamental PP0030 y ENAPRES departamental) sin duplicación ni relaciones muchos-a-muchos, se diseñó un **esquema estrella multi-hecho** con **4 tablas de hechos**, **dimensiones conformadas** y una tabla dedicada de medidas (`_Medidas`), validado previamente en **Power Pivot**:

| Tipo | Tabla | Rol / Granularidad |
| :--- | :--- | :--- |
| **Fact** | `Fact_Denuncias` | Registro de denuncias por periodo (`Fecha_Key`), ubigeo (`Ubigeo_6D`) y modalidad |
| **Fact** | `Fact_Gasto_PP0030_Depto` | Ejecución presupuestal anual/departamental del PP0030 (PIM, Devengado, Avance) |
| **Fact** | `Fact_Gasto_PP0030_Mensual` | Seguimiento mensual de ejecución financiera PP0030 (estacionalidad) |
| **Fact** | `Fact_ENAPRES_Depto` | Indicadores de victimización, cifra oculta y confianza en la PNP por departamento |
| **Dim** | `Dim_Tiempo` | Jerarquía calendario para inteligencia de tiempo (YoY, evolución mensual) |
| **Dim** | `Dim_Departamento` | Dimensión geográfica conformada a nivel departamental (`Cod_Depto`) |
| **Dim** | `Dim_Ubigeo` | Jerarquía territorial (Depto → Prov → Dist) con segmentación de perfiles de riesgo (`Cluster_ID`, `Color_Alerta`) |
| **Dim** | `Dim_Modalidad` | Catálogo estandarizado de modalidades y nivel de severidad delictiva |
| **KPIs** | `_Medidas` | Capa semántica centralizada de medidas DAX |

![Modelo Dimensional](assets/05_modelo_estrella.png)

---

## 4. Vistas del tablero en Power BI

### 1. Resumen Ejecutivo (SIDPOL · ENAPRES · PP0030)
KPIs nacionales (**2.67 millones** de denuncias, tasa anual de **276.7 ×10k hab.**, variación **-2.0 % YoY**, **80.45 %** de cifra oculta y **91.7 %** de avance presupuestal), evolución mensual 2024–2026 y comparativa de **Zonas en Estado de Emergencia (Lima Metropolitana y Callao vs. Resto del país)**.

![Resumen Ejecutivo](assets/01_resumen_ejecutivo.png)

### 2. Análisis Territorial, Drill-Down y Perfiles de Riesgo
Mapa departamental por tasa ×10k hab., navegación *drill-down* (Departamento → Provincia → Distrito), **Curva Pareto (Top 50 distritos)** y clasificación de los **1,823 distritos** en 4 niveles de alerta (*Rojo: 425 Crítico Urbano · Naranja: 125 Alto Focalizado en Secuestro y Extorsión · Ámbar: 649 Moderado · Verde: 624 Bajo Disperso*).

![Análisis Territorial y Riesgo](assets/02_analisis_territorial_riesgo.png)

### 3. Cifra Oculta, Victimización y Confianza en la PNP (ENAPRES 2025)
Contraste entre tasa oficial SIDPOL (**276.7 ×10k hab.**) y victimización real (**22.9 %**), brecha de **Cifra Oculta (80.45 %)** y ranking departamental de **Baja Confianza en la PNP (80.2 % nacional; rango 64.1 % – 93.6 %)**.

![Cifra Oculta ENAPRES](assets/03_cifra_oculta_enapres.png)

### 4. Presupuesto y Eficiencia en Seguridad Ciudadana (MEF — PP0030)
Seguimiento de PIM asignado (**S/ 20.63 mil millones**), Devengado ejecutado (**S/ 18.9 mil millones**), avance vs. meta $\ge 95\,\%$ (**91.7 %**), gasto per cápita (**S/ 184.99**), matriz de **4 cuadrantes de eficiencia territorial** (Gasto per Cápita vs. Tasa Delictiva) y estacionalidad mensual (efecto fin de año).

![Presupuesto PP0030](assets/04_presupuesto_pp0030.png)

---

## 5. Hallazgos clave

* **Volumen vs. Tasa ajustada:** Entre 2024 y 2026 se registraron **2,671,777 denuncias** (tasa nacional de **276.7 ×10k hab.**, con variación interanual de **-2.0 %**). Aunque **Lima** concentra el **39.4 %** del volumen total (1,051,916 denuncias), las mayores tasas por cada 10,000 habitantes se registran en **Lambayeque (448.9)**, **Madre de Dios (406.2)**, **Moquegua (405.4)** y **Arequipa (376.5)**.
* **Alta concentración territorial del riesgo:** Apenas **425 distritos en Alerta Roja** (23.3 % de los 1,823 distritos del país) concentran la inmensa mayoría de las denuncias policiales; junto con los **125 distritos en Alerta Naranja** (focalizados en secuestro y extorsión), permiten priorizar despliegues sobre el 30.2 % del territorio.
* **Subregistro crítico y desconfianza:** El **80.45 %** de los hechos de victimización (ENAPRES) no llegan a denunciarse formalmente, en paralelo a un **80.2 %** de baja confianza ciudadana en la PNP (alcanzando picos superiores al 90 % en Madre de Dios, Puno y Loreto).
* **Brecha de eficiencia presupuestal (PP0030):** Pese a un incremento de **+26.5 %** en el PIM (**S/ 20.63 mil M** asignados y **S/ 18.9 mil M** devengados; gasto medio de **S/ 184.99/hab.**), el avance global (**91.7 %**) sigue por debajo de la meta del 95 % y muestra un marcado **efecto fin de año** en el devengado mensual. Regiones como **Moquegua, Arequipa y Lima** combinan alto gasto per cápita con altas tasas delictivas, mientras **Lambayeque y Madre de Dios** presentan las tasas más críticas con menor inversión per cápita.

---

## 6. Gobernanza y Seguridad de la Información

* **Row-Level Security (RLS):** Roles configurados y probados en Power BI Desktop para restringir el acceso a registros según jurisdicción territorial (vista nacional vs. analistas regionales).
* **Clasificación de datos y privacidad:** Fuentes oficiales categorizadas por nivel de acceso y trabajadas de forma agregada/anonimizada, sin datos personales identificables, en cumplimiento de la **Ley N.° 29733 (Ley de Protección de Datos Personales del Perú)**.
* **Gestión de riesgos:** Matriz de amenazas, impacto y controles operativos documentada en el informe técnico.

---

## 7. Estructura del repositorio

```text
bi-seguridad-ciudadana-peru/
├── assets/                                        # Capturas del dashboard (4 páginas) y modelo dimensional
├── Bases de datos/                                # Fuentes oficiales (SIDPOL, MEF PP0030, INEI), metadatos e inventario
├── Informe/
│   └── Informe.docx                               # Documentación técnica: ETL, modelo, KPIs, RLS y matriz de riesgos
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

## 8. Autor

**José Luis Garay Ramos**  
Estudiante de Ingeniería Estadística e Informática (UNALM — Décimo Superior)  
Business Intelligence · Data Analytics · Machine Learning · Cloud (AWS)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/jose-l-garay)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/joseluis02678)
