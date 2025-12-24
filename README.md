# rusty_bargain_car_price_prediction
Este es el repositorio en el que se creará todo para el proyecto del sprint 15 del curso de Triple Ten 
# Rusty Bargain Car Price Prediction

## Descripción del proyecto
Rusty Bargain es un servicio de venta de coches de segunda mano que está desarrollando una app para estimar rápidamente el valor de mercado de los vehículos.  
En este proyecto, se construyen y comparan diferentes modelos de machine learning para predecir el **precio de los coches** usando datos históricos, especificaciones técnicas, versiones de equipamiento y precios anteriores.

El objetivo principal es evaluar:

- La **calidad de la predicción**.
- La **velocidad de predicción**.
- El **tiempo de entrenamiento** de cada modelo.

## Instrucciones del proyecto
1. Descargar y examinar los datos del dataset `car_data.csv`.
2. Entrenar diferentes modelos con varios hiperparámetros. Se recomienda incluir al menos:
   - **Regresión lineal** (prueba de cordura)
   - **Árbol de decisión o bosque aleatorio** (con ajuste de hiperparámetros)
   - **LightGBM** (con ajuste de hiperparámetros)
   - Opcionalmente: **CatBoost** o **XGBoost**
3. Evaluar la velocidad y calidad de los modelos usando la métrica **RECM**.
4. Analizar la codificación de características categóricas según el modelo utilizado.
5. Gestionar memoria y variables en Jupyter Notebook para evitar que el kernel se bloquee durante entrenamientos largos.

## Descripción de los datos
El dataset se encuentra en `/datasets/car_data.csv` y contiene las siguientes columnas:

- `DateCrawled` — fecha de descarga del perfil.
- `VehicleType` — tipo de carrocería.
- `RegistrationYear` — año de matriculación.
- `Gearbox` — tipo de caja de cambios.
- `Power` — potencia (CV).
- `Model` — modelo del vehículo.
- `Mileage` — kilometraje en km.
- `RegistrationMonth` — mes de matriculación.
- `FuelType` — tipo de combustible.
- `Brand` — marca del vehículo.
- `NotRepaired` — vehículo con o sin reparación.
- `DateCreated` — fecha de creación del perfil.
- `NumberOfPictures` — número de fotos del vehículo.
- `PostalCode` — código postal del propietario.
- `LastSeen` — última vez que el usuario estuvo activo.
- `Price` — **objetivo a predecir** (en euros).

## Objetivo
Predecir el precio de los coches usados utilizando modelos de regresión y técnicas de aprendizaje automático, comparando precisión, velocidad de predicción y tiempo de entrenamiento.
