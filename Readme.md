# Trading Bot con Machine Learning

## 1. Descripción del proyecto

Este proyecto consiste en desarrollar un bot de trading basado en técnicas de Machine Learning, cuyo objetivo es analizar datos históricos del mercado de criptomonedas para generar señales de compra, venta o mantenimiento de una posición.

El sistema utilizará un modelo de aprendizaje automático para identificar patrones en los movimientos del mercado y ayudar a estudiar posibles decisiones de trading.

El proyecto tendrá un enfoque educativo y experimental. Las operaciones se realizarán mediante simulaciones, sin utilizar dinero real ni ejecutar órdenes en mercados reales.

## 2. Datos utilizados

El proyecto utilizará datos históricos de Bitcoin (BTC), organizados en velas de una hora.

Los datos incluirán:

- **Open:** precio de apertura.
- **High:** precio máximo.
- **Low:** precio mínimo.
- **Close:** precio de cierre.
- **Volume:** volumen de operaciones.

A partir de estos datos se calcularán indicadores técnicos que servirán como características para el modelo:

- RSI (Relative Strength Index).
- MACD (Moving Average Convergence Divergence).
- Medias móviles.

Los datos se almacenarán en la carpeta `data/`, separando los datos originales de los procesados.

## 3. Instalación del entorno

Para ejecutar el proyecto es necesario tener instalado Python 3 y Git.

Primero, clonamos el repositorio:

```bash
git clone https://github.com/True-Felas/Tradingbot
```

Accedemos a la carpeta:

```bash
cd /Carpeta
```

Creamos un entorno virtual:

```bash
python -m venv venv
```

Activamos el entorno virtual.

En Windows:

```bash
venv\Scripts\activate
```

En Linux o macOS:

```bash
source venv/bin/activate
```

Instalamos las dependencias necesarias:

```bash
pip install -r requirements.txt
```

## 4. Entrenamiento del modelo

Una vez instalado el entorno y preparados los datos, podemos entrenar el modelo de Machine Learning.

Ejecutamos el siguiente comando desde la carpeta principal del proyecto:

```bash
python src/models/train_model.py
```

El sistema preparará los datos, entrenará un modelo de clasificación basado en Random Forest y guardará el modelo entrenado en la carpeta `models/`.

El entrenamiento se realizará utilizando datos históricos y separando los datos de entrenamiento y evaluación de forma cronológica para evitar utilizar información del futuro.

## 5. Obtención de predicciones

Una vez entrenado el modelo, podremos utilizarlo para analizar nuevos datos de mercado y obtener una señal de trading.

Las posibles predicciones serán:

- **COMPRAR (BUY):** el modelo identifica condiciones favorables para una posible compra.
- **VENDER (SELL):** el modelo identifica condiciones favorables para una posible venta.
- **MANTENER (HOLD):** el modelo no detecta una señal clara.

Para generar predicciones se utilizará el siguiente comando:

```bash
python src/trading/signals.py
```

El sistema analizará los datos disponibles y mostrará la señal generada por el modelo.

Las predicciones son experimentales y no garantizan beneficios. Antes de valorar su utilidad se deberán evaluar mediante pruebas históricas o *backtesting*, teniendo en cuenta comisiones y posibles deslizamientos de precio.

