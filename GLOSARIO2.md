A continuación presento el glosario para el diagrama de clases del caso planteado.

****Actor:**** Es la persona que desempeña un papel escénico en las series. Se relaciona con la clase persona ya que hereda sus atributos y adicionalmente la clase actor puede tener atributos adicionales como salario, etc. Se relaciona con las series de manera que un actor puede estar en varias series, como también una serie esta conformada por varios actores.

****Categoría:**** Esta clase indica la clasificación de una serie de acuerdo a su contenido el cual podría ser drama, ciencia ficción, aventura, entre otras. Esta clase es importante ya que permite a los usuarios acceder a los tipos de series de a cuerdo a sus preferencias. Una categoría tiene muchas series, como una serie puede estar clasificada dentro de varias categorías. Director: Es la persona que guía la puesta en escena. Se relaciona con la clase persona ya que hereda sus atributos y adicionalmente la clase actor puede tener atributos adicionales. En esta clase el director puede ser director de una o varias series, entendiéndose que podría ser la primera serie que dirige al inicio de su carrera. De igual forma una serie puede ser dirigida por un director o por varios considerándose que si son varios director habrá un director principal.

****Episodio:**** El episodio es la puesta en escena del contenido que quiere transmitir la producción. La suma de episodios conforman la serie.
Persona: La persona es la clase padre que contiene atributos generales y que son heredados al actor y director.

****Planes:**** La clase planes son las características en cuanto a calidad de video, velocidad, que adquiere un usuario y por el cual deberá realizar un pago con alguna frecuencia de tiempo (mensual, trimestral, anual, entre otras).

****Plataforma:**** La plataforma es el medio mediante el cual será transmitida una serie. Una serie puede estar suscrita a diferentes plataformas como también en una plataforma siempre van a transmitirse diferentes series. La relación con plantes es de tipo agregación considerando que pueden existir plataformas que no son de pago, es decir, que sin que exista un plan puede haber alguna plataforma puede haber streaming de series.

****Serie:**** Una serie se denomina al conjunto de episodios los cuales por lo general tienen una secuencia progresiva, una serie puede estar en mas de una categoría. Se establece una relación de composición entre serie y episodio al no existir serie sino hay episodios. En esta relación una serie esta conformada por varios episodios ya que tuviera un solo episodio estaría fuera de la categoría denominada serie.

LINK DEL MODELO CONCEPTUAL: https://app.genmymodel.com/api/projects/_HoNVgDhlEe6XB7IKjUVJvw/diagrams/_HoN8kjhlEe6XB7IKjUVJvw/svg

