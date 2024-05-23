# Trabajo Final


> ## Introducción

En la era de la información, el uso de la inteligencia artificial (IA) se ha convertido en un componente fundamental para la toma de decisiones basadas en datos, es por ello que este proyecto tiene como objetivo desarrollar una aplicación de inteligencia artificial utilizando librerías de software libre y herramientas colaborativas, garantizando tanto la accesibilidad como la reproducibilidad de los resultados.

La aplicación desarrollada en este proyecto se centrará en el procesamiento y análisis de datos provenientes de dos datasets distintos: uno originado en un archivo CSV y otro almacenado en una base de datos, se hará uso de la librería Pandas para consumir y manipular la información de ambos datasets, facilitando así la integración y análisis de los datos.

Una vez integrados los datasets, se agregarán cinco columnas adicionales, generadas en función del contexto de los datos, estas nuevas columnas proporcionarán información derivada que enriquecerá el análisis y permitirá obtener insights más profundos, finalmente, para visualizar los resultados, se emplearán tres librerías de visualización: Matplotlib, Bokeh y Pywalker. Cada una de estas librerías será utilizada para crear dos visualizaciones, sumando un total de seis visualizaciones que presentarán de manera clara y comprensible las tendencias y patrones encontrados en los datos.

Para el desarrollo de este proyecto se utilizará un caso de estudio particular, que se centra en LendingClub, la plataforma de préstamos entre particulares más grande del mundo, con sede en San Francisco, California. LendingClub fue la primera empresa de préstamos entre particulares en registrar sus ofertas como valores con la Comisión de Bolsa y Valores (SEC) y en ofrecer la negociación de préstamos en un mercado secundario, resolver este caso de estudio nos dará una idea de cómo se resuelven problemas empresariales reales utilizando el análisis exploratorio de datos (EDA) y el aprendizaje automático (Machine Learning).

## 2. Marco teórico de las tecnologías/librerías usadas

Para el desarrollo de este proyecto se hizo uso de la metodología CRISP-DM, que sirve para llevar una estructura ordenada en la minería de datos, dicha metodología consta de 6 fases, que son las siguientes:

**1. Comprensión del negocio:**

LendingClub es una gran empresa que permite que la gente se preste dinero entre sí en San Francisco, en esta empresa, cada vez que alguien solicita un préstamo, la empresa tiene que decidir si debe darle el dinero o no, dependiendo del perfil del solicitante, sin embargo, esto presenta dos grandes problemas: se pueden perder buenos clientes si rechazan a alguien que puede devolver el dinero, y se puede perder dinero si se presta a alguien que no podría devolver el dinero.

Para gestionar estos riesgos, LendingClub utiliza datos históricos sobre solicitantes de préstamos anteriores y sus historiales de pago, este análisis de datos permite identificar patrones de incumplimiento, proporcionando una base sólida para predecir la probabilidad de que un nuevo solicitante incumpla, lo que ayuda a la empresa a tomar decisiones informadas, como negar el préstamo, reducir el monto del préstamo, o prestar a una tasa de interés más alta a aquellos solicitantes considerados riesgosos.

En el proceso de aprobación de préstamos, si se acepta la solicitud, pueden ocurrir tres escenarios: el préstamo puede ser totalmente pagado, estar en proceso de pago (actual), o ser incumplido, por otro lado, las solicitudes rechazadas no generan un historial de transacciones, por lo que no se dispone de esos datos. 

El objetivo principal de este análisis es minimizar las pérdidas crediticias mediante la identificación temprana de solicitantes riesgosos, optimizando así las decisiones de préstamo y mejorando la rentabilidad y seguridad financiera de LendingClub.

**2. Comprensión de los datos:**

Para abordar los riesgos asociados con la aprobación de préstamos en LendingClub, se utiliza un conjunto de datos detallado sobre los solicitantes de préstamos, este dataset incluye información esencial sobre el perfil del prestatario, los términos del préstamo, y los resultados de los préstamos anteriores.

A continuación se describe cada atributo del conjunto de datos, proporcionando una visión clara de las variables disponibles para el análisis.

------

