# MedievalDB Design

An ER model to represent a given scenario and convert the model into a relational schema.

The scenario has been given in the pdf ([`DatabaseScenario.pdf`](./DatabaseScenario.pdf)).

Read the report ([`Report.pdf`](./Report.pdf)) for additional information.

## 🎓 About

CS3101 (Databases) Practical 1, University of St Andrews, 2021-22. Solo project. The report source is `Report.org` (exported to `Report.tex` and `Report.pdf`).

## 📜 The scenario

MedievalDB is an imagined subscription website for history students. It holds records of medieval historical figures (AD 700 to 1550) with their marriages, parents and children, the titles they held and when, the battles they fought in and whether they won, and references to books and manuscripts with exact page numbers. Paying users can also unlock a "Modern People" expansion that extends some dynastic lines to the present day.

## 🗺️ ER diagram

![ER diagram](./er-diagram.drawio.png)

It is also available as [`er-diagram.svg`](./er-diagram.svg) (open in a browser) and [`er-diagram.drawio`](./er-diagram.drawio) (open in diagrams.net). Historical figure is a subclass of person, so non-historical people can still be authors of sources, and title is a weak entity of state.

## 🧱 Relational schema

Primary keys are underlined in the report, and `*` marks a foreign key.

* `person (id, name, gender, date_of_birth, date_of_death, age)`
* `historical_figure (id*, summary)`
* `state (id, name, description, ruling_title)`
* `country (id, name)`
* `battle (id, name, date, location, state_id*)`
* `source (ISBN, title)`
* `user (email_address, password, has_expansion_pack)`
* `title (state_id*, fief, rank, start_date, end_date, historical_figure_id*)`
* Relationship tables: `is_married_to`, `parent_of`, `occupied`, `b_reference`, `h_reference`, `fought_in`, `wrote`

## 🔍 Functional dependencies and normal form

Each table's non-key attributes depend on its key, for example `id -> name, gender, date_of_birth, date_of_death, age` in `person` and `ISBN -> title` in `source`.

The report concludes the schema is in **2NF** but not 3NF or BCNF. `age` is a derived attribute, so in `person` there is a transitive dependency `{date_of_birth, date_of_death} -> age`.
