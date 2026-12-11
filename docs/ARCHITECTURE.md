# Tamriel Book Library Architecture

## Frontend flow

```mermaid
flowchart TD
  User[User] --> UI[HTML interface]
  UI --> Controller[View controller]
  Controller --> Radial[Radial view]
  Controller --> Tree[Tree view]
  Controller --> Archive[Archive catalogue]
  Radial --> Data[Shared library data]
  Tree --> Data
  Archive --> Data
  Data --> Mock[Current sample data]
  Data -. future .-> Service[Library service / API]
  Service -. future .-> DB[(SQLite)]
  UESP[UESP source dump] -. future import .-> DB
```

The radial, tree and archive screens are different interfaces to the same book library, rather than separate data stores.

## Initial preservation split

The supplied HTML prototype should be split while preserving its current behaviour:
- `index.html`: page markup and view containers.
- `css/main.css`: the existing stylesheet.
- `js/app.js`: existing JavaScript including sample data, D3 layouts and rendering, selection/zoom, starfield/minimap, view switching and archive search/sort/pagination/details.
- D3.js v7.8.5 is currently loaded from a CDN.

This is a preservation step, not a redesign. Prototype records are generated mock data, not imported UESP records.

## Target modular structure

```text
Tamriel-Book-Library/
├── index.html
├── assets/
│   ├── backgrounds/
│   ├── book-covers/
│   └── icons/
├── css/
│   ├── main.css
│   ├── layout.css
│   ├── components.css
│   ├── radial.css
│   ├── tree.css
│   └── archive.css
├── js/
│   ├── app.js
│   ├── core/
│   │   ├── view-controller.js
│   │   ├── state.js
│   │   └── config.js
│   ├── data/
│   │   ├── library-data.js
│   │   ├── data-transformer.js
│   │   └── library-service.js
│   ├── visualisation/
│   │   ├── graph-renderer.js
│   │   ├── radial-layout.js
│   │   ├── tree-layout.js
│   │   ├── node-renderer.js
│   │   ├── link-renderer.js
│   │   ├── label-manager.js
│   │   ├── starfield.js
│   │   └── minimap.js
│   ├── archive/
│   │   ├── archive-controller.js
│   │   ├── search.js
│   │   ├── sorting.js
│   │   ├── pagination.js
│   │   └── book-details.js
│   └── utils/
│       ├── colour-utils.js
│       └── resize-handler.js
├── backend/ (future)
│   ├── api/
│   ├── services/
│   ├── repositories/
│   └── database/
└── docs/
    └── ARCHITECTURE.md
```

## Responsibilities

- **core:** application state and view selection.
- **data:** source records, hierarchy transformation and a single library-service interface.
- **visualisation:** D3 rendering, radial/tree layout, nodes, links, label placement, starfield and minimap.
- **archive:** filtering/search, sorting, paging, book details and map-selection integration.
- **utils:** shared colour and resize helpers.
- **backend:** future API and SQLite persistence; not implemented in this prototype.

## Proposed relational model

```mermaid
erDiagram
  PROVINCE ||--o{ AUTHOR : contains
  AUTHOR ||--o{ BOOK : credited
  BOOK ||--o{ BOOK_ALIAS : has
  BOOK ||--o{ BOOK_SOURCE : evidenced_by
  PROVINCE { integer province_id PK string name }
  AUTHOR { integer author_id PK integer province_id FK string name }
  BOOK { integer book_id PK integer author_id FK string title string province string written_as }
  BOOK_ALIAS { integer alias_id PK integer book_id FK string alias }
  BOOK_SOURCE { integer source_id PK integer book_id FK string source_page string evidence }
```

This schema is a proposal for the later database, not an existing database definition.
