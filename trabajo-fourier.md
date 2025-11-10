# Serie Trigonométrica de Fourier

**Informe de Trabajo Práctico - Análisis Exhaustivo**

---

## Introducción

En el estudio de las señales eléctricas y electrónicas, muchas veces se trabaja con ondas que no son simplemente senoidales, como las ondas cuadradas, triangulares o de diente de sierra. Gracias al matemático francés **Jean-Baptiste Joseph Fourier**, se descubrió un principio fundamental: **cualquier señal periódica puede expresarse como la suma de varias ondas senoidales simples**. Esta representación se conoce como **Serie Trigonométrica de Fourier**, y permite analizar señales complejas utilizando únicamente senos y cosenos, que son las ondas más básicas de la matemática.

---

## 1. ¿Qué es un Armónico?

### Definición Fundamental

Un **armónico** es una onda sinusoidal cuya frecuencia es un múltiplo entero de la frecuencia fundamental de una señal periódica. En términos técnicos, en un sistema eléctrico, un armónico es un voltaje o corriente cuya frecuencia es un múltiplo entero de la frecuencia fundamental del sistema.

### Clasificación de Armónicos

- **Primer armónico (Fundamental)**: Es la componente base de la señal, con la frecuencia fundamental \(f_0\). Tiene la misma frecuencia que la señal original.

- **Segundo armónico**: Tiene una frecuencia \(2f_0\), es decir, el doble de la fundamental.

- **Tercer armónico**: Tiene una frecuencia \(3f_0\), el triple de la fundamental.

- **n-ésimo armónico**: Tiene una frecuencia \(nf_0\), donde \(n\) es un número entero positivo.

### Ejemplo Práctico

Si la frecuencia fundamental es **50 Hz** (estándar en Europa), entonces:

| Armónico | Frecuencia |
|----------|-----------|
| Fundamental (1er) | 50 Hz |
| 2do armónico | 100 Hz |
| 3er armónico | 150 Hz |
| 5to armónico | 250 Hz |
| 7mo armónico | 350 Hz |
| n-ésimo armónico | 50n Hz |

### Características Principales

Los armónicos se caracterizan por:

- **Amplitud decreciente**: La amplitud de cada armónico suele ser menor que la del anterior. Por ejemplo, en una onda de diente de sierra, la amplitud del n-ésimo armónico es \(\frac{1}{n}\) veces la amplitud fundamental.

- **Fase diferente**: Cada armónico puede tener una fase diferente con respecto a la fundamental.

- **Contribución a la forma de onda**: Los primeros armónicos definen la forma general de la onda, mientras que los armónicos de orden superior añaden detalles más finos.

---

## 2. ¿Por Qué se Generan los Armónicos?

### Causas en Sistemas Eléctricos

Los armónicos se generan principalmente por **cargas no lineales** en la red eléctrica. Una carga no lineal es aquella cuya corriente consumida no tiene la misma forma de onda que la tensión que la alimenta.

### Mecanismo de Generación

Cuando una onda senoidal pura atraviesa un dispositivo no lineal, la relación entre voltaje y corriente deja de cumplir la Ley de Ohm:

\[V = IR\]

En cambio, la corriente se distorsiona, creando una forma de onda compleja que no es perfectamente sinusoidal. Según la Serie de Fourier, esta onda compleja puede descomponerse en la suma de la fundamental más varios armónicos.

### Equipos Generadores de Armónicos

**Equipos Monofásicos:**
- Ordenadores y fuentes de alimentación conmutada
- Iluminación LED y fluorescente con balastos electrónicos
- Televisores y electrodomésticos modernos
- Equipos de carga rápida

**Equipos Trifásicos:**
- Variadores de frecuencia para motores
- Sistemas de Alimentación Ininterrumpida (SAI)
- Hornos de inducción y arco
- Rectificadores de potencia
- Convertidores DC-DC

### Razón Fundamental

La razón matemática por la cual se generan armónicos es que **las señales reales no son puramente senoidales**. Las ondas con formas irregulares o con cambios bruscos necesitan de varias ondas senoidales de diferentes frecuencias para poder reproducirse correctamente. Es como intentar dibujar una línea quebrada usando solo curvas circulares: necesitarías múltiples círculos de diferentes tamaños.

