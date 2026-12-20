# Contexto Progol — handoff para otro agente

Corte: **sábado 19 dic 2026, ~21:10 hora Ciudad de México**.
Idioma del usuario: español (México). Publicar tablas **en el chat**; a menudo no ve canvases.

Este archivo es el estado del experimento de quinielas Progol (Lotería Nacional / Pronósticos) entre los concursos **2361–2363**. El siguiente concurso a armar, si el usuario lo pide, es el **2364**.

---

## 1. Qué es el juego

14 partidos. En cada uno se marca **L** (gana local), **E** (empate) o **V** (gana visita).

Solo cuentan **90 minutos + añadido**. Extra y penales **no** cuentan (finales Liga MX y Argentina incluidas).

Premios desde **10** aciertos (10, 11, 12, 13, 14). Costo **$15** por quiniela.

---

## 2. Lo que el usuario exige (no reabrir)

Desde el 8 dic 2026:

- Objetivo: **14**.
- Mínimo para recuperar la inversión: **13**.
- El 10 no es la meta. Solo “salva” si las 128 quinielas de una tabla de 7 dobles caen en 10 y el premio de 10 es de unos cientos de pesos.

**Base = 7 dobles por tabla** = 128 quinielas = **$1,920**. No sustituir A–D por un cazador de 8–11 dobles.

Paquete habitual: **seis tablas** en 3 pares:

| Par | Lógica | En los 7 dobles |
|-----|--------|-----------------|
| **A / B** | Cuantitativo: los 7 más abiertos (menor max p de-vig) + finales aún abiertas | A = **LE**, B = **EV** |
| **A_MM / B_MM** | Empates de la fuente **MM** como splits 3-vías + casilla de liguilla si la ida está abierta | A_MM = **LE**, B_MM = **EV** |
| **C / D** | Híbrido: dobla lo que A y A_MM dejan **sencillo a la vez** | C = **LE**, D = **EV** |

**C13** (extra, encima de las seis, no en su lugar): 2 triples + 5 dobles = 288 quinielas, **$4,320**. “C13” = cazador de 13 aciertos, no el número de concurso. El usuario primero la sacó (“siempre 7 dobles”) y luego la volvió a meter (“deja el C13”).

Reglas duras:

- **Nunca dobles L/V.** En un doble siempre se cubre E (LE o EV).
- No sencilla con max de-vig **< 50%** salvo que 7 dobles lo obliguen. Para **trabar** una sencilla y recablear un doble: **≥ 55%**.
- B es la cola **EV** (en 2362 B ganó porque los abiertos salieron V/E).
- **MM no se copia como sencilla.** Sus E disparan splits LE/EV. En Premier grande MM a veces va con el favorito y se le escapa el E.
- Finales de liguilla: **esperar la ida** antes de trabar. En Liga MX, empate global → clasifica el mejor de temporada regular (eso no cambia el Progol: solo 90′ de cada partido).
- El viernes, antes del cierre (21:00 CDMX), recablear casilla de liguilla si la ida lo exige; no rediseñar el paquete.
- OddsMath a veces lista el local/visitante al revés de Progol (pasó con River/Rosario): voltear 1 y 2.

De-vig: `p_i = (1/O_i) / Σ(1/O)`. Fuentes: OddsMath (Europa), ProgolHoy o libros MX para Liga MX. Stats de una tabla: Poisson-binomial; reportar E[hits], P(10+), P(13+), P(14).

Con 7 dobles y 7 sencillas < 50%, **P(13+) por tabla ~ 0.1–0.2%**. El 13 del *paquete* vive en que la unión de dobles de los 3 pares cubra las 14 casillas.

---

## 3. Fuente MM

Tabla/persona que el grupo sigue. Sobrepondera empates (~5–7 E vs ~3.5 reales). Pone E cuando la tabla está a 0–4 puntos o el relato es “parejo / fondo / derbi”. En partidos grandes de Premier va con el favorito.

| Concurso | Fila MM | Hits | Notas |
|----------|---------|------|-------|
| 2360 | 7 E | **4** | El 8 no es su nivel |
| 2361 | `L E E L E V L L E E L E L L` | **8** | Pescó 3 de 4 empates reales |
| 2362 | `L L L E V V L E L E V L E E` | **5** | Oficial `E L L V L E E L V V V L E V` |
| 2363 | `L E E V V L L V E L E E E V` | **6** | E en 2, 3, 9, 11, 12, 13. Casilla 5 es V. Casilla 7 MM=L se overrideó a V (Roma); esta vez MM tenía razón |