1. **loan_amnt:** Cantidad del préstamo solicitado por el prestatario.
1. **term:** Número de pagos del préstamo en meses (36 o 60).
1. **int_rate:** Tasa de interés del préstamo.
1. **installment:** Pago mensual adeudado si se origina el préstamo.
1. **grade:** Grado del préstamo asignado por LendingClub.
1. **sub_grade:** Subgrado del préstamo asignado por LendingClub.
1. **emp_title:** Título del trabajo proporcionado por el prestatario.
1. **emp_length:** Tiempo de empleo en años (0-10, donde 0 significa menos de un año y 10 significa diez o más años).
1. **home_ownership:** Estado de propiedad de la vivienda (RENT, OWN, MORTGAGE, OTHER).
1. **annual_inc:** Ingresos anuales autodocumentados por el prestatario.
1. **verification_status:** Estado de verificación del ingreso (verificado, no verificado, fuente verificada).
1. **issue_d:** Mes en que se financió el préstamo.
1. **loan_status:** Estado actual del préstamo.
1. **purpose:** Propósito del préstamo según lo proporcionado por el prestatario.
1. **title:** Título del préstamo proporcionado por el prestatario.
1. **zip_code:** Los primeros 3 números del código postal del prestatario.
1. **addr_state:** Estado proporcionado por el prestatario.
1. **dti:** Relación deuda-ingreso del prestatario.
1. **earliest_cr_line:** Mes de apertura de la primera línea de crédito del prestatario.
1. **open_acc:** Número de líneas de crédito abiertas.
1. **pub_rec:** Número de registros públicos perjudiciales.
1. **revol_bal:** Saldo total de crédito rotativo.
1. **revol_util:** Tasa de utilización de la línea rotativa.
1. **total_acc:** Número total de líneas de crédito en el archivo de crédito del prestatario.
1. **initial_list_status:** Estado inicial de listado del préstamo (W, F).
1. **application_type:** Tipo de solicitud (individual o conjunta).
1. **mort_acc:** Número de cuentas hipotecarias.
1. **pub_rec_bankruptcies:** Número de quiebras de registros públicos.

------

**3. Preparación de los datos:**

La preparación de los datos es una fase crítica en el proceso de análisis de datos y minería de datos, en este apartado buscamos limpiar y transformar los datos brutos para que estén listos para el análisis, por lo que realizamos actividades como:

**Limpieza de datos:** Eliminamos los valores nulos, corregimos datos incorrectos o inconsistentes, también conocidos como valores atípicos y efectuamos un manejo de datos faltantes.

**Transformación de datos:** Se realiza la normalización y escalado de características, codificamos variables categóricas, en caso de existir, y creamos nuevas variables derivadas.

**Integración de datos:** Combinamos con múltiples fuentes de datos, en nuestro caso con una base de datos Postgress, para formar un único conjunto de datos.

**Reducción de datos:** Seleccionamos las características más relevantes para reducir la dimensionalidad del conjunto de datos y mejorar la eficiencia del análisis.

**4. Modelado:**

En el modelado se aplican técnicas de aprendizaje automático para crear modelos predictivos basados en los datos preparados, se comienza con la selección del modelo, donde se eligen los algoritmos de aprendizaje automático más adecuados para el problema en cuestión, tales como regresión logística, árboles de decisión o redes neuronales, luego, se entrena el modelo utilizando el conjunto de datos de entrenamiento para enseñarle a reconocer patrones y hacer predicciones. Durante este entrenamiento, se ajustan los hiperparámetros del modelo para optimizar su rendimiento y se emplea la validación cruzada, una técnica que divide los datos en múltiples subconjuntos, permitiendo validar la capacidad predictiva del modelo y evitando el sobreajuste, con el fin de asegurar que el modelo seleccionado sea robusto y eficiente para predecir el incumplimiento de préstamos.

**5. Evaluación:**

La evaluación es la fase en la que se mide el rendimiento del modelo para asegurarse de que cumple con los objetivos establecidos, aquí utilizamos diversas métricas de rendimiento, como precisión, recall, F1-score, AUC-ROC y error cuadrático medio, que proporcionan una visión detallada de la eficacia del modelo, El cual se compara con un conjunto de datos de prueba para verificar su capacidad de generalización a datos no vistos, lo que es crucial para asegurar su aplicabilidad en situaciones reales y se realiza un análisis profundo de los resultados obtenidos para entender cómo y por qué el modelo está funcionando de una manera particular, de ser necesario, se realizan ajustes adicionales al modelo o se repiten las fases de preparación y modelado para mejorar su rendimiento y garantizar que esté alineado con los objetivos del negocio.

**6. Despliegue:**

El despliegue es la fase final del proyecto donde el modelo desarrollado se pone en producción para ser utilizado en un entorno real, lo que implica la implementación del modelo, integrándolo en los sistemas existentes de la empresa, como aplicaciones web o sistemas de gestión de bases de datos, una vez en producción, el modelo debe ser monitoreado y mantenido regularmente para detectar y corregir problemas, asegurando que continúe siendo preciso y relevante con el tiempo, por lo cual es fundamental realizar actualizaciones periódicas y reentrenamientos del modelo con nuevos datos para mantener su eficacia.

### Librerias Usadas
Para llevar a cabo este proyecto, utilizamos una variedad de librerías de software libre que nos permiten realizar un análisis exhaustivo y una visualización detallada de los datos, estas herramientas nos facilitan la carga, manipulación e integración de los datos provenientes de diferentes fuentes, así como la creación de nuevas columnas derivadas y la generación de gráficos y representaciones visuales de alta calidad.A continuación explicaré en detalle cómo cada una de estas librerías contribuye al desarrollo del proyecto.


