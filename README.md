# Predicción de Abandono de Clientes (Customer Churn Prediction) 📈

## 📌 Descripción del Proyecto
Este proyecto busca **predecir y entender el abandono de clientes** usando análisis de datos y *machine learning*.  
El objetivo es identificar los factores clave que llevan a la cancelación del servicio para proponer **estrategias de retención efectivas**.

---

## ⚙️ Preprocesamiento de Datos
- Se eliminó la columna **`customerID`**.  
- Las variables categóricas se transformaron con **One-Hot Encoding**.  
- Se manejaron valores faltantes en **`account_Charges_Total`**, rellenándolos con la **mediana**.  
- División de datos: **80% entrenamiento / 20% prueba**, estratificando por clientes que abandonan.  

---

## 🤖 Modelos de Machine Learning
Se entrenaron dos modelos principales:

1. **Regresión Logística**  
   - Se aplicó **normalización** a las variables numéricas (modelo sensible a la escala).  

2. **Random Forest**  
   - No requirió normalización (árboles insensibles a la escala).  

---

## 📊 Evaluación y Comparación de Modelos

| Modelo              | Exactitud | Recall (Churn = Sí) | F1-score (Churn = Sí) |
|---------------------|-----------|----------------------|------------------------|
| Regresión Logística | **80.33%** | **54%**              | **59%**               |
| Random Forest       | 79.78%    | 46%                  | 54%                   |

✅ **Conclusión:** La **Regresión Logística** tuvo mejor desempeño general, especialmente en *Recall*, lo que la hace más efectiva para identificar a clientes que realmente abandonan.  
⚠️ Ambos modelos muestran posible **underfitting**, sugiriendo que aún no capturan completamente las complejidades del churn.  

---

## 🔑 Factores Clave de Cancelación
- **Contratos Mes a Mes** → Mayor riesgo de abandono.  
- **Baja Antigüedad (customer_tenure)** → Clientes nuevos son más propensos a irse.  
- **Servicio de Fibra Óptica** → Mayor probabilidad de cancelación (expectativas altas de servicio).  
- **Método de Pago "Cheque Electrónico"** → Mayor riesgo de abandono.  
- **Altos Cargos Mensuales** → Relacionados con mayor propensión a cancelar.  

---

## 🎯 Estrategias de Retención Propuestas
- **Incentivar Contratos Largos** → Beneficios por migrar de mes a mes a planes anuales.  
- **Programas para Clientes Nuevos** → Soporte y engagement temprano.  
- **Mejorar Servicio de Fibra Óptica** → Optimizar calidad y soporte técnico.  
- **Optimizar Métodos de Pago** → Promover opciones más estables y convenientes.  
- **Personalizar Planes de Precios** → Alinear costos con el valor percibido.  

---

## 🛠️ Tecnologías Utilizadas
- **Python**  
  - Pandas  
  - NumPy  
  - Scikit-learn  
  - Matplotlib  
  - Seaborn  

---