---

## 4. Historial 2361

Oficial: **`V E L L V V E L E L V E L L`**

- A **7**, B **6**, MM **8**, premio **$0**.
- Agujeros compartidos A/B: Arsenal E, Friburgo E, Lyon V, Feyenoord E.
- Swap Arsenal LE → Atlas LE fue neto cero.
- Incentivo Rayados V pagó en B.
- Lección Feyenoord: no compartir una sola letra en un derbi (entonces A y B compartían L). En 2363 se aplicó al revés (compartir V en Lazio–Roma) y **también falló**.

---

## 5. Historial 2362

Oficial: **`E L L V L E E L V V V L E V`**

Seis tablas, 7 dobles:

- A/B dobles **1, 4, 7, 8, 11, 13, 14**
- A_MM/B_MM **1, 4, 7, 8, 10, 13, 14**
- C/D **1, 4, 5, 8, 10, 13, 14**

Hits: **B=10, B_MM=10, D=9, A=A_MM=C=8, MM=5**. B y B_MM cobraron 10. Las 128 de B cayeron en 10.

Fallos de B/B_MM: Chelsea L, City E, Venezia L, Estrasburgo V.

Venezia 2-1 (L) tapó a B en 13: EV no cubre L. **El par LE/EV solo pega 14 las dos si los 7 dobles salen E.**

Lección para 2363: C/D debe doblar lo que A y A_MM dejan sencillo a la vez. No dejar Chelsea/City/Estrasburgo como sencilla en las seis.

Premios no oficiales 2362 (quinielaposible): 10~$206, 13~$102k.

---

## 6. Concurso 2363 — cerrado

Cierre de venta: viernes 11 dic 2026, 21:00 CDMX.
Oficial Lotería 14/12/2026: **`L E E V E V L E L V E V V L`**
Bolsa 7.9M. No hubo 14. Un 13 cobró $1,260,751. 10 = $573.05.

### Cartelera y 90′

| # | Partido | 90′ | Real |
|---|---------|-----|------|
| 1 | Guadalajara – Cruz Azul (vuelta final Liga MX) | 2-1 | **L** |
| 2 | Levante – Alavés | 3-3 | **E** |
| 3 | Depor – Athletic | 1-1 | **E** |
| 4 | Fulham – Brentford | 0-2 | **V** |
| 5 | Sunderland – Forest | 2-2 | **E** |
| 6 | Lecce – Sassuolo | 0-1 | **V** |
| 7 | Lazio – Roma | 2-1 | **L** |
| 8 | Nápoles – Milán | 1-1 | **E** |
| 9 | Lorient – Lille (oficial; no Mónaco) | 2-0 | **L** |
| 10 | Lyon – Marsella | 1-2 | **V** |
| 11 | River – Rosario (Progol: River local) | 0-0 | **E** |
| 12 | Casa Pia – Nacional | 0-1 | **V** |
| 13 | PAOK – Panathinaikos | 1-2 | **V** |
| 14 | Beveren – Cercle | 3-0 | **L** |

Cinco empates: 2, 3, 5, 8, 11.

Ida jueves 10: **Cruz Azul 2-1 Chivas**. Govea expulsado 90+10. Casilla 1 (vuelta Akron, dom 20:07) se quedó LE/EV: Chivas debía ganar a 90′ para irse a 2-2 y semilla; a Cruz Azul le bastaba E. De-vig ~40/29/31, no se trabó L. Chivas ganó 2-1 a 90′ (**L** pagó). Cruz Azul pudo ser campeón por extra/global; Progol solo mira los 90′.

Ningún partido ≥ 50% de-vig el viernes. River 48.9% L.

### Dobles lock 2363

- A/B: **1, 2, 5, 6, 9, 13, 14**
- A_MM/B_MM: **1, 2, 3, 9, 11, 12, 13** (6 E de MM + final). Sencillas 8 y 14 = L de mercado, no la V de MM.
- C/D: **1, 4, 5, 6, 7, 8, 10** (Fulham, Roma, Nápoles, Lyon = agujeros compartidos de A y A_MM)
- C13: triples **2 y 6**; dobles **1 LE, 5 EV, 7 EV, 9 EV, 13 EV**

Unión de dobles A + A_MM + C = las 14 casillas.

Único recable viernes (~22:20, **después** del cierre 21:00): C y D casilla 2 L → V. Irrelevante: Levante fue E y L/V fallan las dos.

