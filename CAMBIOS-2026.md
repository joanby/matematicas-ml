# Cambios 2026 (rama `update-2026`)

Puesta al día de los cuadernos que usan los vídeos de los cursos: 1–4, `artificial-neurons`, `regression-in-pytorch`, `single-point-regression-gradient` y `batch-regression-gradient` en la primera parte, y `5-probability` y `6-statistics` (Probabilidad y Estadística) en la [segunda](#cuadernos-5-y-6-probabilidad-y-estadística). Los de la [tercera](#cuadernos-de-la-tercera-parte-algoritmos-y-optimización) (7, 8 y los tres de descenso de gradiente) van al final. En la primera, ningún cambio toca el código que se ve en un vídeo, salvo una línea que hoy falla (`np.product`). En la segunda sí hay correcciones que cambian código y resultados respecto al vídeo.

## Versiones con las que se ha comprobado

Las de Google Colab el 26 de noviembre de 2026: Python 3.13, NumPy 2.4.6, SciPy 1.16.3, scikit-learn 1.6.1, TensorFlow 2.21.0 y PyTorch 2.14.1. Se han ejecutado de principio a fin, antes y después del cambio, los ocho cuadernos de arriba y `gradient-descent-from-scratch`.

## Qué cambia y por qué

**Lo que fallaba**

- `2-linear-algebra-ii`, producto de los valores propios: `np.product` ya no existe en NumPy 2 (`AttributeError`). Ahora es `np.prod`, que da el mismo resultado.

**Enlaces rotos**

- Botón «Open in Colab» de los cuadernos 1–4, `regression-in-pytorch`, `single-point-regression-gradient` y `batch-regression-gradient`: apuntaba a un fichero que no existe (sin la carpeta `notebooks/` y con guiones bajos). Ahora abre el cuaderno de este repositorio.
- `artificial-neurons`: el botón abría el repositorio del autor original; ahora abre el de este.
- `1-intro-to-linear-algebra`: el tutorial de PyTorch en la GPU ya no existe en esa dirección; ahora enlaza a [Learning PyTorch with Examples](https://pytorch.org/tutorials/beginner/pytorch_with_examples.html).
- `2-linear-algebra-ii`, final del ACP: el servidor del cuaderno original (`jupyter.brynmawr.edu`) no responde. Se quita el enlace y se deja el crédito en texto.

**Texto que no se correspondía con el código o con la matemática**

- `1-intro-to-linear-algebra`: `tf.placeholder` salía entre los tensores de TensorFlow 2, pero era de TensorFlow 1 (hoy solo existe `tf.compat.v1.placeholder`).
- `1-intro-to-linear-algebra`: el error de `np.dot(B, A)` no se debe a que el producto de matrices no sea conmutativo, sino a que las formas (2, 2) y (3, 2) no encajan.
- `2-linear-algebra-ii`: el cizallamiento no cambia la longitud de los vectores; desplaza cada punto en paralelo a un eje, en proporción a la otra coordenada.
- `3-calculus-i`: `sin_fxn(0)` no da un error, devuelve `nan` con un `RuntimeWarning`, que es lo que se ve en el vídeo.
- `4-calculus-ii`: la fórmula de ∂v/∂r usaba `\parcial` y no se veía; ahora es `\partial`.
- `single-point-regression-gradient`: «la pendiente de la recta viene dada por y = mx + b» pasa a «la recta viene dada por y = mx + b» (la pendiente es m).
- Cuadernos 2 y 4: la presentación remitía a la serie del autor original; ahora, como el 1, a este curso.

**README**

- Se quitan los enlaces y las menciones a Udemy. El resto no cambia.

## Lo que puede verse distinto al vídeo

- NumPy 2 muestra los escalares con su tipo (`np.float64(19.99999999999999)` en vez de `19.99999999999999`). El valor es el mismo.

## Lo que no se ha tocado a propósito

Arreglarlo cambiaría lo que enseña el vídeo:

- La forma de mostrar los escalares de NumPy 2 (`np.int64(25)`).
- El `DeprecationWarning` de `np.dot` con tensores de PyTorch (cuaderno 1, celda 154; cuaderno 2, celdas 187–191).
- El `UserWarning` de `x_p.T` en un tensor 1D (cuaderno 2, celda 15, que ningún vídeo ejecuta) y el de `V_cplx.float()` (cuaderno 2, celda 138).

Los cuadernos 7, 8, `SGD-from-scratch`, `learning-rate-scheduling` y `gradient-descent-from-scratch` son de la tercera parte: sus cambios están [al final](#cuadernos-de-la-tercera-parte-algoritmos-y-optimización).

## Lo que sigue dependiendo de fuera

- La foto de la SVD (cuaderno 2) se descarga de `joanby/DLTFpT`. Hoy responde; si ese repositorio desaparece, esa celda fallará.

## Cuadernos 5 y 6: Probabilidad y Estadística

Los dos corrían ya sin errores. Se han ejecutado de principio a fin, antes y después del cambio, el 12 de diciembre de 2026 con Python 3.13, NumPy 2.4.6, SciPy 1.16.3, pandas 2.2.3, seaborn 0.13.2, matplotlib 3.10.0 y statsmodels 0.15.0.

**Resultados que estaban mal (cambian respecto al vídeo)**

- `6-statistics`, intervalos de confianza de los pingüinos: a la fórmula se le pasaba la varianza en lugar de la desviación típica y los intervalos salían mucho más estrechos. Con la desviación típica, las tres islas se solapan de sobra; entre hembras y machos sigue sin haber solapamiento.
- `6-statistics`, intervalo de la levadura: con ocho datos se usa `ddof=1` y la *t* de Student en vez de z = 1,96. Pasa de 51,2–58,1 a 50,2–59,1 litros.
- `6-statistics`, el sol que explota: el texto usaba una probabilidad de 1/1000 y el código `.0001`. El resultado es 3,4 %, no 0,3 %.

**Explicaciones corregidas**

- Qué significa el 95 % de un intervalo de confianza y qué es un valor *p*.
- El teorema central del límite habla de las medias, no de los valores de cualquier proceso, y lo que las acerca a la normal es el tamaño de cada muestra.
- Los ejemplos de causalidad en ML son hipótesis que hay que comprobar, no resultados garantizados.
- Pendientes distintas por categoría se consiguen con interacciones; eso no es un modelo jerárquico.
- `5-probability`: en la segunda solución de cartas es la segunda extracción; el 47,4 % de la ruleta era de la americana (en la europea, 48,6 %); las distribuciones continuas también tienen moda; fórmula de la entropía de Shannon.

**Detalles**

- Botón «Open in Colab» de los dos: daba 404 (les faltaba la carpeta `notebooks/`, y el del 5 llevaba además un guion bajo).
- El gráfico de la puntuación z usaba `ax`, de otra figura; ahora `plt.xlim(0, 100)` y el eje sí va de 0 a 100.
- Las rayas del 99 % están en 2,576 desviaciones típicas, y un gráfico ya no imprime `<matplotlib.lines.Line2D ...>`.
- `49963/100000` escrito a mano pasa a usar la variable (`n_heads`).
- Erratas: «Welch», numeración de ejercicios, «modelo logístico» donde decía OLS, «PyMC» donde anunciaba un «Cuaderno PyMC3» y se quita el aviso de traducción automática.

**Lo que puede verse distinto al vídeo**

- NumPy 2 muestra los escalares con su tipo (`np.float64(2.475)`, `np.int64(3)`, `TtestResult(statistic=np.float64(…))`). El valor es el mismo.
- En `5-probability`, las muestras aleatorias de las celdas 305–322 (contando desde 0) no coinciden con las guardadas en el cuaderno. No se han tocado las semillas.

## Cuadernos de la tercera parte: algoritmos y optimización

`7-algos-and-data-structures`, `8-optimization`, `gradient-descent-from-scratch`, `SGD-from-scratch` y `learning-rate-scheduling`. Ejecutados de principio a fin, antes y después del cambio, el 22 de diciembre de 2026 con Python 3.13, NumPy 2.4.6, pandas 2.2.3, seaborn 0.13.2, scikit-learn 1.6.1, XGBoost 3.4.1 y PyTorch 2.14.1. Los cinco terminan sin errores ni avisos.

**Lo que fallaba**

- `7-algos-and-data-structures`, gráfica del tiempo polinómico: `KeyError: 'Tiempo'`, porque la columna se llama `time`.
- `SGD-from-scratch`, las cuatro gráficas de la recta: `RuntimeError: Can't call numpy() on Tensor that requires grad`. Ahora llevan `.detach().item()`.
- Avisos de PyTorch al pasar a número un tensor con gradiente (`b.item()`, `m.item()`) y de scikit-learn por los nombres de columnas (Jack y Rose son ahora un `DataFrame`).
- Botón «Open in Colab» del cuaderno 7 (daba 404) y de los otros cuatro (abrían el repositorio del autor original).

**Un resultado que cambia respecto al vídeo**

- `learning-rate-scheduling`: el bucle llamaba a `next(iter(train_loader))` en cada ronda y recibía siempre los mismos 32 puntos. Ahora el iterador se crea una vez y cada ronda trae un lote nuevo. El coste impreso oscila, como corresponde a SGD, en vez de bajar limpio hasta 0,786. La validación sigue en 1,05.

**Explicaciones corregidas en el cuaderno 7**

- `np.append` copia el array entero, O(n); el O(1) amortizado es el de `list.append`.
- Búsqueda binaria: el peor caso del ejemplo es `11` o `101`, no `1`.
- Ordenación por mezcla: la memoria es O(n), no O(n log n).
- Ordenación rápida: con todos los valores iguales, este código está en su peor caso, O(n²); el mejor es O(n log n). La recursión ocupa memoria: O(log n) de media.
- `ndarray.sort()` usa introsort por defecto.
- Cambiar el módulo del hash no lo hace más lento: cambia el número de baldes.
- XGBoost admite columnas `category`; las de texto, no.
