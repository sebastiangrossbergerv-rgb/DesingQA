# QA Design Lab 🧪

Sitio web de estudio para repasar **Diseño de Software** con enfoque para Ingenieros de Calidad (QA).

Construido a partir de apuntes de Diseño II: Patrones de diseño, principios SOLID, code smells, refactoring, métricas de complejidad y más.

## ✨ Características

- **📖 Tutorial guiado** — 12 temas con teoría concisa y ejemplos en código
- **📝 Examen interactivo** — 60+ preguntas con filtro por tema y explicación inmediata
- **🃏 Flashcards** — 50+ tarjetas para memorización rápida (estilo Anki)
- **🧪 Tip de QA** — Cada tema incluye una nota práctica desde la perspectiva de calidad
- **🎨 Diseño editorial** — Estética cuidada, tipografía Fraunces + JetBrains Mono

## 🚀 Cómo usar

### Localmente

Simplemente abre `index.html` en tu navegador. No requiere build ni servidor.

```bash
# Si quieres servirlo con un servidor estático:
python3 -m http.server 8000
# Luego abre http://localhost:8000
```

### Publicar en GitHub Pages

1. Crea un repositorio en GitHub (ej: `qa-design-lab`)
2. Sube los archivos:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: QA Design Lab"
   git branch -M main
   git remote add origin https://github.com/TU_USUARIO/qa-design-lab.git
   git push -u origin main
   ```
3. En GitHub, ve a **Settings → Pages**
4. En "Source" selecciona `main` branch y carpeta `/ (root)`
5. Tu sitio estará disponible en `https://TU_USUARIO.github.io/qa-design-lab/`

## 📚 Temas cubiertos

1. **Relaciones OO** — Dependencia, asociación, agregación, composición, herencia
2. **Code Smells** — Opacidad, rigidez, fragilidad, viscosidad, etc.
3. **Principios SOLID** — SRP, OCP, LSP, ISP, DIP
4. **Axiomas de Diseño** — Cohesión, acoplamiento, KISS, YAGNI, DRY, Ley de Demeter
5. **Patrones Creacionales** — Factory, Builder, Singleton
6. **Patrones Estructurales** — Adapter, Decorator, Bridge, Facade, DTO
7. **Patrones de Comportamiento** — Observer, Strategy
8. **MVC** — Modelo, Vista, Controlador, Integración
9. **Refactoring** — Catálogo y proceso
10. **Métricas** — Complejidad Ciclomática, Índice de Mantenibilidad
11. **STUPID** — Anti-patrones a evitar
12. **Principios de Paquetes** — REP, CRP, CCP, ADP, SDP, SAP

## 🎯 Para quién es esto

- Estudiantes de Ingeniería en Computación / Diseño de Software II
- QA Engineers que quieren entender el código que prueban
- Cualquier desarrollador que quiera repasar fundamentos antes de una entrevista

## 🛠 Tecnologías

- HTML, CSS, JavaScript vanilla (sin frameworks)
- Google Fonts: Fraunces, JetBrains Mono, Inter Tight
- Sin dependencias externas — solo abrir y usar

## 📝 Atajos de teclado

En modo flashcards:
- `Espacio` — Voltear tarjeta
- `→` — Siguiente
- `←` — Anterior

## 📄 Licencia

Material educativo de uso libre. Las definiciones se basan en literatura clásica de diseño de software (Gamma et al., Fowler, Martin, etc.) y apuntes del curso Diseño II.

---

Hecho con ☕ para QA Engineers que quieren llevar sus code reviews al siguiente nivel.
