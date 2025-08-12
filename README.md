# 👵 Simulación de Detección de Beneficiarios de Pensión (InfoExperto)

Este proyecto replica de manera ética y simulada el proceso de detección de cónyuges sobrevivientes con posibilidad de acceder a una pensión por fallecimiento, utilizando lógica basada en la comparación de documentos (DNI).

---

## 🎯 Objetivo

Demostrar cómo, a partir de una base de fallecidos, se puede automatizar la búsqueda y organización de potenciales beneficiarios mediante el cruce de información estructurada (CUIL y DNI).

---

## 🔄 Proceso simulado

1. Se parte de una base de personas fallecidas con CUIL y DNI.
2. Se consulta una base externa simulada (InfoExperto) para obtener familiares relacionados.
3. Se exporta un Excel con esos familiares.
4. Se compara manualmente el DNI del fallecido con los familiares para identificar posibles cónyuges.
5. Se marca “relación confirmada” si hay coincidencia relevante.

---

## 🧠 Lógica aplicada

El cruce de información no se hace de forma automática, sino que se obtiene un listado de familiares relacionados a cada CUIL, y luego se compara visualmente el DNI del fallecido con el de los familiares detectados. Si hay coincidencia y se interpreta como cónyuge, se registra como tal.

---


---

## 🧠 Lógica aplicada

Para detectar posibles cónyuges sobrevivientes, se utilizó una lógica basada en la comparación de números de DNI. A partir del CUIL del fallecido se extrajo el DNI, y se cruzó con registros asociados en otra base simulada.

Si el DNI coincidía con un vínculo válido (conyugal), se registraba como “relación confirmada”.  
Este proceso imita el funcionamiento de herramientas como InfoExperto para consultas jurídicas o previsionales.

---

## 📂 Estructura del proyecto

| Carpeta/Archivo | Contenido |
|------------------|-----------|
| `data/fallecidos_simulados.csv` | Lista simulada de fallecidos con CUIL y DNI |
| `data/conyuges_detectados.csv` | Resultado del cruce, con conyuges identificados |
| `notebook/proceso_infoexperto.ipynb` | Notebook opcional explicando el flujo paso a paso |

---

## ⚠️ Importante

Este proyecto **no contiene datos reales**.  
Los nombres, CUILs y DNIs son inventados con fines exclusivamente demostrativos.  
Se realizó con fines educativos y respetando la privacidad de las personas.

---

👨‍💻 Realizado por Gonzalo Pavlovsky – Abril 2025
