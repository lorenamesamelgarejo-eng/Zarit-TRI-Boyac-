# Propiedades psicométricas de la Escala de Sobrecarga del Cuidador de Zarit con datos de rutina (Boyacá, Colombia)

Código de R del análisis del artículo *Propiedades psicométricas de la Escala de Sobrecarga del Cuidador de Zarit en población no seleccionada por diagnóstico con datos de rutina en Boyacá, Colombia*.

## Datos

Los datos provienen del Sistema de Información de Base Comunitaria (SIBACOM) del Plan Integral de Cuidado Familiar y pertenecen a la Secretaría de Salud de Boyacá. No se comparten. La base se seudonimizó antes del análisis, fuera de este repositorio, y ningún script contiene identificadores ni la clave de seudonimización.

Para correr el código se necesita la base seudonimizada `zarit_2023_2025_seud.csv` en la raíz del proyecto.

## Cómo correrlo

1. Abrir `zarit-tri.Rproj` en RStudio, o fijar la carpeta de trabajo en la raíz del proyecto.
2. Correr `source("R/_run_all.R")`. `R/00_setup.R` instala los paquetes que falten, fija la semilla y crea las carpetas `data/processed`, `output/tablas` y `output/figuras`.

Cada script se puede correr por separado siguiendo el orden de `_run_all.R`.

## Estructura

| Scripts | Contenido |
| --- | --- |
| `00`–`03b` | Preparación, muestra analítica y partición por municipio (descubrimiento, calibración y confirmación) |
| `04`, `05`, `D01`–`D03` | Descriptivos, calidad de respuesta y características sociodemográficas |
| `06`–`14` | Teoría de respuesta al ítem: categorías, dimensionalidad, supuestos, GRM, información, DIF y puntos de corte |
| `20`–`27` | Análisis Rasch por año, incluido el esquema de tres categorías (`26B`) |
| `28`, `28b` | Sensibilidad al modelo: GRM y Rasch con cinco y tres categorías en la muestra principal |

## Software

R 4.6.1 con mirt, psychotools, eRm, mokken, EGAnet, lavaan, psych y tidyverse. Se utilizó IA generativa (Claude, Anthropic) como apoyo en la escritura y depuración del código; los autores verificaron los resultados ejecutando el código.
