### Definición

Una matriz _A_ es un arreglo de _m_-renglones o filas y _n_-columnas de _m_ × _n_ de números reales denotado entre paréntesis o corchetes
![[Pasted image 20261215062750.png]]
_Se dice entonces que A es una matriz de tamaño m × n y simbólicamente se escribe_ 
A = a_ij, i = 1, 2, …, m; j = 1, 2, …, n. 
Esto es, a_ij representa el número que se encuentra en la fila _i_ y en la columna _j_. A los elementos aij se les llaman las componentes (entradas) de la matriz A.

### Formas de representación una matriz

Por convención se considera representar o denotar matrices:

- Con letras mayúsculas por ejemplo A, B, C.
- Con un elemento representativo que pertenece a la matriz por ejemplo (a_ij), (b_ij), (c_ij)
 ![[Pasted image 20261215063047.png]]
 Como un arreglo rectangular de elementos (la matriz con a_11, a_12, …, a_mn mostrada arriba).
## 2. Tipos: matriz fila, columna, diagonal y nula

→ Sea A ∈ ℝm×n se define como **matriz fila** para m = 1, es decir A = (a_1j) con 1 ≤ j ≤ n  
![[Pasted image 20261215063553.png]]

→ Sea A ∈ ℝm×n se define como **matriz columna** para n = 1, es decir A = (a_i1) con 1 ≤ i ≤ n  
![[Pasted image 20261215063603.png]]

→ Sea A ∈ ℝn×n se define como **matriz diagonal a la matriz cuadrada de n × n** donde a_ij ≠ 0 ∀ i = j; a ∈ ℝ y a_ij = 0 ∀ i ≠ j  
![[Pasted image 20261215063620.png]]

→ Sea A ∈ ℝn×n se define como **matriz nula o cero de m × n** donde a_ij = 0 ∀ i, j  
![[Pasted image 20261215063631.png]]

## 3. Igualdad de matrices
Dos matrices A = (a_ij) y B = (b_ij) son iguales si tienen el **mismo tamaño** m × n y

**a_ij = b_ij para 1 ≤ i ≤ m; 1 ≤ j ≤ n**
![[Pasted image 20261215063948.png]]
- A ≠ B ya que son de distinto tamaño
- Como A y C tienen el mismo tamaño se puede plantear que a_12 = c_12 y a_21 = c_21 luego serán iguales **si y solo si** a = −3 y b = 5

## 4. Suma de matrices
Sean A = (a_ij) y B = (b_ij) dos matrices, **ambas de tamaño m × n**, entonces _su suma es otra matriz de tamaño m × n_ dada por
**A + B = (aij + bij) para 1 ≤ i ≤ m; 1 ≤ j ≤ n.**
La suma de matrices de diferente tamaño no está definida.
![[Pasted image 20261215064127.png]]

## 5. Multiplicación por un escalar y resta
Sea A = (a_ij) una matriz de tamaño m × n, y c un escalar (número real) entonces _el múltiplo escalar de A por c es otra matriz de tamaño m × n dada por_
**cA = (ca_ij) para 1 ≤ i ≤ m; 1 ≤ j ≤ n.**ç
![[Pasted image 20261215064351.png]]

## 6. Multiplicación de matrices
Una industria alimenticia produce 5 tipos de productos A1, A2, A3, A4, A5. En una semana es capaz de producir 500, 150, 700, 300, 850 unidades de cada producto respectivamente. El precio de venta en fabrica de cada producto es $320, $570, $310, $490, $300. Si la fabrica vende la producción semanal completa determinar cual es el ingreso por dicha venta calculado en forma directa y aplicando matrices y operaciones matriciales.

- Determinar una matriz que represente las cantidades producidas tal que sea una matriz fila.
- Determinar una matriz que represente los precios de venta en fabrica de cada producto como una matriz columna.
- Indicar el producto de dichas matrices. Resolver verificando cij = Σk=1..n aikbkj cada elemento de la matriz producto

### Definición

Sea A = (aij) una matriz de m × **n**, y B = (bij) una matriz de **n** × p entonces el producto AB es una matriz de tamaño m × p dada por
![[Pasted image 20261215073752.png]]
![[Pasted image 20261215073802.png]]
_Como la cantidad de columnas de la primer matriz es igual a la cantidad de filas de la segunda existe el producto AB y su tamaño es 4 x 3_

Cada elemento se calcula según cij = Σ a_ikbkj = a_i1b1j + a_i2b2j + ⋯ + a_inbnj:
![[Pasted image 20261215073854.png]]

## 7. Propiedades de suma y producto escalar

Si A, B y C son matrices de m × n y c y d son escalares, entonces las siguientes _propiedades_ son _verdaderas para la suma de matrices y multiplicación por un escalar_

1. A + B = B + A → Propiedad conmutativa de la suma  
2. A + (B + C) = (A + B) + C → Propiedad asociativa de la suma  
3. (cd)A = c(dA) → Propiedad asociativa de la multiplicación  
4. 1A = A → Identidad multiplicativa  
5. c(A + B) = cA + cB → Propiedad distributiva  
6. (c + d)A = cA + dA → Propiedad distributiva
### Matriz cero y propiedades

Se define _matriz cero o matriz nula a la matriz_ Om×n = (oij) tal que ∀i,j; oij = 0  
_Esta es la identidad aditiva para el conjunto de todas las matrices_

