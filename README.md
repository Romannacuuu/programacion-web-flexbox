# Flexbox — Integrante 5

## ¿Qué es posicionamiento?

Decidir **dónde van las cosas** en la página.

> *"Como un profesor que coloca a los alumnos en fila antes de salir del aula."*

---

## Padre e hijo — `display: flex`

- **Padre** = la caja grande (menú, contenedor).
- **Hijos** = lo que hay dentro (links, botones...).

Al poner `display: flex` en el padre:

> *"Dejan de caer uno debajo de otro y pasan a formar una fila flexible, como cajas en una estantería que se pueden mover."*

---

## Los dos ejes

- **Eje principal** → *"La calle por donde van en fila."*
- **Eje cruzado** → *"La calle que cruza, de arriba a abajo."*

---

## `flex-direction`

- **`row`** → *"Fila horizontal, como asientos en un cine."*  
  Calle principal: izquierda ↔ derecha.

- **`column`** → *"Columna vertical, como pisos en un ascensor."*  
  Calle principal: arriba ↕ abajo.

---

## Alineación (solo en el padre)

**`justify-content`** — reparto a lo largo de la calle principal  
> *"¿Pegados al inicio, al centro o repartidos con espacio?"*

- `flex-start` → al inicio  
- `center` → al centro  
- `space-between` → separados, extremos al borde  

**`align-items`** — alineación en la calle que cruza  
> *"¿Arriba, al centro o abajo de la fila?"*

- `flex-start` → arriba  
- `center` → al centro  
- `flex-end` → abajo  

---

## Ejemplo mental — menú de links

Tres links dentro de una barra negra:

1. Padre con `display: flex` → los tres en **fila**.
2. `flex-direction: row` → van de **izquierda a derecha**.
3. `justify-content: space-between` → **repartidos** en la barra.
4. `align-items: center` → **centrados en altura**.

> *"Como tres carteles en una pared: en línea, separados y a la misma altura."*

---

## Chuleta

| Concepto | Metáfora |
|----------|----------|
| Posicionamiento | Colocar cosas en la página |
| `display: flex` | Padre organiza hijos en fila |
| Eje principal | Calle por donde van |
| Eje cruzado | Calle que cruza |
| `row` | Cine (horizontal) |
| `column` | Ascensor (vertical) |
| `justify-content` | Reparto en la calle principal |
| `align-items` | Arriba / centro / abajo |

*Programación Web*
