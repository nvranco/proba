# Temario Parcial Integrador — Probabilidad y Estadística

## Unidades 1 a 4 (todo lo previo a Vectores Aleatorios y TCL)

> Basado en el apunte de J.L. Bali, las prácticas de la materia y los parciales integradores de febrero 2025.

---

## UNIDAD 1 — Probabilidad básica y Combinatoria

### 1.1 Conceptos fundamentales

- **Espacio muestral (Ω):** conjunto de todos los resultados posibles del experimento aleatorio.
- **Evento:** subconjunto del espacio muestral.
- **Álgebra de eventos:** unión (A ∪ B), intersección (A ∩ B), complemento (Aᶜ), diferencia (A − B).
- **Leyes de De Morgan:** (A ∪ B)ᶜ = Aᶜ ∩ Bᶜ y (A ∩ B)ᶜ = Aᶜ ∪ Bᶜ. *Apareció explícita en el integrador 21/02/25, ej. 2.*

### 1.2 "Al menos", "a lo sumo", "exactamente"

- *Al menos uno de A, B:* A ∪ B
- *Exactamente uno:* (A ∩ Bᶜ) ∪ (Aᶜ ∩ B)
- *Ninguno:* Aᶜ ∩ Bᶜ
- *A lo sumo uno:* (A ∩ B)ᶜ

### 1.3 Axiomas de probabilidad (Kolmogorov)

1. P(A) ≥ 0
2. P(Ω) = 1
3. Si A₁, A₂, … son disjuntos: P(∪Aᵢ) = Σ P(Aᵢ)

**Consecuencias:**

- P(Aᶜ) = 1 − P(A)
- P(A ∪ B) = P(A) + P(B) − P(A ∩ B)
- Si A ⊂ B, entonces P(A) ≤ P(B)

### 1.4 Modelo de Laplace (equiprobabilidad)

