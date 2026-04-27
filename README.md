# Utility Notebooks (Gauthier)

## Description

This repository contains practical Jupyter notebooks used as daily utilities for CSV and TXT processing.

![Capture](./docs/images/Capture.png)

## Table of Contents

- [Utility Notebooks (Gauthier)](#utility-notebooks-gauthier)
- [Description](#description)
- [Table of Contents](#table-of-contents)
- [🎯 Objective of the project](#-objective-of-the-project)
- [👥 Target audience](#-target-audience)
- [⚙️ What this repository includes](#-what-this-repository-includes)
- [🗂️ Repository structure](#-repository-structure)
- [🚀 Quick start](#-quick-start)
- [🐳 Install & execute](#-install--execute)
- [🥽 Security](#-security)
- [📰 Changelog](#-changelog)
- [🩷 Acknowledgements](#-acknowledgements)
- [Environnement](#environnement)
- [🧪 Project Status](#-project-status)
- [🔒 License](#-license)
- [🤝 Contributing](#-contributing)
- [👤 Author](#-author)

## 🎯 Objective of the project

Provide small, reusable notebook-based utilities for text and dataset preparation.

## 👥 Target audience 

- Python users working with CSV or TXT files
- Students and professionals who prefer notebook workflows

## ⚙️ What this repository includes

- `.gitignore` for macOS configuration
- Core community files for open-source maintenance:
  - `CODE_OF_CONDUCT.md`
  - `CONTRIBUTING.md`
  - `SECURITY.md`
  - `CHANGELOG.md`
  - `LICENSE.md`
  - `ACKNOWLEDGEMENTS.md`
- Notebook utilities:
  - `notebooks/csv/clean_mailing.ipynb`: clean, filter, and deduplicate mailing data
  - `notebooks/csv/chunk.ipynb`: split large CSV files into smaller chunks
  - `notebooks/txt/fusion.ipynb`: merge TXT files from folders into consolidated files
- Basic documentation assets in `docs/`

## 🗂️ Repository structure

```text
utilitaire/
├── docs/
│   └── images/
│       └── Capture.png
├── notebooks/
│   ├── csv/
│   │   ├── chunk.ipynb
│   │   └── clean_mailing.ipynb
│   └── txt/
│       └── fusion.ipynb
├── .gitignore
├── ACKNOWLEDGEMENTS.md
├── CHANGELOG.md
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── LICENSE.md
├── README.md
└── SECURITY.md
```

## 🚀 Quick start

1. Create and activate a virtual environment.
2. Install notebook dependencies (`jupyter`, `pandas`).
3. Launch Jupyter Notebook.
4. Open the utility notebook you need from `notebooks/csv/` or `notebooks/txt/`.
5. Adjust local input/output paths inside notebook cells before running all cells.

## 🐳 Install & execute

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install jupyter pandas
jupyter notebook
```

Then open one notebook:
- `notebooks/csv/clean_mailing.ipynb`
- `notebooks/csv/chunk.ipynb`
- `notebooks/txt/fusion.ipynb`

## 🥽 Security

- See [SECURITY.md](./SECURITY.md) for vulnerability reporting guidelines.

## 📰 Changelog

Track all notable project changes in [CHANGELOG.md](./CHANGELOG.md).

Recommended:
- Follow a consistent format such as Keep a Changelog
- Create an entry for each release
- Include Added, Changed, Fixed, and Removed sections when relevant

## 🩷 Acknowledgements

- Use [ACKNOWLEDGEMENTS.md](./ACKNOWLEDGEMENTS.md) to credit people, tools, libraries, and communities that helped the project.

### Environnement

- **Python 3.13.5** (current notebook kernel metadata)
- **Jupyter Notebook**
- **pandas**

## 🧪 Project Status

- 🔬 **Status**: experimental
- 🧭 **Roadmap**: to be defined

## 🔒 License

- See [LICENSE.md](./LICENSE.md).

## 🤝 Contributing

Contributions are welcome.
- See [CONTRIBUTING.md](./CONTRIBUTING.md)
- Code of conduct available in [CODE_OF_CONDUCT.md](./CODE_OF_CONDUCT.md).

## 👤 Author

Gauthier Rammault
