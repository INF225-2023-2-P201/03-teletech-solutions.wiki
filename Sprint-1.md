![Sprint1](https://github.com/INF225-2023-2-P201/03-teletech-solutions/assets/110255043/c4ede783-dce9-41f9-b0ef-de412cb1962b)

*Agregar explicación de lo que se hizo en cada apartado aquí*

## Gianfranco Rolla/Felipe Rodríguez: Diseños iniciales para realizar un prototipo de interfaz gráfica de usuario.

En este apartado nos dedicamos a diseñar una interfaz de usuario inicial que permitiera a los usuarios interactuar con nuestra aplicación.

En particular, nuestro enfoque fue crear una disposición de pantalla que permitiera a los usuarios realizar acciones de manera eficiente. Para esto, ideamos una interfaz con un cuadro de texto en la parte izquierda, destinado a la entrada de comandos y configuraciones de red. En la parte derecha, habilitamos un cuadro de respuesta que proporcionaría la retroalimentación del sistema a los usuarios.

En paralelo con el diseño de la GUI, también llevamos a cabo investigaciones exhaustivas sobre cómo integrar la funcionalidad de manipulación de redes en la interfaz gráfica. Reconocemos que esta es una parte crucial de nuestro proyecto y estamos comprometidos en encontrar la mejor manera de hacerlo. 

* [Código del prototipo de interfaz](https://github.com/INF225-2023-2-P201/03-teletech-solutions/blob/main/Prototipo_interfaz.html)

## Jorge Rojas/Sergio Rojas: Investigación para comenzar con los comandos mediante NPL, enfocado al ping a otros usuarios.

En esta demostración de investigación sobre el procesamiento de lenguaje natural (NLP), se exploró el uso de la biblioteca spaCy para analizar texto en español. El objetivo es entender cómo spaCy puede ser útil en un proyecto que involucra el procesamiento de lenguaje natural. Primero, se instaló la biblioteca spaCy utilizando pip. Luego, se cargó el modelo en español 'es_core_news_sm' para realizar el análisis de texto. A continuación, se realizaron varias demostraciones de cómo spaCy puede analizar y procesar texto:

1. Análisis de una Oración: Se mostró cómo spaCy puede analizar una oración en términos de las palabras individuales que la componen.

2. Análisis de Palabras y Categorización: Se demostró cómo spaCy puede categorizar cada palabra en una oración según su tipo, como verbo, sustantivo, adjetivo, etc.

3. Análisis de Frases: Se mostró cómo spaCy puede dividir un texto en frases. Esto es útil para comprender la estructura de un texto más largo.

4. Identificación de Frases Relevantes: spaCy también puede identificar las palabras o frases más importantes en una oración o texto, lo que puede ser útil para resumir el contenido.

5. Visualización del Análisis: Se utilizó la función displacy de spaCy para visualizar cómo spaCy analiza la estructura gramatical de una oración. Esto proporciona una representación gráfica de las relaciones entre las palabras.

Se seguirá la investigación y se incrementará este [código](https://github.com/INF225-2023-2-P201/03-teletech-solutions/blob/main/Demo_NPL.ipynb) (Demo_NPL.ipynb) para lograr el código final.


## Ariel Bravo/Patricio Salvatierra: Creación de Base de datos y Red local.

En este apartado nos dedicamos a diseñar, crear e implementar una red local con un firewall, un router, dos switch y cuatro ordenadores(Usuarios), una vez creada y configurada la red con las IPs de cada usuario y las subredes a utilizar se crea una base de datos utilizando MySQL donde se almacenaran los datos relevantes de los usuarios (IPs, Mascara, número de laptop designado).

Con lo anterior podemos tener una base para trabajar en las peticiones que se realizaran mas adelante y además se tendrá otro apartado dentro de la base de datos en la cual se almacenaran querys que luego serán utilizadas para la traducción del lenguaje natural a los comandos cisco.