# Trabajo Final
> ## Introducción
En la era de la información, el uso de la inteligencia artificial (IA) se ha convertido en un componente fundamental para la toma de decisiones basadas en datos, es por ello que este proyecto tiene como objetivo desarrollar una aplicación de inteligencia artificial utilizando librerías de software libre y herramientas colaborativas, garantizando tanto la accesibilidad como la reproducibilidad de los resultados.

La aplicación desarrollada en este proyecto se centrará en el procesamiento y análisis de datos provenientes de dos datasets distintos: uno originado en un archivo CSV y otro almacenado en una base de datos, se hará uso de la librería Pandas para consumir y manipular la información de ambos datasets, facilitando así la integración y análisis de los datos.

Una vez integrados los datasets, se agregarán cinco columnas adicionales, generadas en función del contexto de los datos, estas nuevas columnas proporcionarán información derivada que enriquecerá el análisis y permitirá obtener insights más profundos, finalmente, para visualizar los resultados, se emplearán tres librerías de visualización: Matplotlib, Bokeh y Pywalker. Cada una de estas librerías será utilizada para crear dos visualizaciones, sumando un total de seis visualizaciones que presentarán de manera clara y comprensible las tendencias y patrones encontrados en los datos.

Para el desarrollo de este proyecto se utilizará un caso de estudio particular, que se centra en LendingClub, la plataforma de préstamos entre particulares más grande del mundo, con sede en San Francisco, California. LendingClub fue la primera empresa de préstamos entre particulares en registrar sus ofertas como valores con la Comisión de Bolsa y Valores (SEC) y en ofrecer la negociación de préstamos en un mercado secundario, resolver este caso de estudio nos dará una idea de cómo se resuelven problemas empresariales reales utilizando el análisis exploratorio de datos (EDA) y el aprendizaje automático (Machine Learning).

## 2. Marco teórico de las tecnologías/librerías usadas
### Librerias Usadas
Para llevar a cabo este proyecto, utilizamos una variedad de librerías de software libre que nos permiten realizar un análisis exhaustivo y una visualización detallada de los datos, estas herramientas nos facilitan la carga, manipulación e integración de los datos provenientes de diferentes fuentes, así como la creación de nuevas columnas derivadas y la generación de gráficos y representaciones visuales de alta calidad.A continuación explicaré en detalle cómo cada una de estas librerías contribuye al desarrollo del proyecto.


#### Pandas
En el ámbito de la Computación y la Ciencia de Datos, pandas es una biblioteca de software que extiende las capacidades de NumPy para la manipulación y análisis de datos en Python. Esta herramienta es particularmente conocida por ofrecer estructuras de datos avanzadas y operaciones eficientes para trabajar con tablas numéricas y series temporales.

Una de sus características distintivas es la estructura de datos principal, el DataFrame, que permite la manipulación de datos con indexación integrada. La biblioteca proporciona herramientas para leer y escribir datos entre estructuras en memoria y diversos formatos de archivo. Además, facilita la alineación de datos, el manejo de valores faltantes, la reestructuración y segmentación de conjuntos de datos, así como la inserción y eliminación de columnas. Esto incluye funcionalidades avanzadas como la segmentación vertical basada en etiquetas y la segmentación horizontal de grandes conjuntos de datos, además de permitir una indexación sofisticada y eficiente. (Pandas: Herramienta Básica Para el Data Science, 2019)

#### Numpy

NumPy, abreviatura de "Numerical Python", es una biblioteca de código abierto en Python diseñada para la programación científica. Se utiliza ampliamente en Data Science, ingeniería, matemáticas y otras disciplinas científicas debido a su capacidad para manejar cálculos matemáticos y estadísticos complejos de manera eficiente. Esta herramienta es esencial para operaciones con matrices y arrays multidimensionales, y su integración con lenguajes como C/C++ y Fortran es sencilla.

La plataforma se basa en objetos multidimensionales llamados "arrays" y proporciona un conjunto de herramientas para la integración en Python. Combina las ventajas de C y Python, sirviendo como una alternativa poderosa a MATLAB. Los datos numéricos organizados en arrays permiten realizar funciones y operaciones multidimensionales, lo que simplifica enormemente muchas tareas en Data Science.

