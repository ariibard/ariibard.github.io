# Cambios en el portfolio

## Errores que rompían algo
- cursos/: las carpetas 2025-webscrapping y 2026-cv-positron tenían el contenido cruzado. Las intercambié. "Armá tu CV en Positron" usaba la imagen del taller de webscraping, así que le saqué la imagen hasta que tengas una propia.
- curses/: faltaban las versiones en inglés de esos dos talleres. Las agregué.
- proyectos.qmd y projects.qmd: los links a R en Buenos Aires y a Dicen los medios no llevaban https:// y quedaban rotos. Además unifiqué Dicen los medios en dicenlosmedios.com.ar.
- projects.qmd: faltaba un espacio en `aria-label="About".center`, y por eso los botones no se centraban.
- curses.qmd: sobraba una línea `---` que se mostraba como una raya.
- Links viejos al NIS (nucleodeinnovacion.com) cambiados a nucleodeinnovacionsocial.com.ar.
- curses/2023-rparacientistassociales: el link al repositorio se había perdido en la traducción.

## Textos actualizados
- about_es y about: la Maestría figura con la tesis entregada, y el puesto como analista de datos sr.
- about (inglés): ahora muestra también los cursos y talleres, igual que la versión en español.
- Menú: "Sobre mi" → "Sobre mí". Título: "Cursos, talleres y charlas".
- Páginas en inglés con partes en español (R/Medicine, R en Red, R para cientistas sociales) traducidas.

## Tipeo y tildes
- "Hola, Soy Ari!" → "¡Hola, soy Ari!", "A a lo largo", "Podes", "qué tuvo", "Innovaciòn", "Analisis", "Simultaneas", "cuanto", "de el Ateneo", "Hallazgos Y", "Tecnicas de Webscrapping", una cursiva cortada y comillas sueltas en la ponencia SAAP 2021.
- Jornadas de Sociología UBA 2023: le saqué el "SAAP" al título porque no correspondía.
- _variables.yml: borré dos variables que habían quedado de la plantilla (zenn-url, years).

## Para revisar (no lo toqué)
- CLAD 2021: el título dice "VI Congreso" y el CV "XVI". Verificá el número (creo que fue el XXVI).
- Fechas distintas entre español e inglés: Fecundidad masculina (2025-11-13 / 2026-03-05) y Mastering Shiny cap. 8 (2025-05-14 / 2025-04-07).
- Jornadas de Sociología 2023: el título habla de abril 2022 a abril 2023, pero el resumen dice enero a junio de 2023.
- cv.qmd: los botones apuntan a tus CVs viejos (Canva y cv-en.pdf). Conviene actualizarlos.
- La carpeta .quarto/ está subida al repo aunque figura en .gitignore. Se puede borrar con `git rm -r --cached .quarto`.
- Email de R en Buenos Aires en proyectos: renbairesl@gmail.com. Fijate que no sea un error de tipeo.

# Renovación visual (segunda tanda)
- Color principal verde petróleo (#0F6E6E), el mismo del CV, en links, botones, títulos y categorías. Se cambia desde `$color-main` en styles.scss.
- Inicio: presentación nueva con las mismas palabras del CV y tres tarjetas (Datos de salud, Minería de texto, Docencia) que llevan a cada sección filtrada.
- Selector de idioma chico "ES · EN" en lugar de los botones grandes, en todas las páginas.
- Sitio en español con `lang: es` (fechas y "Todas" en español). Las páginas en inglés quedan con `lang: en`.
- Categorías unificadas. Cursos: Taller, Charla, Curso + tema (R, Shiny, Quarto, NLP, Salud, Comunidad). Publicaciones: Academia, Salud, Datos sensibles, NLP, Transparencia, Políticas públicas, Demografía.
- Los trabajos de la maestría (Google Play, intención de voto, cobertura de salud) pasaron de Publicaciones a una sección nueva en Proyectos: carpetas `maestria/` y `master/`.
