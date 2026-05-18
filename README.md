# Dashboard Administrativo - Sistema de Gestión

Este proyecto consiste en un prototipo funcional de un panel administrativo avanzado enfocado en la usabilidad, el diseño responsivo moderno y las directrices de accesibilidad web (WCAG).

## 1. Componentes Principales Seleccionados
- **Barra Lateral de Navegación:** Menú semántico colapsable y adaptable según la resolución del dispositivo.
- **Tarjetas de Resumen Dinámicas:** Indicadores clave de rendimiento con animaciones y efectos visuales fluidos al interactuar.
- **Gráfica de Analítica Semanal:** Representación visual interactiva estructurada por medio de CSS Flexbox.
- **Tabla de Datos Avanzada:** Lista de transacciones comerciales adaptada a pantallas móviles de forma responsiva.

## 2. Tecnologías Usadas y Decisiones de Diseño
- **HTML5 Semántico:** Uso estricto de componentes estructurales y roles `ARIA` (`role="navigation"`, `role="main"`, etc.) para máxima compatibilidad con lectores de pantalla.
- **CSS Grid Avanzado:** Estructuración de la maquetación macro mediante `grid-template-areas`, lo que permite modificar la posición del menú lateral (de un eje vertical en escritorio a uno horizontal superior en móviles) de forma limpia.
- **Flexbox Interno:** Aplicado en el header, contenedores de tarjetas y barras de gráficos para permitir alineaciones simétricas y un comportamiento adaptativo fluido.
- **Variables CSS:** Centralización de paletas de colores de alto contraste y tiempos de transiciones para facilitar el mantenimiento técnico.

## 3. Criterios de Accesibilidad
- Soporte total para Navegación por Teclado (`TAB`) mediante estilos personalizados de enfoque gráfico (`:focus`).
- Paleta de color optimizada para alto contraste que cumple con los estándares WCAG AA.
- Textos y etiquetas descriptivas nativas asociadas en cada componente de entrada de datos.