### Ejemplo Visual

Una onda cuadrada perfecta, por ejemplo, contiene solo armónicos impares (1, 3, 5, 7, ...) con amplitudes decrecientes. Sin todos estos armónicos, sería imposible reproducir los cambios bruscos de la onda cuadrada.

---

## 3. ¿Qué es un Fasor?

### Definición y Concepto

Un **fasor** es una representación gráfica de un número complejo que se utiliza para representar una oscilación sinusoidal. En específico, es un vector giratorio que representa tanto la amplitud como la fase de una onda sinusoidal.

### Fundamento Matemático

Una onda sinusoidal se puede expresar como:

\[v(t) = V_{max} \sin(\omega t + \phi)\]

Donde:
- \(V_{max}\) es la amplitud máxima
- \(\omega = 2\pi f\) es la frecuencia angular
- \(\phi\) es el ángulo de fase
- \(t\) es el tiempo

En forma fasorial, esto se representa como:

\[\dot{V} = V_{rms} \angle \phi\]

O en forma rectangular (cartesiana):

\[\dot{V} = V_{rms}(\cos\phi + j\sin\phi) = V_{rms}e^{j\phi}\]

Donde \(V_{rms} = \frac{V_{max}}{\sqrt{2}}\) es el valor RMS (raíz cuadrática media).

### Componentes del Fasor

| Componente | Significado |
|-----------|-----------|
| **Magnitud (módulo)** | Representa la amplitud de la onda (valor RMS) |
| **Ángulo (fase)** | Representa el desplazamiento temporal con respecto a una referencia |
| **Eje Real** | Proyección horizontal del fasor, componente real |
| **Eje Imaginario** | Proyección vertical del fasor, componente imaginaria |

### Operaciones con Fasores

**Suma de Fasores:**

Si tenemos dos fasores \(\dot{V}_1 = V_1\angle\phi_1\) y \(\dot{V}_2 = V_2\angle\phi_2\), la suma es:

\[\dot{V}_{total} = \dot{V}_1 + \dot{V}_2\]

En forma rectangular:

\[\dot{V}_{total} = (V_1\cos\phi_1 + V_2\cos\phi_2) + j(V_1\sin\phi_1 + V_2\sin\phi_2)\]

**Ejemplo Numérico:**

Si \(\dot{V}_1 = 100\angle 0°\) V y \(\dot{V}_2 = 100\angle 60°\) V:

Parte Real: \(100\cos(0°) + 100\cos(60°) = 100 + 50 = 150\)

Parte Imaginaria: \(100\sin(0°) + 100\sin(60°) = 0 + 86.6 = 86.6\)

Resultado: \(\dot{V}_{total} = 150 + j86.6 = 173.2\angle 30°\) V

### Ventajas de los Fasores en Análisis de Circuitos

1. **Simplificación de cálculos**: Las operaciones con fasores son más simples que trabajar directamente con funciones sinusoidales.

2. **Conversión al dominio de la frecuencia**: Los fasores permiten transformar ecuaciones diferenciales en ecuaciones algebraicas.

3. **Análisis de circuitos AC**: Facilita enormemente el análisis de circuitos de corriente alterna.

4. **Visualización geométrica**: Permite ver directamente las relaciones de fase entre diferentes componentes.

### Representación Gráfica

Los fasores se representan en un plano complejo:
- El eje horizontal (real) representa la componente en fase
- El eje vertical (imaginario) representa la componente en cuadratura
- La longitud del vector es la magnitud
- El ángulo con respecto al eje real es la fase

---

## 4. ¿Qué Pretende Fourier? - ¿Para Qué Sirve la Serie de Fourier?

### Objetivo Original de Fourier

**Jean-Baptiste Joseph Fourier** (1768-1830) era un matemático y físico francés que se enfrentaba a un problema práctico: explicar cómo se propaga el calor a través de un cuerpo sólido. Mientras estudiaba esta cuestión, hizo un descubrimiento revolucionario:

**Toda función periódica, sin importar su forma, puede escribirse como una suma de funciones senoidales simples (senos y cosenos).**

