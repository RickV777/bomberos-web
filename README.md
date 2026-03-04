# Sistema Web - Benemérito Cuerpo de Bomberos de Isidro Ayora

Sistema de gestión integral para el Cuerpo de Bomberos con landing page público y panel administrativo completo.

## 🚀 Características

- **Landing Page Completo**: Hero, servicios, galería, personal, transparencia
- **Panel Administrativo**: Gestión completa con roles y permisos (RBAC)
- **Autenticación**: Sistema de login con roles diferenciados
- **Módulos**: Personal, Inventario, Presupuesto, Galería, Rendición de Cuentas
- **Responsive**: Diseño adaptable para todos los dispositivos
- **Persistencia**: LocalStorage con TTL y gestión por módulos

## 🛠️ Stack Tecnológico

- **Frontend**: React 18 + TypeScript + Vite
- **Estilos**: TailwindCSS con sistema de diseño corporativo
- **Estado**: Zustand para gestión de estado
- **Ruteo**: React Router DOM
- **Iconos**: Lucide React
- **Formularios**: React Hook Form + Zod
- **UI**: Shadcn/ui personalizado

## 📦 Instalación

```bash
# Clonar el repositorio
git clone [tu-repo]
cd bomberos-isidro

# Instalar dependencias
npm install

# Iniciar desarrollo
npm run dev
```

## 👥 Usuarios de Prueba

| Email | Contraseña | Rol |
|-------|------------|-----|
| primer.jefe@bomberos-isidro.gob.ec | admin123 | Super Admin |
| tesorera@bomberos-isidro.gob.ec | tesoreria123 | Tesorería |
| talento.humano@bomberos-isidro.gob.ec | rrhh123 | Talento Humano |
| guardalmacen@bomberos-isidro.gob.ec | bodega123 | Bodega |
| segundo.jefe@bomberos-isidro.gob.ec | operativo123 | Admin Operativo |
| inspector@bomberos-isidro.gob.ec | inspector123 | Inspector |

## 🗂️ Estructura del Proyecto

```
src/
├── components/          # Componentes reutilizables
│   ├── auth/           # Autenticación
│   ├── layout/         # Layout y navegación
│   ├── sections/       # Secciones del landing
│   └── ui/             # Componentes base (shadcn)
├── lib/                # Utilidades
│   ├── StorageService.ts  # Gestión localStorage
│   └── rbac.ts         # Control de roles y permisos
├── pages/              # Páginas principales
├── seed/               # Datos iniciales
├── store/              # Estados globales (Zustand)
└── types/              # Tipos TypeScript
```

## 🔐 Sistema de Roles

- **SUPERADMIN**: Acceso completo al sistema
- **ADMIN_OPERATIVO**: Personal, galería, eventos, servicios
- **TALENTO_HUMANO**: Gestión de personal
- **TESORERIA**: Presupuesto y rendición de cuentas
- **BODEGA**: Inventario y materiales
- **INSPECTOR**: Reportes y servicios de prevención

## 💾 Gestión de Datos

### Cargar Datos Seed
Los datos se cargan automáticamente en el primer acceso. Para resetear:

```javascript
// En la consola del navegador
import { StorageService } from './src/lib/StorageService';

// Limpiar todo
StorageService.clearAll();

// Limpiar módulo específico
StorageService.clearModule('personal');
StorageService.clearModule('inventario');
```

### Exportar Datos
```javascript
// Exportar inventario a CSV
const inventarioStore = useInventarioStore.getState();
const csvData = inventarioStore.exportToCSV();
console.log(csvData);
```

## 🎨 Sistema de Diseño

Colores corporativos definidos en `src/index.css`:
- **Primario**: #B71C1C (Rojo bomberos)
- **Primario Claro**: #E53935 (Hover)
- **Primario Oscuro**: #7F0000 (Headers)

## 🚀 Deployment

```bash
# Build de producción
npm run build

# Preview del build
npm run preview
```

## 📧 Contacto

**Benemérito Cuerpo de Bomberos de Isidro Ayora**
- 📍 Av. Principal y Calle Secundaria, Isidro Ayora
- 📞 +593 4 XXX-XXXX
- ✉️ info@bomberos-isidro.gob.ec
- 🚨 **Emergencias: 911**

---

© 2024 Benemérito Cuerpo de Bomberos de Isidro Ayora. Todos los derechos reservados.