Lo que distingue a esta biblioteca es su capacidad para manejar cuadros y matrices de gran tamaño, necesarios en muchas técnicas de análisis de datos. Facilita la extracción de información valiosa mediante funciones matemáticas y estadísticas avanzadas. La estructura de datos principal, el "ndarray" (n-dimensional array), permite realizar operaciones complejas con pocas líneas de código, asegurando eficiencia y rendimiento. Además, otras bibliotecas populares como TensorFlow y Scikit-learn dependen en gran medida de estos arrays para realizar cálculos avanzados y multiplicaciones de matrices.(DataScientest, 2023c)
#### Searbon
Seaborn es una biblioteca para la creación de gráficos estadísticos en Python, basada en Matplotlib e integrada con las estructuras de Pandas. Esta herramienta simplifica el proceso de visualización y ofrece funciones avanzadas que permiten explorar y comprender los datos rápidamente. A través de sus capacidades de mapeo semántico y agregación estadística, Seaborn convierte datos complejos en visualizaciones claras y significativas, absorbiendo la complejidad inherente de Matplotlib.

Una de las principales ventajas de Seaborn es su capacidad para generar diversos tipos de visualizaciones, incluyendo gráficos relacionales, categóricos, de distribución y de regresión. Con su sintaxis simplificada y temas predeterminados atractivos, es ideal para la visualización estadística. Además, su integración con los data frames de Pandas supera a la de Matplotlib, proporcionando una extensión más amigable para crear gráficos de alta calidad en Python mediante métodos más sencillos y efectivos.(DataScientest, 2023e)
#### Scipy 
SciPy en Python es una biblioteca de código abierto diseñada para resolver problemas matemáticos, científicos, de ingeniería y técnicos, permite manipular y visualizar datos mediante una amplia gama de comandos de alto nivel en Python, y se basa en la extensión NumPy, también se pronuncia como "Sigh Pi".
Esta biblioteca es especialmente útil por sus numerosos subpaquetes que abordan problemas comunes en la computación científica. Es la más utilizada en su campo, solo superada por la biblioteca GNU para C/C++ o Matlab. Además de ser fácil de usar y comprender, ofrece una potente capacidad computacional y puede operar con matrices de NumPy.Campbell (2024)
#### Matplotlib
Matplotlib es una biblioteca esencial en Python para generar visualizaciones estáticas, cruciales en Ciencia de Datos y Machine Learning, como gráficos de líneas, de dispersión, histogramas y gráficos categóricos, aunque también soporta visualizaciones animadas e interactivas, estas no serán abordadas en este curso por su menor relevancia. Requiere conocimientos de programación en Python y depende de la biblioteca NumPy, la Academia Online ofrece cursos de Python y NumPy, proporcionando la base necesaria para trabajar con esta herramienta, que también se integra bien con otras bibliotecas como Pandas, TensorFlow, y Scikit-Learn.
Esta biblioteca es fundamental en diversas etapas del ciclo de vida de proyectos de Ciencia de Datos y Machine Learning. En Ciencia de Datos, facilita la limpieza de datos, el análisis exploratorio y la comunicación de resultados, en Machine Learning, es valiosa para el pre-procesamiento de datos, la extracción de características y la construcción de modelos, convirtiéndose en una herramienta indispensable para desarrollar visualizaciones efectivas y comprensibles.(Codificando Bits, s. f.)

#### hvplot pandas
HV Plot es una biblioteca de visualización que facilita la creación de gráficos interactivos a partir de datos en contenedores de datos de Python. Se destaca especialmente en su integración con Pandas, uno de los contenedores de datos más utilizados en el ecosistema de Python, permitiendo generar visualizaciones dinámicas y atractivas.(Crea gráficos interactivos en Python con hvPlot, 2024)

#### Tensorflow
ensorFlow es una biblioteca de código abierto esencial para el desarrollo de inteligencia artificial y aprendizaje automático, creada por Google para abordar las necesidades de las redes neuronales artificiales, permite construir y entrenar redes neuronales que detectan patrones y razonamientos similares a los humanos.