$$P(A) = \frac{\#A}{\#\Omega} = \frac{\text{casos favorables}}{\text{casos totales}}$$

### 1.5 Combinatoria

| Herramienta              | Fórmula                | Cuándo usarla                   |
| ------------------------ | ---------------------- | ------------------------------- |
| Argumento multiplicativo | n₁ · n₂ · … · nₖ       | k decisiones independientes     |
| Permutaciones            | n!                     | Ordenar n elementos distintos   |
| Variaciones              | n!/(n−k)!              | k de n, **importa el orden**    |
| Combinaciones            | C(n,k) = n!/[k!(n−k)!] | k de n, **NO importa el orden** |

### 1.6 Extracciones SIN reposición (clave hipergeométrico)

De una urna con K rojas y N−K blancas, sacando n sin reposición, la probabilidad de obtener exactamente k rojas:
$$P(X = k) = \frac{\binom{K}{k}\binom{N-K}{n-k}}{\binom{N}{n}}$$

### 1.7 Ejercicios para practicar

- Apunte Cap. 1: ejercitación 1.7
- Apunte Cap. 2: ejercitación 2.5
- Apunte Cap. 3: ejercitación 3.4
- Práctica 0 (Combinatoria) — toda

---

## UNIDAD 2 — Probabilidad Condicional e Independencia

### 2.1 Definición

$$P(A|B) = \frac{P(A \cap B)}{P(B)}, \quad P(B) > 0$$

### 2.2 Regla del producto (multiplicativa)

$$P(A \cap B) = P(A|B) \cdot P(B) = P(B|A) \cdot P(A)$$

**Generalización:** P(A₁ ∩ A₂ ∩ … ∩ Aₙ) = P(A₁)·P(A₂|A₁)·P(A₃|A₁∩A₂)·…

*Útil para eventos ordenados en el tiempo: "primero pasa A, después B".*

### 2.3 Probabilidad total

Si B₁, …, Bₙ es una **partición** de Ω:
$$P(A) = \sum_{i=1}^{n} P(A|B_i) \cdot P(B_i)$$

*Útil cuando A está "en el futuro" y queremos calcular su probabilidad condicionando sobre todos los escenarios pasados posibles.*

### 2.4 Teorema de Bayes

$$P(B_i|A) = \frac{P(A|B_i) \cdot P(B_i)}{\sum_j P(A|B_j) \cdot P(B_j)}$$

*Útil para "dar vuelta" un condicional: nos preguntan por la causa sabiendo el efecto.*

### 2.5 Independencia

- **Eventos:** A y B son independientes si P(A ∩ B) = P(A)·P(B), equivalentemente P(A|B) = P(A).
- **No confundir** independencia con incompatibilidad (disjuntos). Dos eventos disjuntos con probabilidad positiva NUNCA son independientes.

### 2.6 Pista para reconocer ejercicios

- "Sabiendo que…" → condicional, posiblemente Bayes
- "¿Cuál es la probabilidad de que…?" cuando hay varios escenarios → probabilidad total
- "Se hace tal cosa, y luego…" → regla del producto

### 2.7 Ejercicios para practicar

- Apunte Cap. 4: 4.5 (ejercitación completa)
- Práctica 2 — completa
- **Parcial 25/09/2024 ej. 1 y 2** (seguros, bolitas con/sin reposición) — muy típicos del integrador

---

## UNIDAD 3 — Variables Aleatorias Discretas y Familias

### 3.1 Conceptos base

- **Variable aleatoria discreta X:** función con rango Rₓ contable.
- **Función de probabilidad puntual:** pₓ(x) = P(X = x), con Σ pₓ(x) = 1.
- **Función de distribución acumulada:** Fₓ(x) = P(X ≤ x), función escalera no decreciente, continua a derecha, con límites 0 y 1.

### 3.2 Esperanza (valor esperado / media)

$$E(X) = \sum_{x \in R_X} x \cdot p_X(x)$$

**Propiedades:**

- E(aX + bY) = a·E(X) + b·E(Y) (linealidad, siempre vale)
- E(c) = c (constante)
- **Fórmula del estadístico inconsciente:** E(h(X)) = Σ h(x)·pₓ(x)

### 3.3 Varianza

$$V(X) = E[(X - E(X))^2] = E(X^2) - [E(X)]^2$$

**Propiedades:**

- V(X) ≥ 0
- V(aX + b) = a²·V(X) — *ojo: el término constante no afecta la varianza*
- V(X + Y) = V(X) + V(Y) **sólo si X, Y son independientes**
- Desvío estándar: SD(X) = √V(X)

### 3.4 Familias de distribuciones discretas

| Distribución      | Notación    | Modela                                    | pₓ(k)                      | E(X)  | V(X)      |
| ----------------- | ----------- | ----------------------------------------- | -------------------------- | ----- | --------- |
| Bernoulli         | Be(p)       | 1 ensayo, éxito/fracaso                   | p^k (1−p)^(1−k), k∈{0,1}   | p     | p(1−p)    |
| Binomial          | Bi(n, p)    | # éxitos en n ensayos indep.              | C(n,k) pᵏ (1−p)^(n−k)      | np    | np(1−p)   |
| Geométrica        | Ge(p)       | # ensayos hasta 1er éxito                 | (1−p)^(k−1) · p, k≥1       | 1/p   | (1−p)/p²  |
| Hipergeométrica   | Hg(N, K, n) | # éxitos en n extracciones SIN reposición | C(K,k)·C(N−K, n−k)/C(N,n)  | n·K/N | —         |
| Binomial Negativa | BN(r, p)    | # ensayos hasta r-ésimo éxito             | C(k−1, r−1) pʳ (1−p)^(k−r) | r/p   | r(1−p)/p² |
| Poisson           | P(λ)        | # eventos en intervalo, tasa λ            | e^(−λ) λᵏ / k!             | λ     | λ         |

### 3.5 Cuándo usar cada una (¡esto es lo que más te van a preguntar!)

- **Bernoulli:** un solo ensayo con dos resultados.
- **Binomial:** fijo el número de ensayos, cuento éxitos. Independencia + misma probabilidad p.
- **Geométrica:** sigo hasta el primer éxito, cuento ensayos totales.
- **Hipergeométrica:** extracciones SIN reposición (p cambia turno a turno).
- **Binomial Negativa:** sigo hasta acumular r éxitos.
- **Poisson:** conteos de eventos raros en tiempo/espacio, o aproximación de Bi(n,p) cuando n grande y p chica (λ ≈ np).

### 3.6 Trucos típicos de parcial

- Cuando piden "al menos uno" → P(X≥1) = 1 − P(X=0). Muchísimo más fácil que sumar.
- Combinación de distribuciones: parámetro p de una geométrica puede provenir de una binomial. *Ejemplo clásico del apunte: tuercas defectuosas — sección 6.4.*
- Ojo con "antes del sexto día": traducir a P(X ≤ 5) o P(X < 6).

### 3.7 Ejercicios para practicar

- Apunte Cap. 5: 5.6
- Apunte Cap. 6: 6.4 (integradores), ejercitación final del capítulo
- Práctica 3 (Variables Aleatorias Discretas) — completa
- **Parcial 23/04/2025 ej. 1c, 1d** (binomial + geométrica combinadas)
- **Parcial 25/09/2024 ej. 1c, 2** (binomial, geométrica, hipergeométrica)

---

## UNIDAD 4 — Variables Aleatorias Continuas y Familias

### 4.1 Conceptos base

- **Función de densidad de probabilidad fₓ(x):**
  - fₓ(x) ≥ 0
  - ∫₋∞^∞ fₓ(x) dx = 1
- **P(X = c) = 0** para todo c (no hay probabilidad puntual).
- **P(a ≤ X ≤ b) = ∫ₐᵇ fₓ(x) dx** (los ≤ vs < son indistintos).
- **Función acumulada:** Fₓ(x) = ∫₋∞^x fₓ(t) dt, y por TFC: fₓ(x) = Fₓ'(x).

### 4.2 Esperanza y varianza

$$E(X) = \int_{\mathbb{R}} x \cdot f_X(x) \, dx, \quad V(X) = E(X^2) - E(X)^2$$

Mismas propiedades que en el caso discreto (linealidad, V(aX+b) = a²V(X), etc.).

### 4.3 Hallar la constante de normalización

**Patrón clásico de parcial** (apareció en el integrador 21/02/25 ej. 1):
Dada fₓ(x) = c·g(x) en un soporte, hallar c usando ∫ fₓ = 1.

### 4.4 Cambio de variable

Si Y = h(X) con h monótona y derivable:
$$f_Y(y) = f_X(h^{-1}(y)) \cdot \left| \frac{d}{dy} h^{-1}(y) \right|$$

En la práctica suele ser más fácil pasar por la acumulada:
F_Y(y) = P(Y ≤ y) = P(h(X) ≤ y) y después derivar.

### 4.5 Familias de distribuciones continuas

#### Uniforme U(a, b)

- fₓ(x) = 1/(b−a) en [a, b]
- E(X) = (a+b)/2
- V(X) = (b−a)²/12
- Fₓ(x) = (x−a)/(b−a) en [a, b]

#### Exponencial ε(λ)

- fₓ(x) = λ·e^(−λx) para x > 0
- Fₓ(x) = 1 − e^(−λx) para x > 0
- E(X) = 1/λ
- V(X) = 1/λ²
- **Propiedad de falta de memoria:** P(X > s+t | X > s) = P(X > t)
- *Conexión con Poisson:* si los conteos siguen Poisson(λ), el tiempo entre eventos es Exp(λ).

#### Normal N(μ, σ²)

- fₓ(x) = (1/(σ√(2π)))·exp(−(x−μ)²/(2σ²))
- E(X) = μ, V(X) = σ²
- **Estandarización:** Z = (X − μ)/σ ~ N(0,1)
- Tabla: φ(z) = P(Z ≤ z)
- Simetría: φ(−z) = 1 − φ(z)
- Notación de percentiles: z_α tal que P(Z > z_α) = α; z₀.₀₂₅ = 1.96, z₀.₀₅ = 1.645
- Combinaciones lineales: si X ~ N(μ₁, σ₁²), Y ~ N(μ₂, σ₂²) independientes, entonces aX + bY ~ N(aμ₁ + bμ₂, a²σ₁² + b²σ₂²).

#### Gamma Γ(α, λ) (opcional según docente)

- E(X) = α/λ
- V(X) = α/λ²
- Caso α = 1: coincide con Exp(λ)
- Suma de Exp(λ) independientes → Γ(n, λ)

### 4.6 Trucos típicos de parcial

- "Probabilidad de que dure más de t" en exponencial → e^(−λt) directo.
- Falta de memoria: cuando un ejercicio dice "ya pasaron s unidades, ¿probabilidad de…?", probar primero si es exponencial.
- En normal, dibujar la curva y marcar la región que se pide. La estandarización casi nunca falla.
- "Hallar c tal que P(X ≤ c) = α" → buscar el percentil en la tabla.

### 4.7 Mezclas (clásico en integrador)

Cuando un objeto puede provenir de dos poblaciones (ej. dos tipos de componente), usar probabilidad total:
$$P(X > t) = P(X > t | \text{tipo 1}) P(\text{tipo 1}) + P(X > t | \text{tipo 2}) P(\text{tipo 2})$$

*Apareció en el integrador 28/02/25 ej. 2 (componente eléctrico) y en el ejercicio resuelto de las baterías del apunte (Cap. 8 ej. 8 y 10 de la práctica).*

### 4.8 Ejercicios para practicar

- Apunte Cap. 7: ejercitación
- Apunte Cap. 8: ejercitación 8.5 (ejercicios 1-15 cubren Uniforme, Exp, Normal y mezclas)
- Práctica 4 (Variables Aleatorias Continuas) — completa
- **Parcial 23/04/2025 ej. 1** (densidad polinómica + acumulada + condicional + combinación con discreta)
- **Parcial integrador 21/02/25 ej. 1** (modelo similar, varillas con densidad a(x−1)(4−x))
- **Parcial integrador 28/02/25 ej. 1, 2** (densidad 2/x³ + mezcla exponencial)

---

## RESUMEN ESTRATÉGICO PARA LA SEMANA

### Orden sugerido de práctica

1. **Días 1-2: Unidades 1 y 2.** Repasar combinatoria y meterse de lleno con Bayes y probabilidad total. Hacer Práctica 2 completa.
2. **Días 3-4: Unidad 3.** Memorizar las 6 familias discretas + sus E y V. Hacer Práctica 3 y los ejercicios 1c-1d de parciales viejos.
3. **Días 5-6: Unidad 4.** Densidades + Normal + Exponencial. Hacer ejercitación 8.5 y los ejercicios 1 de los dos integradores 2025.
4. **Día 7:** Hacer los dos parciales integradores 2025 completos cronometrados.

### Lo que está GARANTIZADO que va a caer

1. Un ejercicio con **densidad continua + hallar constante + E + V** (estilo varillas o frascos).
2. Un ejercicio con **mezcla / probabilidad total** (componentes, baterías).
3. Una combinación de **continua + discreta**: por ejemplo, definir un evento sobre una variable continua y contar cuántas veces ocurre en n repeticiones (binomial) o hasta cuándo (geométrica/binomial negativa).
4. **Bayes** en algún punto (típicamente como inciso "¿cuál es la probabilidad de que sea del primer tipo?").

### Lo que NO entra en el integrador

- Vectores aleatorios (lo van a ver en clase, queda para después).
- TCL y Tchebyshev (lo van a ver en clase, queda para después).
- Intervalos de confianza, χ², t de Student — eso es contenido del final.

### Tabla de Normal estándar

Tener a mano una tabla de φ(z) o la fórmula `φ⁻¹(0.95)=1.645`, `φ⁻¹(0.975)=1.96`, `φ⁻¹(0.99)=2.33`, `φ⁻¹(0.995)=2.575`.
