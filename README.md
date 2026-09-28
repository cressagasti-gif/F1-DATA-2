<h1 align="center">F1 Drivers Registry</h1>
<p align="center">
  <b>Python · SQLite · Jupyter Notebook</b><br>
  In-memory F1 driver registry — query a team and get its drivers and results
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&labelColor=0D0D0D">
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&labelColor=0D0D0D">
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&labelColor=0D0D0D">
</p>

---

## EN

A small exercise that builds a **registry of Formula 1 drivers** — their
statistics and wins — and lets you query it by team.

The registry lives in an **in-memory SQLite** database (via Python's built-in
`sqlite3`), created and populated when the notebook runs. Nothing is written to
disk, so it resets every time you restart the kernel.

### How to run

1. Open the notebook
2. **Run all** — this creates and populates the in-memory database
3. Type a team name into the query cell
4. Read the results

```
Ferrari, Red Bull, Mercedes, McLaren, Williams, ...
```

> **Note on the notebook:** the earlier cells are consolidated into the first
> code cell on purpose, so the database is created in memory in a single,
> predictable step. Run all cells from the top.

### What it demonstrates

- Using SQL through Python's `sqlite3` without installing a database server
- The difference between storing data in a dict and storing it in a relational
  schema you can actually query
- Multi-table relationships: drivers, teams and results

---

## ES

Ejercicio pequeño que construye un **registro de pilotos de Fórmula 1** — sus
estadísticas y victorias — y permite consultarlo por equipo.

El registro vive en una base **SQLite en memoria** (con el módulo `sqlite3` de
Python), que se crea y se puebla al ejecutar el notebook. No se escribe nada en
disco, así que se reinicia cada vez que se reinicia el kernel.

### Cómo ejecutarlo

1. Abrí el notebook
2. **Ejecutar todo** — esto crea y puebla la base en memoria
3. Escribí el nombre de un equipo en la celda de consulta
4. Leé los resultados

```
Ferrari, Red Bull, Mercedes, McLaren, Williams, ...
```

> **Nota sobre el notebook:** las celdas anteriores están consolidadas en la
> primera celda de código a propósito, para que la base se cree en memoria en un
> único paso predecible. Ejecutá todas las celdas desde arriba.

### Qué demuestra

- Usar SQL desde el `sqlite3` de Python sin instalar un servidor de base de datos
- La diferencia entre guardar datos en un diccionario y guardarlos en un esquema
  relacional sobre el que realmente se puede consultar
- Relaciones entre varias tablas: pilotos, equipos y resultados

---

## Licencia

MIT — ver [LICENSE](LICENSE).
