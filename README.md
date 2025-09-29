[README_dataset.md](https://github.com/user-attachments/files/22586898/README_dataset.md)

# Student Dropout Synthetic Dataset

Este dataset sintético fue generado para la actividad "SUPERVISED vs UNSUPERVISED LEARNING".

**Contenido**
- student_dropout_dataset.csv: 500 registros de estudiantes de primer año.

**Variables (columnas)**
- student_id: Identificador entero.
- age: Edad (años), entero, rango aproximado 16-30.
- gender: Categórica ('Male','Female','Other').
- place_of_origin: Categórica ('Local','OtherCity','OutOfCountry').
- high_school_avg: Promedio de bachillerato, escala 0-5 (float). Se introdujeron valores nulos (~5%).
- admission_test: Puntaje de admisión 0-100 (float). Se introdujeron valores nulos (~3%) y outliers (valores extremos: 120, 0, 999).
- first_semester_avg: Promedio primer semestre, escala 0-5 (float). Calculado correlacionado con HS y admission_test.
- socioeconomic_level: Nivel socioeconómico (1 a 6), entero.
- monthly_family_income_kCOP: Ingreso familiar mensual en miles de COP (kCOP). Se introdujeron nulos (~4%) y outliers (valores extremadamente altos).
- scholarship: 'Yes'/'No' indicador de beca; algunos nulos (~2%) intencionales.
- loan: 'Yes'/'No'.
- financial_aid: 'Yes'/'No'.
- dropout: Variable objetivo 'Yes'/'No' (el dataset contiene una etiqueta sintética calculada a partir de otras variables; prevalencia de dropout es variable).

**Cómo se generó la variable objetivo (dropout)**
Se usó una función tipo logit donde aumentan la probabilidad de abandono:
- primer_semester_avg baja,
- nivel socioeconómico bajo,
- ausencia de beca,
- ingreso familiar bajo,
más ruido aleatorio. Se muestrea la etiqueta con esa probabilidad para obtener 'Yes'/'No'.

**Cómo se introdujeron nulos y outliers**
- Nulos: se seleccionaron índices aleatorios para cada columna requerida y se asignaron NaN.
- Outliers: se seleccionaron ~1% de filas para asignar valores extremos en 'admission_test' y 'monthly_family_income_kCOP'.

**Recomendaciones para el análisis**
- Al preparar un modelo supervisado, tratar nulos (imputación), detectar y procesar outliers, codificar categóricos (one-hot o target encoding), escalado si aplica, y dividir en train/test/val.
- Para reproducir el dataset, se puede usar el script que generó este archivo (se puede copiar/pegar desde el código que acompañó esta entrega).