Esta tesis fue presentada ante la Academia Francesa en 1807, generando severas objeciones de matemáticos renombrados como Lagrange y Laplace, ya que parecía "poco menos que imposible" que funciones discontinuas (como cambios abruptos de temperatura) pudieran representarse como sumas de funciones continuas suaves.

Sin embargo, Fourier tenía razón. Lo que propuso revolucionó completamente el análisis de señales, permitiendo pasar de señales complicadas a combinaciones simples de ondas.

### Aplicaciones en el Campo de la Electricidad

La Serie de Fourier es una herramienta fundamental en ingeniería eléctrica y electrónica. Sus principales aplicaciones son:

#### 1. **Análisis de Señales No Senoidales**

En sistemas eléctricos reales, la mayoría de las señales no son perfectamente senoidales. La Serie de Fourier permite:

- Descomponer cualquier forma de onda en sus componentes frecuenciales
- Identificar qué frecuencias están presentes en la señal
- Determinar la amplitud y fase de cada componente

#### 2. **Detección y Mitigación de Distorsiones Armónicas**

- Identificar qué armónicos están presentes en la red
- Medir la **Tasa de Distorsión Armónica (THD)**
- Determinar qué equipos son responsables de la distorsión
- Diseñar filtros para eliminar armónicos indeseados

#### 3. **Diseño de Filtros y Amplificadores**

Los ingenieros utilizan la análisis espectral de Fourier para:

- Diseñar filtros paso-bajo, paso-alto y paso-banda
- Optimizar la respuesta en frecuencia de amplificadores
- Eliminar ruido o interferencias de frecuencias específicas

#### 4. **Análisis del Comportamiento de Componentes**

- Transformadores: Predecir pérdidas por armónicos
- Motores: Calcular efectos de distorsión en torque
- Condensadores: Determinar esfuerzos por resonancia armónica

#### 5. **Energía y Factor de Potencia**

- Calcular cómo se distribuye la energía entre fundamental y armónicos
- Determinar el factor de potencia real de la instalación
- Evaluar pérdidas adicionales en conductores y equipos

#### 6. **Telecomunicaciones y Procesamiento de Señales**

- Análisis de señales de comunicación
- Compresión de datos
- Procesamiento de audio y video

#### 7. **Optimización de Sistemas**

- Optimizar diseños para mejor eficiencia
- Reducir interferencias electromagnéticas (EMI)
- Mejorar la calidad de energía

### Formulación Matemática

La propuesta de Fourier se expresa matemáticamente como:

\[f(t) = \frac{a_0}{2} + \sum_{n=1}^{\infty} [a_n\cos(n\omega_0 t) + b_n\sin(n\omega_0 t)]\]

Donde:
- \(a_0, a_n, b_n\) son los **coeficientes de Fourier**
- \(n\) es el número entero del armónico
- \(\omega_0 = \frac{2\pi}{T}\) es la frecuencia angular fundamental

### Significado Profundo

La idea fundamental de Fourier es que **toda la complejidad de una forma de onda está contenida en sus componentes de frecuencia**. Es como decir que cualquier música compleja puede ser reproducida como la superposición de notas puras individuales. El análisis de Fourier nos permite "destilar" una señal compleja en sus ingredientes fundamentales.

---

## 5. Términos de la Serie de Fourier

### Fórmula General de la Serie Trigonométrica de Fourier

La serie trigonométrica de Fourier se expresa como:

\[f(t) = \frac{a_0}{2} + \sum_{n=1}^{\infty} [a_n\cos(n\omega_0 t) + b_n\sin(n\omega_0 t)]\]

### Descripción de Cada Término

#### 1. **Término DC: \(\frac{a_0}{2}\)**

- **Significado**: Es el valor medio de la función en un período completo
- **Cálculo**: \(a_0 = \frac{2}{T}\int_0^T f(t)\,dt\)
- **Interpretación física**: En electricidad, representa la componente de corriente continua (offset) de la señal
- **Nota**: Se divide entre 2 por convención matemática para mantener la uniformidad

#### 2. **Términos de Coseno: \(a_n\cos(n\omega_0 t)\)**

