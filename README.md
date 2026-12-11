# Tamriel Book Library

Frontend website for searching and reading books from The Elder Scrolls universe.

## Current prototype

The supplied "Tamriel Library — three views" HTML prototype is the starting point. The initial architecture separates markup, styles and behaviour into `index.html`, `css/main.css` and `js/app.js`. The prototype contains sample/mock data and is not yet connected to the UESP dump or a database.

## Planned project structure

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
│   ├── core/ (view-controller.js, state.js, config.js)
│   ├── data/ (library-data.js, data-transformer.js, library-service.js)
│   ├── visualisation/ (graph-renderer.js, radial-layout.js, tree-layout.js, node-renderer.js, link-renderer.js, label-manager.js, starfield.js, minimap.js)
│   ├── archive/ (archive-controller.js, search.js, sorting.js, pagination.js, book-details.js)
│   └── utils/ (colour-utils.js, resize-handler.js)
├── backend/ (future API/services/repositories/database)
├── docs/
│   └── ARCHITECTURE.md
└── README.md
```

## Views

- **Radial:** mind-map style library exploration.
- **Tree:** hierarchical exploration.
- **Archive:** searchable, sortable, paginated book catalogue and details.

Each view should use the same shared library data source. The backend and SQLite database are future work. See [Architecture](docs/ARCHITECTURE.md).
