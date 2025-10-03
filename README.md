# AAPL Financial Pipeline Fase 1: Extraccion, Transformación y Carga de un solo ticker
## Descripción
Este repositorio contiene la Fase 1 de un pipeline de análisis financiero para AAPL (Apple Inc.). El notebook `aapl.ipynb` fetcha datos de precios diarios y estados financieros usando APIs como yfinance y Alpha Vantage, los procesa (e.j., calcula retornos diarios), los carga en una base de datos Supabase y genera visualizaciones básicas (e.j., tendencias de margen de ganancia).

El objetivo es crear una base para un data warehouse financiero, integrable en fases futuras.

## Requisitos
- Python 3.13+ (con entorno virtual recomendado: `venv`).
- Librerías: Instala con `pip install -r requirements.txt`.
  - `dotenv`, `pandas`, `yfinance`, `matplotlib`, `seaborn`, `requests`, `psycopg2`, `sqlalchemy`.
- APIs y Credenciales:
  - Alpha Vantage API Key (gratuita: regístrate en [alphavantage.co](https://www.alphavantage.co)).
  - FRED API Key (para datos macro, si se usa en futuras fases).
  - SEC User-Agent (email para headers).
  - Supabase: Host, DB Name, User, Password y Port.

## Instalación y Setup
1. Clona el repo
2. Crea y activa un entorno virtual
3. Instala dependencias: pip install -r requirements.txt
4. Crea un archivo `.env` en la raíz con tus credenciales (ejemplo): DB_HOST=tu-host-supabase
            DB_NAME=tu-db-name
            DB_USER=tu-user
            DB_PASSWORD=tu-password
            PORT=6543
            ALPHA_VANTAGE_KEY=tu-key
            FRED_KEY=tu-key
            SEC_API_USER_AGENT=tu-email@gmail.com
5. Asegúrate de que Supabase esté configurado con la tabla `daily_prices` y `financial_statements` (crea si no existen).
6. - Ejecuta las celdas secuencialmente:
- Celda 1: Carga entorno y conecta a Supabase.
- Celda 2: Configura ticker (AAPL) y fechas.
- Celda 3: Fetch precios diarios y carga en DB.
- Celda 4: Fetch estados financieros (income, balance, cashflow) vía Alpha Vantage, mergea y visualiza.
- Celda 5: (Vacía por ahora; para extensiones).
- Output: Datos en DB, prints de depuración y plots (e.J., línea de margen de ganancia).

## Estructura del Proyecto
- `aapl.ipynb`: Notebook principal.
- `requirements.txt`: Lista de dependencias.


## Limitaciones
- Rate limits: Alpha Vantage tiene límites (e.J., 5 calls/minuto gratis). Agrega `time.sleep(1)` para evitar bans.
- Datos: Desde 2021-01-01 hasta hoy (configurable). Ajusta fechas si necesitas más histórico.
- Errores: Si yfinance falla, fallback a Alpha Vantage.


## Trabajo Futuro (Fase 2), ACTUALMENTE EN DESAROLLO
- Integración con data warehouse completo en Supabase.
- Análisis avanzado ( ML forecasting, dashboards con Streamlit).
- Más tickers y datos macro de FRED/SEC.
- Repo de Fase 2: [PROYECTO EN DESAROLLO..].



Autor: [Lautaro Oyarzun]  
Fecha: Octubre 2025  
