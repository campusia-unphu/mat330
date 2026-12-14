# MAT-330

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25211093.svg)](https://doi.org/10.5281/zenodo.25211093)

Tutor de IA estructurado para **Estadística para Ingenieros (MAT-330)**, Ingeniería Civil, Universidad Nacional Pedro Henríquez Ureña (UNPHU). Aplicación web de un solo fichero: no necesita servidor ni instalación.

**Usar la app:** https://campusia-unphu.github.io/mat330/

**Idiomas:** español (por defecto), inglés y portugués. Se cambian con el selector de la barra superior o añadiendo `?lang=en` / `?lang=pt` a la URL.

## Qué hace

- **Problemas con solución calculada por código.** Hay 21 tipos de problema de ingeniería civil, que cubren las 8 unidades del Programa más un repaso de Cálculo I (el prerrequisito MAT-170). Cada intento usa datos nuevos, y el código calcula la solución exacta. La IA nunca calcula.
- **Andamiaje paso a paso.** La plataforma presenta un apartado cada vez y corrige al momento. Acepta coma o punto decimal, fracciones y porcentajes.
- **Diagnóstico de errores típicos.** El código recalcula el problema con el error más probable y, si tu respuesta coincide, te explica qué ha fallado. Por ejemplo: dividir entre *n* en vez de *n − 1*, olvidar *C(n, k)*, no normalizar en Bayes, usar σ en lugar de σ/√n, o dar un porcentaje cuando se pide una probabilidad.
- **Ayudas.**
  - Dos pistas escritas de antemano por apartado; funcionan sin clave.
  - «Ver solución», que se activa tras dos intentos o dos pistas.
  - Ejemplo resuelto con retirada gradual: la primera vez que ves un tipo de problema, el primer apartado llega resuelto.
- **Tutor conversacional.** Funciona con tu propia clave de IA y sigue el diseño de Kestin et al. (2025):
  - Aprendizaje activo y carga cognitiva controlada.
  - Mentalidad de crecimiento.
  - Una solución de referencia exacta, que el tutor recibe y tiene prohibido revelar.
  - Un filtro por código que borra cualquier frase con un resultado del apartado actual o de los siguientes, y avisa de que lo ha hecho.
- **Ruta adaptativa explicable.** Un modelo tipo Elo estima tu dominio por unidad y por REA. Las reglas aplican repaso espaciado (3 días o más sin practicar una unidad), avance al llegar al 80 % y práctica intercalada cuando lo dominas todo. Siempre se ve el motivo de la recomendación.
- **Fórmulas en LaTeX.** Enunciados, pistas, pasos, diagnósticos, ideas clave, ayuda y respuestas del tutor muestran las fórmulas compuestas con KaTeX, incrustado en el propio HTML (funciona sin conexión).
- **Progreso.** Dominio por REA (con el texto literal del Programa), historial, Word para el portafolio y CSV.

## Cómo se usa la IA

El tutor usa tu propia clave de OpenAI, Google Gemini o Anthropic Claude, que se guarda solo en el navegador. Todo lo demás funciona **sin clave y sin conexión**: problemas, corrección, pistas, ruta y progreso.

## Privacidad

- **Qué se queda en el navegador.** El progreso se guarda en IndexedDB y nada sale de tu ordenador.
- **Qué se envía al tutor.** Solo cuando preguntas sale hacia tu proveedor el problema, tus intentos y tu pregunta, con los datos personales enmascarados.
- **Aviso previo.** Antes del primer envío ves una muestra de lo que sale. En esa muestra la solución de referencia aparece oculta, para no destriparte el problema.

## Fundamentos

- Kestin, G., Miller, K., Klales, A., Milbourne, T. y Ponti, G. (2025). AI tutoring outperforms in-class active learning: an RCT introducing a novel research-based design in an authentic educational setting. *Scientific Reports*, 15, 17458. https://doi.org/10.1038/s41598-025-97652-6
- Dunlosky, J., Rawson, K. A., Marsh, E. J., Nathan, M. J. y Willingham, D. T. (2013). Improving students’ learning with effective learning techniques. *Psychological Science in the Public Interest*, 14(1), 4-58. https://doi.org/10.1177/1529100612453266. Sirve de respaldo a la práctica de recuperación y a la práctica espaciada.

## Calidad comprobada

Las pruebas están en `tests/`:

- **`nucleo_test.js`** genera 300 variantes por plantilla y comprueba que:
  - cada problema se reproduce igual con la misma semilla;
  - la app acepta su propia solución;
  - detecta los errores típicos;
  - el modelo de dominio y el filtro de fugas se comportan como se espera.
- **`oraculo_scipy.py`** contrasta 2160 soluciones con scipy/numpy, un cálculo independiente. Coinciden todas.
- **`latex_test.js`** compila con KaTeX todas las fórmulas que genera la app (66 018 en 60 variantes por plantilla y tres idiomas): ninguna da error.
- **`smoke_test.py`** (Playwright) recorre el flujo completo con una IA simulada que intenta chivar el resultado. Además comprueba:
  - las traducciones de los tres idiomas;
  - el uso sin red;
  - la política de seguridad del contenido (CSP);
  - las descargas;
  - el desplegable de modelos de los tres proveedores;
  - que no haya desbordes en el móvil;
  - que las 21 plantillas se pintan con LaTeX sin errores ni signos $ sueltos en los tres idiomas.
- **`a11y_test.py`** comprueba tres cosas:
  - axe-core no encuentra infracciones WCAG 2.2 A/AA en ninguna pantalla ni idioma;
  - todo se puede responder solo con el teclado;
  - con la CPU ralentizada ×4, la primera pantalla aparece en menos de 3 s.

## Límites

- **No evalúa.** Es una herramienta de práctica: el dominio es una estimación del modelo, no una calificación.
- **No está validada en MAT-330.** No se ha medido su efecto con estudiantes de esta asignatura. Los resultados de Kestin et al. proceden de un curso de física de Harvard, con dos lecciones de primera exposición.
- **La IA puede equivocarse al explicar.** La referencia es la solución del código, y la última palabra la tiene el docente. El filtro de fugas trabaja sobre números y opciones; una pista verbal muy explícita podría acercarse demasiado a la respuesta.
- **Cuartiles.** La app pide el método (n + 1)·p y acepta también el de Excel (CUARTIL.INC), avisando de la diferencia.
- **No contiene** el kit de investigación (pretest/postest, encuesta, exportación anónima) ni un panel para el profesorado.

## Adoptarla en otra asignatura

El currículo es un fichero de datos, `src/curriculum.js`: REA literales, unidades e ideas clave. Las plantillas de problemas están en `src/nucleo.js`. Para adaptarla a otra asignatura hay que cambiar esos ficheros, añadir sus traducciones en `src/i18n.js` y ejecutar `python3 build.py`.

## Autoría

- Jaime Vladimir González De La Cruz (Universidad Nacional Pedro Henríquez Ureña, UNPHU). ORCID [0009-0004-3458-9578](https://orcid.org/0009-0004-3458-9578). Guía Docente 2026-03 y contenido docente de la asignatura.
- Fernando Borrás Rocher (Universidad Miguel Hernández de Elche). ORCID [0000-0002-5519-4573](https://orcid.org/0000-0002-5519-4573). Diseño y desarrollo de la aplicación.

Basada en la Guía Docente y en el Programa de MAT-330 (Departamento de Matemáticas, UNPHU) y en el diseño del tutor de Kestin et al. (2025).

## Cómo citar

González De La Cruz, J. V. y Borrás Rocher, F. (2026). *MAT-330: tutor de IA estructurado de Estadística para Ingenieros* (v1.0.0) [Software]. Zenodo. https://doi.org/10.5281/zenodo.25211093

## Licencia

MIT. Véase [LICENSE](LICENSE). Incluye KaTeX 0.16.47 (MIT, © Khan Academy y colaboradores, https://katex.org) para componer las fórmulas.