Si A es una matriz de m × n y c un escalar, entonces las siguientes propiedades son verdaderas:

1. A + Omn = A  
2. A + (−A) = Omn → −A es la matriz _inverso aditivo_  
3. Si cA = Omn, entonces c = 0 o A = Omn

Estas propiedades permiten resolver ecuaciones matriciales de la forma X + A = B por ejemplo (X, A, B son matrices de m×n):

X + A = B  
X + A − A = B − A (sumando m. a m. el opuesto de A)  
X + O = B − A (por propiedad 2)  
X = B − A (por propiedad 1)

### Ejemplo

Sea aX + A(bB) = b(AB + IB), donde X, A, B e I son matrices cuadradas, y a y b son escalares distintos de cero, justificar cada paso en la solución según las propiedades de las operaciones con matrices

![[Pasted image 20261215074247.png]]

## 8. Propiedades del producto de matrices

Si A, B y C son matrices (con tamaños que permiten la multiplicación entre ellas) y c es un escalar, entonces las siguientes propiedades son verdaderas:

1. A(BC) = (AB)C → Propiedad asociativa de la multiplicación  
2. A(B + C) = AB + AC → Propiedad distributiva  
3. (A + B)C = AC + BC → Propiedad distributiva  
4. c(AB) = (cA)B = A(cB) → Propiedad asociativa mixta

**La multiplicación de matrices no es conmutativa**

Sea A4×5 y B5×2 la multiplicación AB esta definida y es una matriz de tamaño 4x2. _Si se plantea la multiplicación_ BA el número de columnas de B no coinciden con el número de filas de A luego el producto no existe.

**Si AC = BC, no es necesariamente cierto que A = B.**
![[Pasted image 20261215074647.png]]
## 9. Matriz identidad

Sea I una matriz cuadrada es decir de n × n se llama matriz identidad a la matriz que tiene 1 en la diagonal principal y 0 en todas las demás posiciones. Por ejemplo![[Pasted image 20261215092859.png]]
También se la denomina _matriz identidad de orden n_. **In** _es la identidad para la multiplicación_
![[Pasted image 20261215092919.png]]

### Práctica

Resolver las siguientes consignas justificadamente relacionando a distintos contenidos teóricos
![[Pasted image 20261215092942.png]]

## 10. Matriz transpuesta y propiedades

La transpuesta de una matriz se forma al escribir una matriz con sus columnas como filas![[Pasted image 20261215104506.png]]
### Propiedades

Si A y B son matrices (de tamaño tal que las operaciones dadas están definidas) y c es un escalar, entonces
![[Pasted image 20261215104520.png]]

## 11. Matrices simétricas y anti-simétricas
![[Pasted image 20261215104610.png]]
### Práctica

Verificar a través de la resolución justificada si cada ítem es V o F
![[Pasted image 20261215104625.png]]
## 12. Operaciones elementales por fila

Se denomina OPERACIÓN ELEMENTAL sobre una matriz a cualquiera de las siguientes acciones:
![[Pasted image 20261217193525.png]]
### Operaciones elementales por fila o renglón.

_Se trabajará siempre con OE por filas_

OE1 (operación elemental tipo 1) Intercambio de dos filas.

OE2 (operación elemental tipo 2) Multiplicación de una fila por una constante diferente de cero.

OE3 (operación elemental tipo 3) Suma de un múltiplo de una fila a otra fila.
![[Pasted image 20261217193544.png]]
## 13. Matrices equivalentes

Las operaciones elementales se aplican convenientemente sobre una matriz de cualquier orden, con el fin de obtener un nueva forma de esa matriz del mismo orden la cual es equivalente a la dada

Dos MATRICES A y B son _EQUIVALENTES_, si una de ellas se obtiene a partir de la otra por medio de una secuencia finita de operaciones elementales.

Se denota: A ≈ B : “A es equivalente a B”.

![[Pasted image 20261217193811.png]]

## 14. Forma escalonada (FE) y reducida (FER)

### Forma Escalonada por filas

Una matriz A de orden mxn se llama _ESCALONADA POR FILAS o RENGLONES_ si cumple las siguientes condiciones:

- Si existen filas nulas, aparecen en la parte inferior.
- El primer elemento no nulo de cada fila no nula es 1, llamado **pivote o 1 principal**.
- En cada columna donde hay **un pivote**, los elementos por debajo de este son cero.
- Cada entrada principal de una fila es un “1” (pivote) y está en una columna a la derecha de la entrada principal de la fila superior
![[Pasted image 20261217194226.png]]

### Forma Escalonada Reducida por filas

- Si existen filas nulas, son las últimas.
- El primer elemento no nulo de cada fila no nula, llamado **pivote**, es 1.
- En cada columna donde hay un pivote, el único elemento no nulo es el 1 pivote o también entrada principal 1 es la única entrada distinta de cero en su columna.
 ![[Pasted image 20261217194243.png]]
## 15. Algoritmo de reducción a FE y FER

Una **posición pivote** en una matriz A es una ubicación en A que corresponde a un 1 principal en la forma escalonada reducida de A. Una **columna pivote** es una columna de A que contiene una posición pivote.

**Ejemplo.** El siguiente ejemplo reduce la matriz A a FE y luego a FER.
![[Pasted image 20261217194401.png]]
![[Pasted image 20261217194415.png]]
![[Pasted image 20261217194430.png]]
![[Pasted image 20261217194446.png]]
![[Pasted image 20261217195016.png]]