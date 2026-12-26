# Análisis Cuantitativo: IBEX 35 vs. S&P 500 vs. MSCI World (2016–2026)

Comparativa cuantitativa reproducible de **10 años exactos** (`22/12/2016 – 22/12/2026`; `2.559` sesiones alineadas, `3.652` días calendario) entre tres referencias bursátiles clave para el inversor europeo: **IBEX 35**, **S&P 500** y **MSCI World**, implementada íntegramente en Python con Pandas, NumPy, Matplotlib/Seaborn e integración automatizada de informes con la API de Gemini (`google-genai`).

- **Cuaderno principal (comentado línea a línea):** [`notebooks/analisis.ipynb`](notebooks/analisis.ipynb)
- **Paper en PDF (para LinkedIn):** [`Analisis_Cuantitativo_ETFs_UCITS_2016-2026.pdf`](Analisis_Cuantitativo_ETFs_UCITS_2016-2026.pdf)
- **Informe ejecutivo en Markdown:** [`outputs/informe_ia.md`](outputs/informe_ia.md)

---

## Metodología y rigor financiero

Para evitar los sesgos habituales de comparar índices brutos (`^IBEX`, `^GSPC`) frente a un ETF europeo (`IWDA.AS`), todo el estudio utiliza exclusivamente **tres ETFs UCITS cotizados en euros (EUR)** en bolsas europeas con **cierre sincronizado (17:30 CET)** y rentabilidad **Total Return** (dividendos reinvertidos):

| Referencia | Ticker | Bolsa | Divisa | Tratamiento de dividendos |
| :--- | :--- | :--- | :--- | :--- |
| **IBEX 35** | `LYXIB.MC` | Bolsa de Madrid (`MCE`) | `EUR` | Distribución (16 pagos reinvertidos vía `auto_adjust=True`) |
| **S&P 500** | `CSPX.AS` | Euronext Ámsterdam (`AMS`) | `EUR` | Acumulación automática (*Total Return* nativo) |
| **MSCI World** | `IWDA.AS` | Euronext Ámsterdam (`AMS`) | `EUR` | Acumulación automática (*Total Return* nativo) |

**Decisiones técnicas destacadas:**
- **Periodo exacto en `yfinance`:** Se descarga con `start="2016-12-22"` y `end="2026-12-23"` (el límite superior en `yfinance` es exclusivo) para incluir el cierre real del `22/12/2026` en los tres ETFs, con `auto_adjust=True` y `threads=False`.
- **Volatilidad sin sesgo de festivos:** `df_limpio` (`ffill` + `dropna`) se usa para alinear las series temporales en Base 100, *drawdown* y correlaciones, mientras que la volatilidad anualizada se calcula sobre los días hábiles reales de cada ETF en `df` **antes del `ffill()`**, evitando introducir retornos artificiales del `0,00%`.
- **Contrastación diaria vs. mensual:** Aunque los tres ETFs ya comparten cierre europeo sincronizado, se calcula la matriz de correlación de Pearson tanto diaria como mensual para verificar si la relación cambia entre ruido diario y tendencia mensual.
- **Informe con IA anclado en datos reales:** La última celda convierte las tablas de Pandas a Markdown (`.to_markdown()`) y las inyecta en el *prompt* del modelo `gemini-helium` como única fuente de verdad, gestionando la clave `GEMINI_API_KEY` mediante `python-dotenv` (`.env` excluido en `.gitignore`).

---

## Resultados principales (22/12/2016 – 22/12/2026)

### Rentabilidad, riesgo y eficiencia (EUR, Total Return)

| ETF | Rentabilidad Total (%) | CAGR (%) | Volatilidad Anualizada (%) | Máximo Drawdown (%) | Ratio Rentabilidad/Riesgo* |
| :--- | ---: | ---: | ---: | ---: | ---: |
| **IBEX 35 (`LYXIB.MC`)** | 189.76 | 11.23 | 17.84 | -38.59 | 0.63 |
| **S&P 500 (`CSPX.AS`)** | **260.82** | **13.69** | 16.27 | -33.65 | **0.84** |
| **MSCI World (`IWDA.AS`)** | 206.95 | 11.87 | **15.14** | **-33.63** | 0.78 |

*\*Versión simplificada del Ratio de Sharpe asumiendo tasa libre de riesgo $R_f = 0\%$.*

> **Impacto de los dividendos en el IBEX 35:** Sin dividendos (*Price Return*, `auto_adjust=False`), `LYXIB.MC` habría rentado `+118.17%` en el periodo exacto frente al `+189.76%` *Total Return*.

### Correlación de Pearson (diaria vs. mensual)

| Par de ETFs | Diaria | Mensual |
| :--- | ---: | ---: |
| **S&P 500 vs. MSCI World** | 0.983 | 0.982 |
| **IBEX 35 vs. MSCI World** | 0.653 | 0.591 |
| **IBEX 35 vs. S&P 500** | 0.575 | 0.467 |

---

## Visualizaciones (300 dpi)

### Evolución Base 100 (100 € invertidos el 22/12/2016)
![Evolución comparada Base 100](outputs/evolucion_base100.png)

### Drawdown histórico
![Drawdown histórico](outputs/drawdown_historico.png)

### Matrices de correlación (diaria y mensual)
![Matriz de correlación diaria](outputs/heatmap_correlacion.png)
![Matriz de correlación mensual](outputs/heatmap_correlacion_mensual.png)

---

## Estructura del repositorio

```text
analisis-indices-ia/
├── Analisis_Cuantitativo_ETFs_UCITS_2016-2026.pdf   # Paper ejecutivo listo para LinkedIn
├── README.md                                        # Documentación del proyecto
├── requirements.txt                                 # Dependencias de Python
├── .env.example                                     # Plantilla de variables de entorno
├── .gitignore                                       # Excluye .env y temporales de Git
├── data/
│   ├── indices_brutos.csv                           # Precios ajustados brutos (sin ffill)
│   ├── indices_limpios.csv                          # Series alineadas (ffill + dropna)
│   └── resumen_metricas.csv                         # Tabla consolidada de métricas
├── notebooks/
│   └── analisis.ipynb                               # Notebook completo en 5 fases
└── outputs/
    ├── evolucion_base100.png                        # Gráfico Base 100 (300 dpi)
    ├── drawdown_historico.png                       # Gráfico de Drawdown (300 dpi)
    ├── heatmap_correlacion.png                      # Heatmap diario (300 dpi)
    ├── heatmap_correlacion_mensual.png              # Heatmap mensual (300 dpi)
    └── informe_ia.md                                # Informe ejecutivo en Markdown
```

---

## Cómo reproducir el proyecto

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/GonzaloBeato/analisis-indices-ia.git
   cd analisis-indices-ia
   ```

2. **Instalar dependencias:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Configurar la API Key de Gemini (opcional, solo para regenerar `outputs/informe_ia.md`):**
   ```bash
   cp .env.example .env
   ```
   Edita `.env` y sustituye `tu_api_key_aqui` por tu clave real de Google AI Studio. El archivo `.env` está incluido en `.gitignore` y nunca se sube a GitHub.

4. **Ejecutar el cuaderno:**
   Abre [`notebooks/analisis.ipynb`](notebooks/analisis.ipynb) en VS Code o Jupyter y ejecuta todas las celdas.

---

## Autor

**Gonzalo Beato Parra** — Estudiante de 4.º de Matemáticas, Universidad de Sevilla.
