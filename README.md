# 🌸 Código Rosa - Portafolio React (Unidad 3)

## 📋 Descripción del Proyecto

**Código Rosa React** es la evolución de nuestro sitio web original, ahora construido como una aplicación web moderna utilizando React, Tailwind CSS y tecnologías de vanguardia. Este proyecto representa la migración completa de nuestro portafolio estático a una aplicación dinámica e interactiva.

> **⚠️ Proyecto Educativo**: Este es un proyecto desarrollado para la Unidad 3 del programa, enfocado en tecnologías modernas de desarrollo frontend. Todos los datos, proyectos y testimonios son simulados con fines educativos.

## 🎯 Objetivos Académicos Cumplidos

### Conceptos de React Implementados:
- ✅ **Componentes base y props**: Layout, ProjectCard, SkillCard, TeamMemberCard
- ✅ **useState y eventos**: Gestión de estado en formularios y filtros
- ✅ **useEffect y simulación de carga**: Loading states y fetch de datos simulado
- ✅ **React Router**: Navegación entre páginas con enrutamiento
- ✅ **Render dinámico con .map()**: Lista de proyectos, habilidades y testimonios
- ✅ **Formulario controlado + validación**: Formulario de contacto completo
- ✅ **Render condicional y optimización**: Loading states y manejo de errores

### Tecnologías Utilizadas:
- **React 18** - Framework principal para UI
- **React Router DOM** - Navegación y enrutamiento
- **Tailwind CSS** - Framework de estilos utility-first
- **Vite** - Build tool rápido y moderno
- **JavaScript ES6+** - Sintaxis moderna y funcional
- **JSON** - Simulación de base de datos local

## 🚀 Instrucciones de Instalación y Uso

### Prerrequisitos:
- Node.js (versión 16 o superior)
- npm o yarn

### Instalación:
```bash
# Instalar dependencias
npm install

# Iniciar servidor de desarrollo
npm run dev

# El proyecto estará disponible en http://localhost:5173
```

### Comandos Disponibles:
```bash
npm run dev          # Servidor de desarrollo
npm run build        # Build de producción
npm run preview      # Preview del build
```

## 🏗️ Arquitectura del Proyecto

```
codigo-rosa-react/
├── src/
│   ├── components/
│   │   └── Layout.jsx              # Layout principal con header/footer
│   ├── pages/
│   │   ├── Home.jsx                # Página de inicio con stats dinámicas
│   │   ├── Portfolio.jsx           # Galería de proyectos con filtros
│   │   ├── Skills.jsx              # Habilidades del equipo
│   │   ├── Team.jsx                # Información del equipo y testimonios
│   │   └── Contact.jsx             # Formulario controlado con validación
│   ├── data/
│   │   ├── projects.json           # 6 proyectos simulados del portafolio
│   │   ├── skills.json             # 5 categorías de habilidades técnicas
│   │   └── team.json               # 4 miembros del equipo + testimonios
│   └── App.jsx                     # Componente principal con Router
```

## 🎨 Sistema de Diseño

### Paleta de Colores Personalizada:
- **rosa-vibrante**: `#ff6b9d` - Color principal del brand
- **rosa-suave**: `#ffd3e1` - Acentos y fondos suaves
- **violeta-profundo**: `#6c5ce7` - Color secundario
- **azul-tech**: `#2d3748` - Texto principal
- **gris-moderno**: `#4a5568` - Texto secundario

### Componentes CSS Personalizados:
- `.btn-primary` - Botón principal con gradiente
- `.btn-secondary` - Botón secundario con border
- `.card` - Tarjeta base con hover effects
- `.gradient-bg` - Fondo con gradiente del brand

## 🚀 Funcionalidades Implementadas

### 🏠 **Página de Inicio (Home)**
- Hero section con call-to-actions
- Estadísticas dinámicas cargadas con useEffect
- Loading state simulado
- Sección de valores con iconografía

### 📁 **Portafolio de Proyectos**
- **6 proyectos simulados** con datos completos
- **Filtros por categoría** con estado dinámico
- **ProjectCard reutilizable** con hover effects
- **Render dinámico** usando .map()

### 🛠️ **Habilidades Técnicas**
- **5 categorías** de habilidades organizadas
- **Barras de progreso animadas** con niveles porcentuales
- **SkillCard reutilizable** con iconografía

### 👥 **Equipo (Nosotras)**
- **4 miembros del equipo** con perfiles completos
- **6 testimonios de clientes** con ratings
- **TeamMemberCard reutilizable**

### 📞 **Contacto**
- **Formulario controlado completo** con useState
- **Validación en tiempo real** de todos los campos
- **Estados de carga** y confirmación de envío
- **Manejo de errores** con feedback visual

## 🤖 Uso de IA en el Proyecto

### Generación de Contenido:
- **Datos de proyectos**: Descripciones técnicas realistas
- **Biografías del equipo**: Perfiles profesionales detallados
- **Testimonios**: Reviews auténticos de clientes ficticios
- **Copy del sitio**: Textos optimizados para conversión

## 📱 Características Responsive

- **Mobile First**: Diseño optimizado desde 320px
- **Breakpoints Tailwind**: sm, md, lg, xl
- **Componentes adaptativos**: Grid responsive
- **Navegación móvil**: Menú hamburguesa funcional

## 📈 Conceptos de React Dominados

### Estados y Hooks:
1. **useState**: Gestión de estado local en formularios y filtros
2. **useEffect**: Simulación de carga de datos y efectos
3. **Props**: Comunicación entre componentes padre-hijo
4. **Render condicional**: Loading states y manejo de errores

### Componentes y Estructura:
1. **Componentes reutilizables**: Cards, layouts, formularios
2. **React Router**: Navegación entre páginas
3. **Formularios controlados**: Validación y manejo de eventos
4. **Render dinámico**: Listas con .map() y keys únicas

## 📄 Licencia

© 2025 Código Rosa - Proyecto Educativo

---

**🌸 "Construyendo el futuro con React y creatividad"**

> Proyecto desarrollado como parte del programa de ChicasTEC, demostrando competencias en React, Tailwind CSS, y desarrollo frontend moderno.