#### Pandas
Es una biblioteca de código abierto que se ha convertido en un pilar fundamental para la manipulación y análisis de datos en Python, su versatilidad y facilidad de uso la hacen indispensable para Data Scientists y desarrolladores, permitiendo cargar, alinear, manipular y fusionar datos con eficiencia, gracias a su capacidad para trabajar con DataFrames, tablas de datos bidimensionales, Pandas facilita el manejo de conjuntos de datos estructurados, ya sea para análisis estadístico, manipulación de datos tabulares o trabajo con series temporales. Además, Pandas ofrece una amplia gama de funcionalidades, desde importar y exportar datos en diversos formatos hasta limpieza de datos y operaciones avanzadas de agrupación y transformación.

Para los Data Scientists, Pandas brinda una serie de ventajas significativas, incluida la capacidad de manejar datos faltantes de manera eficaz, insertar o eliminar columnas en DataFrames con facilidad, y automatizar la alineación de datos con etiquetas. La herramienta de agrupación de datos de Pandas permite realizar operaciones complejas de agregación y transformación sobre conjuntos de datos, mientras que las funcionalidades de indexación inteligente y fusión flexible facilitan la manipulación de datos complejos. Además, su integración con otras bibliotecas de Python y su amplia comunidad de usuarios hacen de Pandas una opción confiable y poderosa para cualquier proyecto de análisis de datos. (DataScientest, 2023)

#### Numpy 
NumPy, la abreviatura de "Numerical Python", constituye una piedra angular en la programación científica de Python, ofreciendo una amplia gama de funcionalidades para manipular y analizar datos de forma eficiente, esta biblioteca de código abierto es esencial para diversas disciplinas, desde la Data Science hasta la ingeniería y las matemáticas, proporcionando herramientas poderosas para realizar operaciones matemáticas y estadísticas complejas, su integración con otros lenguajes como C/C++ y Fortran permite un rendimiento óptimo, convirtiéndola en una opción preferida para el procesamiento de datos a gran escala.

La estructura principal en NumPy es el "ndarray" (array multidimensional), que ofrece capacidades avanzadas para manipular datos homogéneos en matrices de varias dimensiones. Esto facilita la realización de operaciones multidimensionales y la reorganización eficiente de datos numéricos, se destaca por su eficiencia y versatilidad en el manejo de grandes volúmenes de datos, siendo una herramienta esencial para proyectos que requieren cálculos numéricos intensivos y análisis de datos complejos, además, su papel crucial como base para otras bibliotecas populares en Python, como TensorFlow y Scikit-learn, subraya su importancia en el ecosistema de la ciencia de datos y la programación científica en general. (DataScientest, 2023a)
#### Searborn
Seaborn se presenta como una biblioteca de visualización altamente versátil para la creación de gráficos estadísticos en Python. Destaca por sus atractivos estilos predeterminados y paletas de colores, que mejoran la presentación de los gráficos, y por su integración fluida con las estructuras de datos de Pandas y la potencia de Matplotlib, su objetivo principal es poner la visualización en el centro de la exploración y comprensión de datos, proporcionando una API que facilita el cambio entre diferentes representaciones visuales de las variables, promoviendo así una comprensión más profunda del conjunto de datos.

Seaborn abarca diversas categorías de trazados que abordan distintos aspectos de la relación entre variables, desde gráficos relacionales que exploran la relación entre dos variables, hasta gráficos categóricos que se centran en variables de tipo categórico, y gráficos de distribución que analizan distribuciones univariadas y bivariadas, además, incluye gráficos de regresión que proporcionan una guía visual para resaltar patrones en los datos, así como gráficos matriciales y cuadrículas de múltiples gráficos para un análisis visual más completo y detallado de los datos. GeeksforGeeks (2023)

3. Descripción del dataset usado
4. Descripción de los pasos realizados en el proyecto
  4.1. Incluir una breve descripción de las visualizaciones generadas

## Conclusiones
## Bibliografía
- DataScientest. (2023, 30 octubre). Pandas : La biblioteca de Python dedicada a la Data Science. Formación En Ciencia de Datos | DataScientest.com. https://datascientest.com/es/pandas-python

- DataScientest. (2023, 30 octubre). Pandas : La biblioteca de Python dedicada a la Data Science. Formación En Ciencia de Datos | DataScientest.com. https://datascientest.com/es/pandas-python

- GeeksforGeeks. (2023, 23 mayo). Introduction to Seaborn   Python. GeeksforGeeks. https://www.geeksforgeeks.org/introduction-to-seaborn-python/