- **Significado**: Representan las componentes en fase de cada armónico
- **Relacionados con**: Funciones pares
- **Cálculo**: \(a_n = \frac{2}{T}\int_0^T f(t)\cos(n\omega_0 t)\,dt\)
- **Rango de n**: 1, 2, 3, 4, ...

#### 3. **Términos de Seno: \(b_n\sin(n\omega_0 t)\)**

- **Significado**: Representan las componentes en cuadratura (desfasadas 90°) de cada armónico
- **Relacionados con**: Funciones impares
- **Cálculo**: \(b_n = \frac{2}{T}\int_0^T f(t)\sin(n\omega_0 t)\,dt\)
- **Rango de n**: 1, 2, 3, 4, ...

### Coeficientes de Fourier

Los **coeficientes de Fourier** \(a_n\) y \(b_n\) son números que determinan la amplitud y fase de cada componente armónica:

| Coeficiente | Fórmula | Interpretación |
|------------|---------|-----------------|
| \(a_0\) | \(\frac{2}{T}\int_0^T f(t)\,dt\) | Valor medio (componente DC) |
| \(a_n\) | \(\frac{2}{T}\int_0^T f(t)\cos(n\omega_0 t)\,dt\) | Amplitud del coseno del n-ésimo armónico |
| \(b_n\) | \(\frac{2}{T}\int_0^T f(t)\sin(n\omega_0 t)\,dt\) | Amplitud del seno del n-ésimo armónico |

### Parámetros Fundamentales

- **Período (\(T\))**: El tiempo que tarda la señal en repetirse
- **Frecuencia fundamental (\(f_0\))**: \(f_0 = \frac{1}{T}\)
- **Frecuencia angular fundamental (\(\omega_0\))**: \(\omega_0 = \frac{2\pi}{T} = 2\pi f_0\)
- **Número de armónico (\(n\))**: Entero positivo (1, 2, 3, ...)

### Amplitud y Fase del n-ésimo Armónico

A partir de los coeficientes, podemos calcular:

**Amplitud del armónico n-ésimo:**

\[A_n = \sqrt{a_n^2 + b_n^2}\]

**Ángulo de fase del armónico n-ésimo:**

\[\phi_n = \arctan\left(\frac{b_n}{a_n}\right)\]

De esta forma, cada armónico puede expresarse como:

\[A_n\cos(n\omega_0 t + \phi_n)\]

### Ejemplo de Cálculo

Consideremos una onda cuadrada con amplitud A y período T:

```
       |  A  |  A  |
f(t) = |_____|     |
       0  T/2  T  3T/2
```

Para una onda cuadrada que oscila entre -A y +A:

- **\(a_0 = 0\)** (valor medio es cero)
- **\(a_n = 0\)** (los términos coseno son cero)
- **\(b_n = \frac{4A}{n\pi}\)** para n impar, \(b_n = 0\) para n par

Resultando en:

\[f(t) = \frac{4A}{\pi}\left[\sin(\omega_0 t) + \frac{1}{3}\sin(3\omega_0 t) + \frac{1}{5}\sin(5\omega_0 t) + ...\right]\]

---

## 6. Simetría Par (Funciones Pares) e Impar (Funciones Impares)

### Importancia de las Simetrías

Las simetrías permiten simplificar enormemente el cálculo de series de Fourier. Dependiendo del tipo de simetría que tenga una función, podemos eliminar ciertos coeficientes sin necesidad de integrar.

### Funciones Pares

#### Definición

Una función \(f(t)\) es **par** si cumple la siguiente condición:

\[f(-t) = f(t) \quad \text{para todo } t\]

#### Características

- **Simetría**: La gráfica es simétrica con respecto al eje vertical (eje y)
- **Patrón**: La mitad izquierda es un reflejo exacto de la mitad derecha

#### Ejemplos Matemáticos

1. **Coseno**: \(f(t) = \cos(t)\)
   - Verificación: \(\cos(-t) = \cos(t)\) ✓

2. **Parábola**: \(f(t) = t^2\)
   - Verificación: \((-t)^2 = t^2\) ✓

3. **Valor absoluto**: \(f(t) = |t|\)
   - Verificación: \(|-t| = |t|\) ✓

4. **Función constante**: \(f(t) = 5\)
   - Verificación: \(f(-t) = 5 = f(t)\) ✓

