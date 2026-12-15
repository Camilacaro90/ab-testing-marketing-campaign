# Evaluación de Campaña Publicitaria mediante A/B Testing
Para mejor visualización: https://www.kaggle.com/code/cami123111/evaluaci-n-de-campa-a-publicitaria-mediante-a-b

Análisis estadístico y de negocio en Python para evaluar el impacto real de una campaña publicitaria digital (`ad`) frente a un grupo de control (`psa`) sobre una muestra de **588.101 usuarios**.

---

##  Problema de Negocio
Determinar si mostrar un anuncio comercial incrementa de forma estadísticamente significativa la tasa de compra frente a no mostrar publicidad, cuantificar qué porcentaje de las ventas es atribuible directamente a la campaña y definir reglas para optimizar el presupuesto de marketing.

---

## Resultados Clave

| Métrica | Grupo Anuncio (`ad`) | Grupo Control (`psa`) | Impacto / Resultado |
| :--- | :---: | :---: | :---: |
| **Usuarios Totales** | 564.577 | 23.524 | Muestra validada |
| **Conversiones (Compras)** | 14.423 | 420 | — |
| **Tasa de Conversión** | **2,55%** | **1,79%** | **+0,76 puntos porcentuales** |
| **Lift (Crecimiento Relativo)** | — | — | **+43,09%** sobre venta base |
| **Atribución Directa** | — | — | **30,12%** de ventas netas (4.343 compras) |
| **Significancia Estadística** | — | — | **p-valor = 0.0** ($p < 0.05$, Chi-Cuadrado) |

---

##  Hallazgos y Recomendaciones Accionables

1. **Escalar la campaña:** El aumento de +0,76 puntos porcentuales en conversión está estadísticamente comprobado ($p < 0,05$), descartando que sea producto del azar.
2. **Fijar un tope de frecuencia (Frequency Cap) en 100 anuncios:** El mayor salto de conversión ocurre entre **51 y 100 impactos por usuario** (~11,6% de compra). Superar los 100 anuncios no mejora la conversión y genera gasto innecesario y fatiga de audiencia.
3. **Priorizar pauta los lunes y martes:** Son los días con mayor tasa de conversión (**3,3%** y **3,0%** respectivamente), ideales para concentrar el presupuesto diario.
4. **Limitación y siguiente paso:** El dataset registra el total acumulado de anuncios sin marcas de tiempo exactas; en producción se recomienda cruzar los eventos con el calendario de pauta para establecer un límite de frecuencia diario.

---

##  Herramientas Utilizadas
* **Lenguaje:** Python 3
* **Librerías:** `pandas`, `numpy`, `scipy.stats` (Prueba Chi-Cuadrado), `matplotlib`, `seaborn`
* **Archivos:**
  * `Optimización_de_Campaña_Publicitaria_mediante_A_B_Testing.ipynb`: Notebook completo con limpieza, análisis exploratorio, test de hipótesis y visualizaciones.
  * `marketing_AB.csv`: Dataset utilizado para el análisis.