### Filas jugadas

| # | Partido | A | B | A_MM | B_MM | C | D | C13 |
|---|---------|---|---|------|------|---|---|-----|
| 1 | Guadalajara – Cruz Azul | LE | EV | LE | EV | LE | EV | LE |
| 2 | Levante – Alavés | LE | EV | LE | EV | V | V | LEV |
| 3 | Depor – Athletic | V | V | LE | EV | V | V | V |
| 4 | Fulham – Brentford | V | V | V | V | LE | EV | V |
| 5 | Sunderland – Forest | LE | EV | V | V | LE | EV | EV |
| 6 | Lecce – Sassuolo | LE | EV | L | L | LE | EV | LEV |
| 7 | Lazio – Roma | V | V | V | V | LE | EV | EV |
| 8 | Nápoles – Milán | L | L | L | L | LE | EV | L |
| 9 | Lorient – Lille | LE | EV | LE | EV | V | V | EV |
| 10 | Lyon – Marsella | L | L | L | L | LE | EV | L |
| 11 | River – Rosario | L | L | LE | EV | L | L | L |
| 12 | Casa Pia – Nacional | L | L | LE | EV | L | L | L |
| 13 | PAOK – Panathinaikos | LE | EV | LE | EV | V | V | EV |
| 14 | Beveren – Cercle | LE | EV | L | L | L | L | L |

### Hits 2363 — nadie cobra

| Tabla | Hits | Premio |
|-------|------|--------|
| A_MM | **7** | $0 |
| B_MM | **7** | $0 |
| D | **7** | $0 |
| C13 | **7** | $0 |
| A | 6 | $0 |
| C | 6 | $0 |
| MM | 6 | $0 |
| B | **5** | $0 |

Must-win Chivas L pagó en A, A_MM, C, C13. C13 sí tapó Levante E y Lecce V (triples) y se quedó en 7.

### Qué falló (tres capas)

1. **Estructural LE/EV.** A no cubre V en sus dobles: Lecce V y PAOK V mataron 2. B no cubre L: Chivas L, Lorient L, Beveren L mataron 3. El par solo pega 14 si los 7 dobles salen E.
2. **Sencillas compartidas < 50%** (mismo patrón Chelsea/City/Estrasburgo): Athletic V→E, Roma V→L, Napoli L→E, Lyon L→V, Casa Pia L→V. D tenía Lyon. B_MM Casa Pia. C tenía Napoli E y Lazio L. Nadie juntó Napoli E + Lyon V + Casa Pia V + Lazio L.
3. **Override Roma.** MM tenía L en Lazio; se pasó a V por Feyenoord. Lazio ganó 2-1. Si A_MM se queda L, sube de 7 a 8. Sigue sin 10. El 10 pedía cubrir tres de esas sencillas raras a la vez.

---

## 7. Costos de referencia

- Una tabla 7 dobles: $1,920
- Seis tablas: $11,520
- C13 extra: $4,320
- Paquete 2363 con C13: $15,840
- 2362 (sin C13): $11,520; B y B_MM cobraron 10

---

## 8. Qué tiene que hacer el agente siguiente

1. Si el usuario pide el **2364**: misma arquitectura 6 × 7 dobles ± C13. Esperar idas de liguilla. De-vig OddsMath. MM E = splits, no sencilla. C/D tapa agujeros compartidos de A y A_MM. Sin L/V. Barra 13/14. Tablas en el chat.
2. No rediseñar a más de 7 dobles en A–D salvo que el usuario lo pida otra vez.
3. C13 es opcional y va **encima**; no sustituye a C/D.
4. Recable de viernes: solo casilla de liguilla si la ida cambia el incentivo, y sencillas al favorito de mercado si un 3-vías se volteó. No rearmar los 7 slots.
5. Lección nueva 2363: no compartir **ni L ni V** en un derbi (Feyenoord fue L compartida; Lazio fue V compartida). C/D con LE/EV en el derbi sí cubrió Lazio L por el lado C.
6. Lección reiterada: LE no pega V, EV no pega L. El 13 del paquete depende de diversificar agujeros, no de adivinar mejor el favorito de 40–46%.

---

## 9. Preferencias guardadas del usuario

- Barra 13/14, no el 10 (8 dic 2026).
- Base 7 dobles; ajustar qué casillas se doblan. C13 extra cuando lo pida, sin rediseñar las seis (9 dic 2026).
