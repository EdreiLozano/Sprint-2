# 🚗 Clases de Equivalencia y Análisis de Límites - Módulo de Licencias (Urban Routes)

## 📋 Contexto del Proyecto
El proyecto consistió en el análisis y validación técnica de las restricciones lógicas para la nueva funcionalidad **"Agregar licencia de conducir"** dentro de la plataforma de movilidad **Urban Routes**[cite: 1]. El sistema requería una estricta validación de datos para los campos críticos: Nombre, Apellido, Fecha de nacimiento y Número de licencia, asegurando un entorno transaccional seguro y libre de inconsistencias administrativas[cite: 1].

---

## 🛠️ Stack Tecnológico Utilizado
*   **Modelado Lógico:** Mapas Mentales de Funcionalidad y Diagramas de Flujo de Procesos[cite: 1, 2].
*   **Diseño de Cobertura:** Tablas de Clases de Equivalencia y Matrices de Casos de Prueba Complejas[cite: 2].
*   **Gestión Documental:** Documentación técnica estructurada para su posterior automatización[cite: 1].

---

## 🔍 Análisis de QA y Diseño de Pruebas
Se aplicaron técnicas avanzadas de diseño de pruebas de caja negra para maximizar la cobertura del código sin redundancia:

*   **Clases de Equivalencia:** División de los datos de entrada en conjuntos válidos e inválidos (longitud de caracteres, tipos de símbolos, restricciones de edad) para verificar las respuestas automáticas de error del sistema[cite: 1].
*   **Análisis de Valores Límite (BVA):** Identificación exacta de los puntos de quiebre en los campos de texto[cite: 2]. Para el campo de *Nombre*, se analizaron los límites críticos de longitud válida (mínimo de 2 caracteres y máximo de 14 caracteres) y los puntos de fallo (1 y 15 caracteres)[cite: 2].
*   **Mapeo de Zonas Grises y Flujos:** Construcción de modelos visuales para detectar vacíos de especificación en la funcionalidad[cite: 1, 2], tales como comportamientos imprecisos de temporizadores de 30 segundos, falta de indicadores de carga o persistencia de datos al cancelar la acción[cite: 1].

---

## 🗺️ Diagramas y Evidencia del Proyecto
A continuación se detalla la arquitectura lógica diseñada para las pruebas:

### 1. Mapa Mental de Funcionalidad
![Mapa Mental de la Licencia](https://drive.google.com/file/d/13otrtbGavsDGm4mHOF75ijdGsIP673TZ/view?usp=drive_link)

### 2. Tabla de Clases de Equivalencia y Límites
![Tabla de Clases de Equivalencia](https://docs.google.com/spreadsheets/d/1W7yqM_ZdAjIv_uLNsLi3fNKeb5VA9mdP/edit?usp=drive_link&ouid=117758224220009205395&rtpof=true&sd=true)

> [▶️ Ver Flow chart](https://drive.google.com/file/d/19vmcwH4oN77_vfErYJjmBfc-UlIEvhZw/view?usp=drive_link)

---

## 🎯 Conclusiones Principales
*   **Mitigación de Inconsistencias:** Al mapear las "Zonas Grises" (como qué ocurre si el temporizador del servidor termina sin respuesta o si se pierden los datos al cerrar con la "X")[cite: 1], se previnieron múltiples fallas de experiencia de usuario antes de que entraran a la fase de desarrollo activa.
*   **Validación Robusta de Datos:** El riguroso análisis de fronteras en los nombres y números de licencia garantiza que la base de datos almacene exclusivamente registros limpios y validados[cite: 1, 2], reduciendo drásticamente los errores en las fases posteriores de facturación (*billing*) y soporte técnico.
