# diagrama de clases y glosario de términos

[enlace de diagrama de clases en genmymodel] (https://app.genmymodel.com/api/projects/_edN8YPtyEe2JlLbgf0QSMg/diagrams/_edN8Y_tyEe2JlLbgf0QSMg/svg)

Aplicación: Programa informático diseñado para realizar una función específica o resolver un problema concreto. En este caso, la aplicación se refiere a un software de consulta de información sobre series de televisión.

Serie: Producción audiovisual compuesta por varios episodios o capítulos enlazados entre sí. En el contexto de esta aplicación, se refiere a las distintas series de televisión que se pueden ver.

Categorías: Conjunto o grupo en el que se clasifican las series según su temática o género. Las categorías mencionadas en el texto son acción, drama y romance, ejemplos de posibles géneros a los que puede pertenecer una serie.

Directores: Personas responsables de la dirección creativa de una serie, es decir, que supervisan y coordinan la producción de los episodios. La solicitud debe contener información como el nombre, la fotografía y las series en las que han trabajado los directores.

Actores: son las personas que interpretan a los personajes de una serie. En la solicitud se pedirán datos como el nombre, la fotografía, la descripción y la serie en la que han aparecido los actores.

Episodios: partes individuales de una serie que cuentan parte de la historia. La aplicación pedirá información como el nombre, un resumen y la duración de cada episodio.

Plataformas: los servicios o canales en los que se emite o puede verse la serie. El texto menciona que las series se emiten en diferentes plataformas. Por lo tanto, se te pedirán datos como el nombre, la página web y los planes y precios que ofrecen.

planes: son las deferentes tarifas económicas que manejan las plataformas para que las personas adquieran sus servicios por un tiempo determinado.

RELACIONES

La clase principal es "serie"

relación entre Serie y episodio => agregación                                            
relación entre serie y director => agregación                                                          
relación entre serie y actor => agregación                                                           
relación entre serie y categoría => agregación                                                                
relación entre serie y plataforma => composición y agregación en ambos sentidos                                                 
relación entre plataforma y plan => agregación                                                            
relación entre actor y episodio => composición                                                   
relación entre director y episodio => composición                                                   