#### Implicaciones en la Serie de Fourier

Para funciones pares:

- **Todos los coeficientes \(b_n = 0\)** (no hay términos seno)
- La serie contiene **solo términos coseno** y la constante:

\[f(t) = \frac{a_0}{2} + \sum_{n=1}^{\infty} a_n\cos(n\omega_0 t)\]

- Los coeficientes se simplifican:

\[a_0 = \frac{4}{T}\int_0^{T/2} f(t)\,dt\]

\[a_n = \frac{4}{T}\int_0^{T/2} f(t)\cos(n\omega_0 t)\,dt\]

#### Ejemplo: Función Rectificada

Una onda sinusoidal rectificada es par:

\[f(t) = |A\sin(\omega t)|\]

Su serie de Fourier solo tiene términos coseno.

### Funciones Impares

#### Definición

Una función \(f(t)\) es **impar** si cumple:

\[f(-t) = -f(t) \quad \text{para todo } t\]

#### Características

- **Simetría**: La gráfica es simétrica con respecto al origen
- **Patrón**: Si rota la gráfica 180° alrededor del origen, obtiene la misma gráfica

#### Ejemplos Matemáticos

1. **Seno**: \(f(t) = \sin(t)\)
   - Verificación: \(\sin(-t) = -\sin(t)\) ✓

2. **Función cúbica**: \(f(t) = t^3\)
   - Verificación: \((-t)^3 = -t^3\) ✓

3. **Función lineal**: \(f(t) = t\)
   - Verificación: \(-t = -t\) ✓

4. **Función tangente**: \(f(t) = \tan(t)\)
   - Verificación: \(\tan(-t) = -\tan(t)\) ✓

#### Implicaciones en la Serie de Fourier

Para funciones impares:

- **\(a_0 = 0\)** (no hay componente DC)
- **Todos los coeficientes \(a_n = 0\)** (no hay términos coseno)
- La serie contiene **solo términos seno**:

\[f(t) = \sum_{n=1}^{\infty} b_n\sin(n\omega_0 t)\]

- Los coeficientes se simplifican:

\[b_n = \frac{4}{T}\int_0^{T/2} f(t)\sin(n\omega_0 t)\,dt\]

#### Ejemplo: Onda Diente de Sierra

Una onda diente de sierra es impar y su serie contiene solo senos.

### Funciones Ni Pares ni Impares

#### Características

Algunas funciones no son ni pares ni impares. Por ejemplo:

\[f(t) = t + \sin(t)\]

En estos casos, es necesario calcular tanto \(a_n\) como \(b_n\).

### Tabla de Simetrías y sus Implicaciones

| Tipo de Función | Simetría | \(a_0\) | \(a_n\) | \(b_n\) | Resultado |
|-----------------|----------|---------|---------|---------|-----------|
| Par | Respecto a eje y | ≠ 0 | ≠ 0 | = 0 | Solo cosenos + DC |
| Impar | Respecto al origen | = 0 | = 0 | ≠ 0 | Solo senos |
| Ni par ni impar | Ninguna | ≠ 0 | ≠ 0 | ≠ 0 | Completa |

### Propiedades Útiles

**Producto de funciones:**
- Par × Par = Par
- Impar × Impar = Par
- Par × Impar = Impar

**Integral de funciones simétricas:**
- Integral de función par en \([-a, a]\) = \(2 \times\) integral en \([0, a]\)
- Integral de función impar en \([-a, a]\) = 0

---

## 7. Serie de Fourier para la Onda Diente de Sierra

### Descripción de la Onda Diente de Sierra

La **onda diente de sierra** es una forma de onda periódica que:

- Aumenta linealmente desde un valor mínimo hasta un valor máximo
- Cae instantáneamente (cambio abrupto) volviendo al mínimo
- Repite este patrón indefinidamente

Esta onda es muy común en:
- Generadores de barrido de osciloscopios
- Sintetizadores de audio
- Convertidores de potencia
- Circuitos de temporización

### Definición Matemática

Para una onda diente de sierra con amplitud A y período T, definida en el intervalo \([0, T]\):

\[f(t) = \frac{2A}{T}t - A \quad \text{para } 0 \leq t < T\]

