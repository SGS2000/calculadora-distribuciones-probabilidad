# Calculadora de distribuciones de probabilidad

Calculadora de distribuciones de probabilidad programada en Java, realizada como ejercicio autodidacta. Cuenta con una interfaz gráfica de escritorio que permite trabajar con distribuciones continuas y discretas de forma interactiva.

![Ejemplo con distribución normal](img/captura%20principal.png)

Inspirada por la app [Probability Distributions](https://play.google.com/store/apps/details?id=com.mbognar.probdist&hl=en&gl=US), creada por [Matt Bognar, Ph.D.](https://homepage.divms.uiowa.edu/~mbognar/).

## Funciones

- **Graficar** la función de densidad (distribuciones continuas) o de probabilidad (distribuciones discretas).
- **Calcular probabilidades** a partir de un valor *x*, o **calcular percentiles** a partir de una probabilidad dada.
- **Calcular la esperanza y la variancia** de una distribución dados sus parámetros.
- **Consultar las fórmulas** correspondientes a cada distribución (función de densidad/probabilidad, esperanza y variancia).


## Distribuciones disponibles

**Continuas**:

Normal, Beta, Chi-cuadrado, Exponencial, F, Gama, Log-normal, Pareto I, t de Student, Uniforme continua y Weibull.

**Discretas**:

Bernoulli, Binomial, Binomial negativa, Geométrica, Hipergeométrica, Uniforme discreta y Poisson.

En futuras versiones se irán añadiendo nuevas distribuciones.

## Tecnologías

- **Java** y **Java Swing**  para la interfaz gráfica.
- **[JFreeChart](https://www.jfree.org/jfreechart/)** para graficar las funciones de densidad y de probabilidad.
- **[Apache Commons Math](https://commons.apache.org/proper/commons-math/)** (`commons-math3`) para los cálculos: distribuciones de probabilidad, función gamma y estadísticos descriptivos.
- **[JLaTeXMath](https://github.com/opencollab/jlatexmath)** para renderizar las fórmulas en formato LaTeX como imágenes.
- **Maven** para la gestión de dependencias (`pom.xml`).

## Estructura del proyecto

El código fuente se encuentra en
[`src/main/java/com/distribucion/distribucionesprograma`](https://github.com/SGS2000/calculadora-distribuciones-probabilidad/tree/main/src/main/java/com/distribucion/distribucionesprograma):

| Archivo | Descripción |
|---------|-------------|
| [`DistribucionesPrograma.java`](https://github.com/SGS2000/calculadora-distribuciones-probabilidad/blob/main/src/main/java/com/distribucion/distribucionesprograma/DistribucionesPrograma.java) | Clase principal. Construcción de la ventana y el diseño, gestión de los eventos de los botones y menús. |
| [`Controles.java`](https://github.com/SGS2000/calculadora-distribuciones-probabilidad/blob/main/src/main/java/com/distribucion/distribucionesprograma/Controles.java) | Lógica de cálculo y validación de datos para cada distribución. |
| [`Parametros.java`](https://github.com/SGS2000/calculadora-distribuciones-probabilidad/blob/main/src/main/java/com/distribucion/distribucionesprograma/Parametros.java) | Creación de los campos de parámetros según la distribución seleccionada. |
| [`Graficos.java`](https://github.com/SGS2000/calculadora-distribuciones-probabilidad/blob/main/src/main/java/com/distribucion/distribucionesprograma/Graficos.java) | Generación de los gráficos. |
| [`Formulas.java`](https://github.com/SGS2000/calculadora-distribuciones-probabilidad/blob/main/src/main/java/com/distribucion/distribucionesprograma/Formulas.java) | Generación con JLaTeXMath de las imágenes de las fórmulas de cada distribución. |