Además de su capacidad para trabajar con redes neuronales, TensorFlow es multiplataforma, compatible con GPUs, CPUs e incluso con unidades de procesamiento de tensores (TPUs), su papel es crucial en la creación e implementación de modelos de aprendizaje automático, facilitando la automatización de numerosos procesos mediante APIs intuitivas que simplifican la creación y entrenamiento de estos modelos. (¿Qué Es TensorFlow y Para Qué Sirve?, 2024c)
#### SQLAlchemy
SQLAlchemy es una herramienta esencial en el ecosistema de Python para facilitar el acceso y la manipulación de bases de datos relacionales. Ofrece una abstracción independiente del motor de la base de datos, lo que permite la compatibilidad con una variedad de sistemas de gestión de bases de datos populares como PostgreSQL, MySQL, Oracle y SQLite. Su funcionalidad principal radica en su mapeo objeto-relacional (ORM), que traduce las estructuras de datos de la base de datos en clases Python y las operaciones en sentencias SQL de manera automática. Esto simplifica significativamente el desarrollo de aplicaciones al permitir que los desarrolladores interactúen con la base de datos utilizando objetos y métodos familiares en Python, en lugar de tener que escribir consultas SQL directamente.

Además de su ORM, SQLAlchemy ofrece una interfaz uniforme para interactuar con diversos controladores de bases de datos Python que siguen el estándar DBAPI. Esta integración simplifica aún más el proceso de acceso a la base de datos al proporcionar una capa de abstracción que permite a los desarrolladores cambiar fácilmente entre diferentes motores de base de datos sin tener que modificar mucho el código.(J2logo,2022)

#### Configparser
La biblioteca ConfigParser de Python es una herramienta esencial para la lectura y escritura de archivos de configuración en formato INI, los cuales son vitales en el desarrollo de software al permitir a los usuarios ajustar el comportamiento de la aplicación según sus necesidades. ConfigParser ofrece una interfaz intuitiva para acceder y modificar los valores de configuración en el archivo INI, lo que facilita una gestión eficiente de la configuración de la aplicación. Su estructura organizada y legible simplifica tanto a los desarrolladores como a los usuarios la comprensión y modificación de la configuración de la aplicación, mejorando así la experiencia del usuario y la flexibilidad del software.(Juanweb, 2023)
#### Potly

Plotly, una empresa con sede en Montreal, no solo es reconocida por su librería Python, sino que también ofrece una variedad de herramientas para la visualización y análisis de datos. Entre estas herramientas se encuentra Python Dash, un framework para el desarrollo de aplicaciones web, y Chart Studio, una infraestructura de software para almacenar gráficos de forma pública o privada, si bien Plotly se destaca por su versatilidad y capacidad para crear gráficos complejos en varios lenguajes de programación, incluyendo Python, su diferencia principal con la librería más antigua Matplotlib radica en su enfoque colaborativo e interactivo. Plotly proporciona un servicio web que permite compartir y colaborar en la creación de gráficos, además de ofrecer más de 40 tipos de gráficos, desde los clásicos hasta interactivos y en 3D, otras sublibrerías de Plotly, como plotly.offline, plotly.plotly y plotly.graph_objects, proporcionan funciones adicionales para personalizar y trabajar con gráficos de manera más eficiente.(Daniel, 2023)
(Daniel, 2023)
#### Warning
La biblioteca warning en Python es útil en análisis de datos por su capacidad para gestionar advertencias o mensajes informativos emitidos por el intérprete durante la ejecución del código. Estas advertencias pueden ser útiles para identificar posibles problemas en los datos o en el código mismo. Por ejemplo, Python puede emitir advertencias sobre el uso de funciones obsoletas, la conversión implícita de tipos de datos, o la detección de valores atípicos durante operaciones matemáticas. Al capturar y gestionar estas advertencias con la biblioteca warning, los analistas de datos pueden tomar decisiones informadas sobre cómo manejarlas, ya sea ignorándolas, registrándolas para su posterior análisis o tomando medidas correctivas según sea necesario. (Warnings — Warning Control, 2024.)
#### Shap
SHAP, o Shapley Additive Explanations, es un marco teórico y una biblioteca de Python utilizados para explicar los resultados de los modelos de Machine Learning. "Explicar" en este contexto implica revelar cómo cada característica, como la edad o el género, influyó en una decisión de predicción específica, similar a comprender la contribución de cada jugador en un equipo de fútbol para ganar un partido. SHAP asigna valores de importancia a cada característica en una predicción, facilitando la comprensión de su influencia en los resultados, su funcionamiento implica establecer un valor base, evaluar cómo cambia la predicción al quitar características y calcular la contribución de cada una. Los valores SHAP resultantes indican cuánto contribuye cada característica a la predicción final, brindando una visión detallada de su impacto en los resultados del modelo de Machine Learning.(Skillsbox, 2023)
#### Pickle
El módulo Pickle de Python es una opción popular para la serialización y deserialización de datos debido a su capacidad para manejar una amplia variedad de tipos de datos integrados de Python, conservando el estado preciso de los objetos serializados. A diferencia de otros formatos como JSON, Pickle puede gestionar tuplas y objetos datetime, y es especialmente útil para estructuras recursivas al escribir un objeto una sola vez. Además, ofrece flexibilidad al deserializar objetos, permitiendo guardar y recuperar múltiples variables en archivos Pickle sin necesidad de modificar el código, lo que garantiza que los datos se restauren exactamente como estaban previamente.(Datacamp, 2024)
#### Joblib
Joblib es una biblioteca de Python de código abierto que simplifica tareas computacionalmente intensivas al facilitar el procesamiento paralelo, el almacenamiento en caché de resultados y la distribución de tareas, al permitir la paralelización de operaciones, Joblib acelera los cálculos y reduce el tiempo de ejecución global, para utilizar Joblib, es necesario instalarlo con pip e importar los módulos necesarios en el script de Python. La biblioteca ofrece características como la paralelización con la función Parallel y el almacenamiento en caché con la función Memory, lo que mejora el rendimiento evitando el cálculo repetido. Una de las principales ventajas de Joblib es su capacidad para aprovechar múltiples núcleos de procesador para la ejecución paralela, reduciendo así el tiempo de ejecución para tareas intensivas en recursos. Además, su eficiente mecanismo de almacenamiento en caché ayuda a recuperar resultados previamente calculados, optimizando aún más el rendimiento y facilitando la distribución de tareas entre diferentes núcleos o nodos de computación.(Melanie, 2024)

