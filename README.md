# QA Automation 2026 - Cypress

Repositorio destinado a prácticas, ejercicios y automatizaciones desarrolladas con Cypress en el marco de la iniciativa **XAcademy QA Automation 2026** de la Technology with Purpose Foundation by Santex.

## Objetivo

Este proyecto tiene como finalidad centralizar distintos ejemplos, pruebas automatizadas y experimentos relacionados con QA Automation utilizando Cypress, aplicando buenas prácticas de testing end-to-end (E2E), testing funcional y automatización web.

## Tecnologías utilizadas

- Cypress
- JavaScript / TypeScript
- Node.js
- npm

## Contenido del repositorio

El repositorio puede incluir:

- Tests E2E
- Casos de prueba automatizados
- Fixtures
- Custom commands
- Page Objects
- Manejo de intercepts y mocks
- Validaciones UI
- Automatización de flujos web
- Prácticas de QA Automation

## Instalación

Clonar el repositorio:

```bash
git clone <URL_DEL_REPOSITORIO>
````

Ingresar al proyecto:

```bash
cd <NOMBRE_DEL_PROYECTO>
```

Instalar dependencias:

```bash
npm install
```

## Ejecutar Cypress

```bash
npx cypress open
```

## Estructura esperada

```text
cypress/
├── e2e/
├── fixtures/
├── support/
├── screenshots/
└── videos/
```

## Buenas prácticas

* Mantener tests independientes entre sí.
* Evitar datos hardcodeados innecesarios.
* Utilizar selectores estables (`data-testid` cuando sea posible).
* Reutilizar lógica mediante custom commands o Page Objects.
* Mantener nombres descriptivos para suites y casos de prueba.