O en forma centralizada en \([-T/2, T/2]\):

\[f(t) = \frac{2A}{T}\left(t + \frac{T}{2}\right) - A = \frac{2A}{T}t\]

### Análisis de Simetría

La onda diente de sierra es una **función impar** (considerada de forma apropiada):

\[f(-t) = -f(t)\]

Por lo tanto:
- **No contiene término DC**: \(a_0 = 0\)
- **No contiene términos coseno**: \(a_n = 0\) para todo n
- **Contiene solo términos seno**: \(b_n \neq 0\)

### Cálculo de la Serie de Fourier

#### Cálculo de \(a_0\):

\[a_0 = \frac{2}{T}\int_0^T f(t)\,dt = \frac{2}{T}\int_0^T \left(\frac{2A}{T}t - A\right)\,dt\]

\[a_0 = \frac{2}{T}\left[\frac{2A}{T} \cdot \frac{t^2}{2}\Big|_0^T - At\Big|_0^T\right]\]

\[a_0 = \frac{2}{T}\left[\frac{AT^2}{T} - AT\right] = \frac{2}{T}[AT - AT] = 0\]

#### Cálculo de \(a_n\):

\[a_n = \frac{2}{T}\int_0^T \left(\frac{2A}{T}t - A\right)\cos(n\omega_0 t)\,dt = 0\]

(Por ser función impar multiplicada por función par)

#### Cálculo de \(b_n\):

\[b_n = \frac{2}{T}\int_0^T \left(\frac{2A}{T}t - A\right)\sin(n\omega_0 t)\,dt\]

Donde \(\omega_0 = \frac{2\pi}{T}\)

Utilizando integración por partes:

\[b_n = \frac{2}{T} \cdot \frac{2A}{T}\int_0^T t\sin(n\omega_0 t)\,dt - \frac{2}{T} \cdot A\int_0^T \sin(n\omega_0 t)\,dt\]

Para la primera integral (integración por partes):

\[\int_0^T t\sin(n\omega_0 t)\,dt = -\frac{t\cos(n\omega_0 t)}{n\omega_0}\Big|_0^T + \frac{1}{n\omega_0}\int_0^T \cos(n\omega_0 t)\,dt\]

\[= -\frac{T\cos(n\omega_0 T)}{n\omega_0} + \frac{\sin(n\omega_0 t)}{n^2\omega_0^2}\Big|_0^T\]

Como \(\omega_0 T = 2\pi n\), entonces \(\cos(2\pi n) = 1\) y \(\sin(2\pi n) = 0\):

\[\int_0^T t\sin(n\omega_0 t)\,dt = -\frac{T}{n\omega_0}\]

Para la segunda integral:

\[\int_0^T \sin(n\omega_0 t)\,dt = -\frac{\cos(n\omega_0 t)}{n\omega_0}\Big|_0^T = 0\]

Por lo tanto:

\[b_n = \frac{2}{T} \cdot \frac{2A}{T} \cdot \left(-\frac{T}{n\omega_0}\right) = -\frac{4A}{nT\omega_0}\]

Como \(\omega_0 = \frac{2\pi}{T}\):

\[b_n = -\frac{4A}{n \cdot T \cdot \frac{2\pi}{T}} = -\frac{4A}{2\pi n} = -\frac{2A}{\pi n}\]

### Serie de Fourier Resultante

Sustituyendo los coeficientes:

\[f(t) = -\frac{2A}{\pi}\sum_{n=1}^{\infty} \frac{1}{n}\sin(n\omega_0 t)\]

O escrito de forma más explícita:

\[f(t) = -\frac{2A}{\pi}\left[\sin(\omega_0 t) + \frac{1}{2}\sin(2\omega_0 t) + \frac{1}{3}\sin(3\omega_0 t) + \frac{1}{4}\sin(4\omega_0 t) + ...\right]\]

### Análisis de los Términos

La amplitud del n-ésimo armónico es:

\[A_n = \left|\frac{2A}{\pi n}\right| = \frac{2A}{\pi n}\]