- Para el desarrollo de este proyecto se hizo uso de la metodología CRISP-DM, que sirve para llevar una estructura ordenada en la minería de datos, dicha metodología consta de 6 fases, que son las siguientes:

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


## Descripción del dataset usado

Este dataset contiene toda la información de LendingClub que se encuentra en su sitio web. Los archivos de préstamos aceptados y rechazados están separados. Los puntajes FICO, que solo se pueden descargar cuando inicia sesión en LendingClub, también están incluidos en los préstamos aceptados.
Contiene un total de 93 variables y 1 296 572 registros

## Descripción de los pasos realizados en el proyecto

  4.1. Incluir una breve descripción de las visualizaciones generadas
![WhatsApp Image 2024-05-22 at 7 46 50 PM](https://github.com/herramientas-ia-maestria-aa2024/trabajo-final-grupo10/assets/56032605/2cb11813-d33b-4348-8fab-c0dd3c90cfe7)

En esta gráfica se representa los estados de Estados Unidos, donde más prestamos realiza la gente, esta gráfica fue hecha a partir de la librería plotly

![WhatsApp Image 2024-05-22 at 8 09 33 PM](https://github.com/herramientas-ia-maestria-aa2024/trabajo-final-grupo10/assets/56032605/d5b8cfa5-2dbb-4844-8027-57a4d6a06099)

Esta gráfica se representa los tipos de préstamos relacionados con el estado del préstamos, haciendo la comparativa de de las barras azules que si han pagado y las barras naranjas quedando como deudores

![WhatsApp Image 2024-05-22 at 7 52 12 PM](https://github.com/herramientas-ia-maestria-aa2024/trabajo-final-grupo10/assets/56032605/e2e19f62-fa65-4f78-99f7-e9c57ab218a4)

Estas gráficas muestran el número de pagos de los préstamos para los meses que se solicitaron, así como la propiedad de la persona que solicita el préstamo, la tercera muestran dónde se encuentra el préstamo y la cuarta muestran el propósito por el cual solicitaron el préstamo.

![gw chart 165821](https://github.com/herramientas-ia-maestria-aa2024/trabajo-final-grupo10/assets/56032548/437a26e8-3d39-4676-9421-1e8d86545124)

En esta gráfica se representa la fecha en la que se cumplió el pago total del préstamo

![gw chart 179413](https://github.com/herramientas-ia-maestria-aa2024/trabajo-final-grupo10/assets/56032548/d0698168-2e7a-441b-b2b7-2a6d11027f62)

Se observa los años en en los que el cliente es trabajador y el medio por el cual esta solicitando el préstamo  

## 5. Conclusiones

1. La aplicación puede integrar datos de dos fuentes heterogéneas utilizando Pandas, lo que demuestra la versatilidad y capacidad de esta librería para manejar diversos formatos y orígenes de datos.
2. El proyecto demuestra cómo estas técnicas pueden usarse para obtener insights útiles y tomar decisiones informadas en un entorno empresarial a través del análisis exploratorio de datos (EDA) y el aprendizaje automático. Esto demuestra la relevancia del EDA y el ML en la mejora de procesos comerciales y la resolución de problemas complejos.
3. El caso de estudio de LendingClub ofrece un contexto real y relevante para la aplicación de técnicas de aprendizaje automático y análisis de datos. Este método práctico no solo demuestra cómo se pueden aplicar ideas teóricas, sino que también ofrece soluciones concretas a problemas empresariales que ocurren en el mundo real.
4. El uso de tres librerías de visualización (Matplotlib, Bokeh y Pywalker) para crear un total de seis visualizaciones garantiza una representación clara y comprensible de los resultados. Cada librería tiene sus propias fortalezas, ofreciendo una amplia gama de técnicas visuales que se adaptan a una variedad de tipos de análisis y audiencias.

## 6. Bibliografía
- https://www.kaggle.com/datasets/wordsforthewise/lending-club
- DataScientest. (2023c, octubre 30). NumPy : La biblioteca de Python más utilizada en Data Science. Formación En Ciencia de Datos | DataScientest.com.https://datascientest.com/es/numpy-la-biblioteca-python
- Pandas: herramienta básica para el Data Science. (2019, 8 abril). Máster En Data Science. https://www.master-data-scientist.com/pandas-herramienta- data-science/
- DataScientest. (2023e, octubre 30). Seaborn: todo sobre la herramienta de Data Visualization Python. Formación En Ciencia de Datos | DataScientest.com. https://datascientest.com/es/seaborn-la-herramienta-de-data-visualization-python#:~:text=Seaborn%20es%20una%20biblioteca%20para,y%20comprender%20r%C3%A1pidamente%20los%20datos.
- Campbell, S. (2024, 9 marzo). SciPy in Python Tutorial: What is, Library, Function & Examples. Guru99. https://www.guru99.com/es/scipy-tutorial.html
- Codificando Bits. (s. f.). 1 - Qué Es Matplotlib y Su Importancia En la Ciencia de Datos y el Machine Learning | Codificando Bits. https://www.codificandobits.com/curso/matplotlib-ciencia-de-datos-machine-learning/1-que-es-matplotlib-e-importancia-ciencia-de-datos-machine-learning/
Crea gráficos interactivos en Python con hvPlot. (2024). Toolify.ai. Recuperado el 28 de mayo de 2024, de https://www.toolify.ai/es/ai-news-es/crea-grficos-interactivos-en-python-con-hvplot-606261
- ¿Qué es TensorFlow y para qué sirve? (2024c, abril 11). ¿Qué Es TensorFlow y Para Qué Sirve? https://www.incentro.com/es-ES/blog/que-es-tensorflow
- J2logo. (2022, 16 enero). SQLAlchemy. Tutorial de Python SQLAlchemy. Guía de inicio. J2LOGO. https://j2logo.com/python/sqlalchemy-tutorial-de-python-sqlalchemy-guia-de-inicio/
- Juanweb. (2023, 30 septiembre). Gestión de Configuraciones con ConfigParser en Python. CodigosPython. https://codigospython.com/gestion-de-configuraciones-con-configparser-en-python/
- Daniel. (2023, 30 octubre). Hacer Data Visualisation gracias a Plotly. Formación En Ciencia de Datos | DataScientest.com. https://datascientest.com/es/hacer-data-visualisation-con-plotly
- warnings — Warning control. (2024). Python Documentation. https://docs.python.org/es/3/library/warnings.html
- Skillsbox. (2023, 21 septiembre). SHAP, una Liberia de Python para la interpretabilidad de modelos de Machine Learning. Medium. https://medium.com/@Skillsbox/shap-una-liberia-de-python-para-la-interpretabilidad-de-modelos-de-machine-learning-d111c4bed8a8
- (2024). Datacamp.com. Recuperado el 28 de mayo de 2024, de https://www.datacamp.com/es/tutorial/pickle-python-tutorial
- Melanie. (2024, 6 marzo). Joblib: What is this Python library? How do I use it? Data Science Courses | DataScientest. https://datascientest.com/en/joblib-what-is-this-python-library-how-do-i-use-it
