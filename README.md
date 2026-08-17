# LivePlan

**LivePlan** es una aplicación web para la construcción y evaluación de planes de negocio financieros. Permite a un usuario capturar los supuestos de un proyecto (inversión, financiamiento, ventas, costos, gastos) y obtener de forma automática los estados financieros proyectados, indicadores de evaluación y visualizaciones interactivas, listos para exportar en PDF.

Desarrollado con **Angular 20** y **Firebase**, aplicando arquitectura modular, gestión de estado reactivo y buenas prácticas de tipado con TypeScript.

## ✨ Funcionalidades

El flujo de la aplicación cubre el ciclo completo de un plan de negocio:

| Módulo | Descripción |
|---|---|
| **Login / Autenticación** | Acceso protegido mediante Firebase Authentication |
| **Datos iniciales** | Captura de supuestos generales, productos, macros y variables de sensibilidad del proyecto |
| **Inversión** | Registro de inversión inicial por tipo (activos fijos, diferidos, capital de trabajo) |
| **Préstamo** | Cálculo de tabla de amortización y composición del financiamiento |
| **Materias primas / Costos de ventas / Costos unitarios** | Proyección de costos por producto a nivel mensual y anual |
| **Presupuesto de ventas** | Estimación de ventas mensuales y anuales por producto |
| **Gastos de operación** | Registro y proyección de gastos operativos mensuales |
| **Depreciaciones** | Cálculo automático de depreciación anual por tipo de activo |
| **Estados financieros** | Generación de Estado de Resultados, Balance General y Flujo de Efectivo proyectados |
| **Evaluación financiera** | Cálculo de indicadores de evaluación del proyecto (flujo de efectivo nominal, valor de rescate, valor actual de flujos futuros) |
| **Gráficas** | Dashboards interactivos (utilidad bruta/operativa/neta, activo/pasivo/capital, ingresos/egresos/flujo de caja) con vista de pantalla completa |
| **Exportación a PDF** | Generación de reportes descargables de tablas y secciones del plan |
| **Acerca de** | Información del proyecto |

## 🛠️ Stack técnico

- **Framework:** Angular 20 (arquitectura modular con NgModules)
- **Lenguaje:** TypeScript
- **Estilos:** Tailwind CSS 4 + PostCSS
- **Componentes UI:** Angular CDK
- **Gestión de estado:** RxJS (`BehaviorSubject` / `Observable`) mediante un servicio de estado compartido (`DatosStateService`)
- **Backend as a Service:** Firebase — Authentication, Firestore (base de datos) y Storage (archivos)
- **Gráficas:** Chart.js
- **Generación de PDF:** jsPDF + html2canvas
- **Enrutamiento:** Angular Router con `AuthGuard` para proteger rutas privadas
- **Testing:** Karma + Jasmine
- **Hosting:** Firebase Hosting

## 🏗️ Arquitectura

```
src/app/
├── auxiliaries/         # Componentes de soporte: sidebar, header, tablas y secciones PDF,
│                         # políticas, nueva planificación
├── components/          # Módulos funcionales del plan de negocio (17 componentes):
│                         # login, home, datos-iniciales, inversión, préstamo, materias
│                         # primas, costos, presupuesto de ventas, gastos de operación,
│                         # depreciaciones, estados financieros, evaluación, gráficas, etc.
├── core/
│   ├── guard/           # AuthGuard — protección de rutas según estado de autenticación
│   └── services/        # DatosStateService (estado reactivo), FirebaseService,
│                         # InversionService, LoginService
├── interfaces/          # Contratos TypeScript para cada entidad del dominio financiero
│                         # (17 interfaces: Producto, Supuestos, Macros, Costos, etc.)
└── app-routing-module.ts
```

### Decisiones de diseño

- **Estado compartido reactivo:** en lugar de pasar datos por inputs/outputs entre componentes anidados, `DatosStateService` centraliza los datos del plan de negocio en múltiples `BehaviorSubject` y expone `Observable`s a los que cada módulo se suscribe. Esto mantiene sincronizados los cálculos entre secciones (por ejemplo, cambios en supuestos iniciales se reflejan automáticamente en costos y estados financieros).
- **Rutas parametrizadas por plan:** cada módulo (`/inversion/:id`, `/prestamo/:id`, `/estados-financieros/:id`, …) recibe el ID del plan de negocio activo, permitiendo que un usuario gestione múltiples planes de forma independiente.
- **Tipado fuerte del dominio:** cada entidad financiera (inversión, depreciación, presupuesto de ventas, flujo de efectivo, etc.) tiene su propia interfaz TypeScript, reduciendo errores en cálculos que involucran múltiples módulos.
- **Separación de responsabilidades:** componentes de features en `components/`, componentes de soporte reutilizables en `auxiliaries/`, y lógica de acceso a datos/autenticación aislada en `core/services`.

## 🚀 Desarrollo local

### Requisitos previos

- Node.js y npm (o pnpm)
- Angular CLI 20
- Un proyecto de Firebase (Authentication + Firestore + Storage habilitados)

### Instalación

```bash
git clone https://github.com/SantiagoEspinoza007/LivePlan.git
cd LivePlan
npm install
```

### Variables de entorno

Copia `.env.example` y completa con las credenciales de tu proyecto de Firebase:

```bash
cp .env.example .env
```

```
FIREBASE_API_KEY=
FIREBASE_AUTH_DOMAIN=
FIREBASE_PROJECT_ID=
FIREBASE_STORAGE_BUCKET=
FIREBASE_MESSAGING_SENDER_ID=
FIREBASE_APP_ID=
BACKEND_URL=
```

### Servidor de desarrollo

```bash
ng serve
```

Abre `http://localhost:4200/` — la aplicación recarga automáticamente al modificar el código fuente.

### Build de producción

```bash
ng build
```

Los artefactos de build se generan en `dist/LiveplanApp/browser`, listos para desplegar en Firebase Hosting:

```bash
firebase deploy
```

### Tests

```bash
ng test
```

## 📌 Estado del proyecto

Proyecto desarrollado como herramienta de simulación financiera para planes de negocio. Actualmente en evolución activa.

## 👤 Autor

**Santiago Espinoza**
[Portafolio](https://github.com/SantiagoEspinoza007) · esantiagoespinoza08@gmail.com
