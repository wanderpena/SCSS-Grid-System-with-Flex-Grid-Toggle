### Características principales:

**Variable de control:** Cambia ``$use-css-grid`` entre true (CSS Grid) y false (Flexbox)
Sistema de 12 columnas: Compatible con Bootstrap con breakpoints estándar (xs, sm, md, lg, xl, xxl)
Contenedores responsivos: ``.container`` y ``.container-fluid`` con anchos máximos adaptativos
Clases de columnas: Todas las clases estándar como ``.col-md-6, .col-lg-4, etc.``

### Características específicas:

**CSS Grid:** Clases para grid-area, row-span, posicionamiento específico
**Flexbox:** Clases de offset, order, y alineación flexible


### Utilidades adicionales:

Control de gutters (``.g-0 a .g-5, .no-gutters``)
Clases de alineación apropiadas para cada sistema


**Cómo usarlo:**

Para CSS Grid: ``$use-css-grid: true;``
Para Flexbox: ``$use-css-grid: false;``

El sistema detecta automáticamente qué implementación usar y genera las clases CSS apropiadas. Ambas versiones mantienen la misma sintaxis HTML, facilitando el cambio entre sistemas según tus necesidades de compatibilidad o funcionalidad.