| Armónico | Frecuencia | Amplitud | Observación |
|----------|-----------|----------|------------|
| 1 | \(f_0\) | \(\frac{2A}{\pi}\) | Fundamental, amplitud máxima |
| 2 | \(2f_0\) | \(\frac{A}{\pi}\) | Mitad del anterior |
| 3 | \(3f_0\) | \(\frac{2A}{3\pi}\) | Un tercio del fundamental |
| 4 | \(4f_0\) | \(\frac{A}{2\pi}\) | Un cuarto del fundamental |
| n | \(nf_0\) | \(\frac{2A}{\pi n}\) | Disminuye como 1/n |

### Observaciones Importantes

1. **Convergencia lenta**: La amplitud disminuye como \(1/n\), lo que significa que se necesitan muchos armónicos para reproducir con precisión la onda diente de sierra.

2. **Solo armónicos de seno**: Todos los términos son senos (función impar).

3. **Todos los armónicos presentes**: A diferencia de la onda cuadrada (solo impares), aquí están presentes todos los armónicos.

4. **Serie alternada en signo**: Los senos tienen signos alternos.

5. **Singularidad de Gibbs**: Cerca de la discontinuidad, la serie de Fourier oscila ligeramente por encima y por debajo del valor real. Este efecto se reduce conforme se añaden más armónicos, pero nunca desaparece completamente.

### Ejemplo Numérico

Para una onda diente de sierra con amplitud \(A = 1\) V y frecuencia fundamental \(f_0 = 50\) Hz:

\[f(t) = -\frac{2}{\pi}\left[\sin(100\pi t) + \frac{1}{2}\sin(200\pi t) + \frac{1}{3}\sin(300\pi t) + ...\right]\]

Con 5 armónicos:

\[f(t) \approx -\frac{2}{\pi}\left[\sin(100\pi t) + 0.5\sin(200\pi t) + 0.333\sin(300\pi t) + 0.25\sin(400\pi t) + 0.2\sin(500\pi t)\right]\]

---

## 8. ¿Qué es la Representación Espectral?

### Concepto Fundamental

La **representación espectral** o **espectro de frecuencias** es una forma alternativa de visualizar una señal mostrando **qué cantidad de energía o amplitud contiene cada frecuencia** dentro de la señal periódica.

### Complementariedad de Dominios

Existen dos formas principales de representar una señal:

#### 1. Dominio del Tiempo

- **Qué muestra**: Cómo varía la amplitud de la señal en función del tiempo
- **Eje horizontal**: Tiempo (t)
- **Eje vertical**: Amplitud (V, A, etc.)
- **Ejemplo**: Gráfica típica de un osciloscopio

\[f(t) \text{ vs } t\]

#### 2. Dominio de la Frecuencia (Espectro)

- **Qué muestra**: Qué componentes de frecuencia contiene la señal y con qué amplitud
- **Eje horizontal**: Frecuencia (Hz)
- **Eje vertical**: Amplitud o Potencia
- **Ejemplo**: Salida de un analizador de espectro

\[F(f) \text{ vs } f\]

### Construcción del Espectro de Frecuencias

Partiendo de la serie de Fourier:

\[f(t) = \frac{a_0}{2} + \sum_{n=1}^{\infty} [a_n\cos(n\omega_0 t) + b_n\sin(n\omega_0 t)]\]

Podemos convertir esto al dominio de la frecuencia calculando:

\[A_n = \sqrt{a_n^2 + b_n^2}\]

Esta es la **amplitud del n-ésimo armónico**.

### Características del Espectro

1. **Discreto**: El espectro solo tiene componentes en frecuencias que son múltiplos enteros de la fundamental (\(f_0, 2f_0, 3f_0, ...\))

2. **Líneas espectrales**: Cada armónico se representa como una línea vertical cuya altura es la amplitud de ese armónico

3. **Amplitudes decrecientes**: Generalmente, la amplitud de los armónicos disminuye conforme aumenta n

4. **Información completa**: El espectro contiene toda la información sobre la amplitud de cada componente

### Ejemplo de Espectro

Para una onda cuadrada con amplitud \(A\) y frecuencia fundamental \(f_0 = 50\) Hz:

**Coeficientes de Fourier:**
\[a_0 = 0, \quad a_n = 0, \quad b_n = \frac{4A}{n\pi} \text{ (n impar)}, \quad b_n = 0 \text{ (n par)}\]

