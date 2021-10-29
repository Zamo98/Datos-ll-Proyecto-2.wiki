**Descripción de los problemas.**

1. Image Recovery:
Se debe desarrollar una aplicación que permita que permita cargar imágenes y recuperar alguna parte que se haya borrado mediante algoritmos genéticos. El algoritmo genético debe identificar las formas y colores que hacen falta en la imagen. En la aplicación se debe mostrar la mejor solución para cada generación, además, se debe almacenar la información de los individuos de cada generación en un archivo XML.

2. Rent a Car:
Se debe desarrollar una aplicación que genere un grafo de n vértices. Cada vértice corresponde
a una ciudad y el valor de las aristas corresponde al consumo de combustible necesario para ir de una ciudad a
otra. El valor de n es definido por el usuario antes de generar el grafo. La comunicación entre ciudades y el valor
de las aristas debe generarse de forma aleatoria. En cada ciudad se puede recargar el tanque de gasolina.


**Descripción de estructuras de datos desarrolladas.**

Se utilizó matrices debido a que se trabajó con imágenes, las cuales contienen cada pixel de la imagen.

**Descripción de algoritmos utilizados.**

Se utilizó el algoritmo genético para la reconstrucción de la imagen, dicho algoritmo simula un proceso de selección natural, el cual utiliza conceptos tales como:
1. Representación genética: Son las posibles soluciones.
2. Fitness: Es una función que evalúa e indica que tan bueno es el individuo(solución del problema).
3. Selección: Selecciona una parte de la población para crear una nueva generación.
4. Cruce: Es una operación que genera nuevas soluciones a partir del uso de la información de soluciones anteriores.
5. Mutación: Operación con el objetivo de generar nueva información.
6. Inversión: Selecciona una cadena aleatoria de bits y le aplica el complemento de dicha cadena.