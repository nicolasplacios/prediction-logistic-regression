# 🎯 Modelo Predictivo de Churn - Regresión Logística

Predicción de abandono de clientes bancarios utilizando Machine Learning.

## 📊 Resultados del Modelo

| Métrica | Valor |
|---------|-------|
| **AUC-ROC** | 0.83 |
| **Accuracy** | 86% |
| **Precision** | 84% |
| **Recall** | 86% |
| **F1-Score** | 84% |

## 🎯 Objetivo

Desarrollar un modelo de clasificación binaria para predecir qué clientes tienen mayor probabilidad de abandonar el banco, permitiendo implementar estrategias proactivas de retención.

## 📁 Dataset

**BankChurners.csv** - 10,127 registros de clientes bancarios

**Variables utilizadas:**
- `Customer_Age` - Edad del cliente
- `Months_on_book` - Meses como cliente del banco
- `Credit_Limit` - Límite de crédito
- `Total_Trans_Ct` - Total de transacciones
- `Avg_Utilization_Ratio` - Ratio promedio de utilización de crédito
- `Months_Inactive_12_mon` - Meses inactivos en los últimos 12 meses
- `Contacts_Count_12_mon` - Número de contactos en los últimos 12 meses

**Variable objetivo:**
- `Attrition_Flag` - Cliente abandonó (1) o se quedó (0)

## 🛠️ Tecnologías Utilizadas

- **Python 3.x**
- **Pandas** - Manipulación y análisis de datos
- **scikit-learn** - Entrenamiento del modelo y métricas
- **Matplotlib & Seaborn** - Visualizaciones

## 📈 Proceso de Desarrollo

### 1. Análisis Exploratorio
- Exploración de distribuciones de variables
- Identificación de valores atípicos
- Análisis de correlaciones

### 2. Preprocesamiento
- Limpieza de datos
- Transformación de variable objetivo (Attrited Customer → 1, Existing Customer → 0)
- Selección de features relevantes

### 3. Entrenamiento
- División train/test (70/30)
- Modelo: Regresión Logística (max_iter=1000)
- Validación cruzada

### 4. Evaluación
- Matriz de confusión
- Curva ROC
- Métricas de clasificación

## 📊 Visualizaciones Clave

### Matriz de Confusión
- **Verdaderos Negativos (Se quedó - Predicho correctamente):** 2,436
- **Falsos Positivos (Se quedó - Predicho abandonó):** 107
- **Falsos Negativos (Abandonó - Predicho se quedó):** 332
- **Verdaderos Positivos (Abandonó - Predicho correctamente):** 164

### Curva ROC
- **AUC = 0.83** - Excelente capacidad discriminativa del modelo

## 💡 Insights Clave

El modelo identificó que las variables más importantes para predecir churn son:

1. **Total_Trans_Ct** - Clientes con menos transacciones tienen mayor probabilidad de abandonar
2. **Avg_Utilization_Ratio** - Baja utilización de crédito correlaciona con abandono
3. **Months_Inactive_12_mon** - Inactividad es un fuerte predictor de churn
4. **Contacts_Count_12_mon** - Alto número de contactos puede indicar insatisfacción
```

## 📂 Estructura del Proyecto
prediction-logistic-regression/
│
├── README.md                    
├── logistica_binaria.ipynb         
├── matriz de confusión.png        
├── curva ROC.png               
```

## 🎓 Aplicaciones Prácticas

Este modelo puede ser utilizado por instituciones financieras para:

- **Identificar clientes en riesgo** de abandono antes de que se vayan
- **Priorizar esfuerzos de retención** en clientes con alta probabilidad de churn
- **Personalizar estrategias** basadas en las variables predictivas clave
- **Calcular ROI** de campañas de retención

## 📌 Próximas Mejoras

- [ ] Implementar feature engineering avanzado
- [ ] Probar otros algoritmos (Random Forest, XGBoost)
- [ ] Optimizar hiperparámetros con GridSearch
- [ ] Desarrollar API para predicciones en tiempo real
- [ ] Crear dashboard interactivo con Streamlit

## 👤 Autor

**Nicolás Palacios Aguinaga**

Estudiante de Ingeniería Industrial | Universidad de Lima  
Especialización en Supply Chain & Data Analytics

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)]([www.linkedin.com/in/nicolas-palacios-aguinaga-69b6b5238](https://www.linkedin.com/in/nicolas-palacios-aguinaga-69b6b5238?lipi=urn%3Ali%3Apage%3Ad_flagship3_profile_view_base_contact_details%3BKvVzcGiYROazt6cP9%2F9GLw%3D%3D))
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/nicolasplacios)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:nicolaspalaciosaguinaga@gmail.com)