**Amplitudes armónicas:**

| Frecuencia (Hz) | Armónico | Amplitud |
|-----------------|----------|----------|
| 50 | 1 | \(4A/\pi \approx 1.27A\) |
| 150 | 3 | \(4A/(3\pi) \approx 0.42A\) |
| 250 | 5 | \(4A/(5\pi) \approx 0.25A\) |
| 350 | 7 | \(4A/(7\pi) \approx 0.18A\) |

### Interpretación Práctica

El espectro permite:

1. **Identificar componentes**: Ver exactamente qué frecuencias están presentes

2. **Detectar problemas**: Los picos no esperados pueden indicar:
   - Distorsiones armónicas
   - Ruido electromagnético
   - Problemas de resonancia

3. **Analizar energía**: Determinar cómo se distribuye la energía entre los armónicos

4. **Diseñar soluciones**: Basándose en el espectro, se pueden diseñar filtros específicos

### Tasa de Distorsión Armónica (THD)

Una medida importante relacionada con el espectro es el **THD (Total Harmonic Distortion)**:

\[THD = \frac{\sqrt{\sum_{n=2}^{\infty} V_n^2}}{V_1} \times 100\%\]

Donde:
- \(V_1\) es la amplitud del fundamental
- \(V_n\) es la amplitud del n-ésimo armónico
- El sumatorio comienza en n=2 (excluyendo la fundamental)

**Interpretación:**
- THD < 5%: Muy buena calidad
- 5% < THD < 10%: Aceptable
- THD > 10%: Distorsión significativa

### Ventajas del Análisis Espectral

1. **Visualización clara**: Es fácil ver qué armónicos son dominantes

2. **Facilita diagnóstico**: Permite identificar rápidamente problemas de calidad de energía

3. **Base para filtrado**: Ayuda a diseñar filtros especíifcos

4. **Comparación rápida**: Es fácil comparar el espectro de dos señales

5. **Análisis de resonancia**: Permite detectar frecuencias de resonancia peligrosas

### Relación con la Serie de Fourier

El espectro es la **representación gráfica de los coeficientes de Fourier**. Mientras que la Serie de Fourier es una fórmula matemática que describe cómo reconstruir la señal original, el espectro es una visualización de esa información que facilita su interpretación.

---

## Conclusiones y Aplicaciones Prácticas

### Síntesis de Conceptos

La **Serie Trigonométrica de Fourier** es una herramienta matemática esencial que:

1. **Descompone señales complejas** en componentes simples (senos y cosenos)

2. **Revolucionó el análisis de sistemas** permitiendo trabajar en el dominio de la frecuencia

3. **Facilita la comprensión** de cómo los armónicos contribuyen a la forma de una onda

4. **Permite mitigación de problemas** como la distorsión armónica en redes eléctricas

### Aplicaciones Contemporáneas

- **Energía**: Análisis de calidad de energía, corrección de factor de potencia
- **Telecomunicaciones**: Modulación, demodulación, compresión de datos
- **Audio**: Síntesis de sonido, procesamiento de audio, compresión (MP3, AAC)
- **Imágenes**: Compresión (JPEG), filtrado de imágenes
- **Control**: Análisis de vibraciones en máquinas, detección de fallas
- **Medicina**: Análisis de señales biomédicas (ECG, EEG)

### La Herencia de Fourier

Lo que comenzó como un esfuerzo para comprender la propagación del calor en 1807 se ha convertido en una de las herramientas matemáticas más poderosas y versátiles en ciencia e ingeniería, afectando prácticamente a todos los campos de la tecnología moderna.

---

## Bibliografía y Referencias

- Wikipedia: Serie de Fourier
- Anixter: "Una visión general de los armónicos en sistemas eléctricos"
- A-Eberle: "¿Qué son los armónicos?"
- Condor Group: "Distorsiones Armónicas"
- Foro Histórico COIT: "Jean-Baptiste Joseph Fourier"
- Cultura Científica: "¿Qué es la transformada de Fourier?"

---

**Documento preparado como trabajo práctico sobre Series de Fourier**
**Incluye conceptos teóricos, desarrollos matemáticos y aplicaciones prácticas**