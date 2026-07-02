# Framework de Automatización de Pruebas

Este proyecto implementa un framework de automatización de pruebas desarrollado en **Python**, diseñado para facilitar la ejecución, el mantenimiento y la escalabilidad de las pruebas funcionales. La solución está basada en el patrón de diseño **Page Object Model (POM)**, promoviendo un código modular, reutilizable y de fácil mantenimiento.

El framework contempla la automatización de pruebas para **interfaces de usuario (UI)** y **servicios API**, incorporando generación automática de **reportes HTML**, captura de evidencias ante fallos y una estructura organizada que favorece la integración con procesos de desarrollo y entrega continua (CI/CD).

##  Tecnologías Utilizadas

* **Lenguaje:** Python 
* **Framework de Testing:** Pytest 
* **Automatización UI:** Selenium WebDriver 
* **Reportes:** Pytest-HTML
* **Pruebas de API & Simulación:** Requests & Responses 

##  Estructura del Proyecto

```text
├── config/             # Configuraciones globales
├── data/               # Fuentes de datos externas
├── pages/              # Clases de Page Object Model (POM)
│   ├── base_page.py        # Métodos genéricos de Selenium
│   ├── login_page.py       # Selectores y flujos del Login
│   └── inventory_page.py   # Selectores y flujos de la Tienda
├── tests/              # Suites de prueba
│   ├── conftest.py         # Configuración del WebDriver y Hooks de captura
│   ├── test_api/           # Pruebas de Backend (GET, POST, DELETE)
│   └── test_ui/            # Pruebas de Frontend (SauceDemo)
├── pytest.ini          # Configuraciones de entorno y rutas de Pytest
└── requirements.txt    # Dependencias del proyecto
