# Trishula Matrix & Linear Transformation Lab

> **Architect:** Cliff Finneyfrock  
> **Repository:** [TrishulaSoftware/trishula-matrix-lab](https://github.com/TrishulaSoftware/trishula-matrix-lab)  
> **Status:** Sovereign, Zero-Dependency Standalone Application

---

## ⚡ Overview
Interactive 2D linear algebra transformation simulator with draggable basis vectors (i-hat, j-hat), live determinant area distortion, and eigenvalues.

This application is **100% self-contained**:
* Zero external npm packages
* Zero external CDNs or remote scripts
* Works fully offline directly in any modern browser
* Packaged in a minimal ~15MB Alpine Nginx container

---

## 🚀 Running Locally

### Option 1: Double-Click File
Simply open `index.html` in any web browser.

### Option 2: Run via Docker
```bash
docker run -d --rm -p 8080:80 ghcr.io/trishulasoftware/trishula-matrix-lab:latest
```
Then visit `http://localhost:8080`.

---

## 🛠️ Automated CI/CD Workflows
* **GitHub Pages**: Automatically deploys the static application on push to `main`.
* **GHCR Packages**: Builds and pushes the standalone Docker container to `ghcr.io/trishulasoftware/trishula-matrix-lab:latest`.
