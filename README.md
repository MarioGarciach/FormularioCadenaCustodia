# Laboratorio Forense Digital - Preservación de Escena y Cadena de Custodia

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Licencia MIT](https://img.shields.io/badge/Licencia-MIT-green?style=for-the-badge)

> Aplicación web para la gestión forense de evidencias digitales, cumpliendo estándares **RFC 3227** e **ISO 27037**. Diseñada para documentar la preservación de la escena digital y mantener la cadena de custodia de evidencias electrónicas.

## 📋 Tabla de Contenidos
- [Características Principales](#-características-principales)
- [Tecnologías Utilizadas](#-tecnologías-utilizadas)
- [Estructura de la Aplicación](#-estructura-de-la-aplicación)
- [Guía de Uso](#-guía-de-uso)
- [Estándares Forenses Implementados](#-estándares-forenses-implementados)
- [Instalación y Ejecución](#-instalación-y-ejecución)
- [Personalización](#-personalización)
- [Contribuciones](#-contribuciones)
- [Licencia](#-licencia)

## ✨ Características Principales

### 🔍 Preservación de Escena Digital
- Registro cronológico de acciones forenses
- Documentación de herramientas utilizadas
- Seguimiento de técnicos responsables
- Validación de principios de volatilidad (RFC 3227)

### 🔐 Cadena de Custodia
- Gestión múltiple de evidencias
- Control de integridad mediante hashes SHA-256
- Registro detallado de traspasos de custodia
- Medidas de protección física (bolsas antiestáticas, precintos)

### 🎨 Interfaz Moderna
- **Tema oscuro/claro** con detección de preferencias del sistema
- Diseño responsive y optimizado para impresión
- Notificaciones toast interactivas
- Animaciones suaves y efectos visuales

### 💾 Persistencia Local
- Almacenamiento en `localStorage`
- Exportación de datos a formato JSON
- Persistencia entre sesiones de navegador

## 🛠️ Tecnologías Utilizadas

- **HTML5** - Estructura semántica
- **CSS3** - Variables CSS, Flexbox, Grid, animaciones
- **JavaScript (ES6+)** - Lógica de negocio, manipulación del DOM
- **Google Fonts** - Tipografías Inter y Outfit
- **LocalStorage API** - Persistencia de datos
- **Iconos SVG** - Interfaz visual intuitiva

## 📁 Estructura de la Aplicación

```
📦 Laboratorio Forense Digital
├── 🎯 Sección de Preservación
│   ├── Formulario de registro de acciones
│   ├── Listado de acciones realizadas
│   └── Buenas prácticas forenses
│
├── 🔒 Sección de Cadena de Custodia
│   ├── Gestor de evidencias
│   ├── Validación de hashes
│   ├── Registro de traspasos
│   └── Medidas de protección
│
└── ⚙️ Utilidades
    ├── Cambio de tema
    ├── Exportación JSON
    ├── Impresión de informes
    └── Gestión de datos locales
```

## 📖 Guía de Uso

### 1. **Preservación de Escena Digital**
1. Complete la fecha y hora de la acción
2. Describa la acción realizada y la herramienta utilizada
3. Identifique al técnico responsable
4. Añada observaciones si es necesario
5. Haga clic en "Registrar Acción"

### 2. **Gestión de Evidencias**
1. Complete los datos de la evidencia (ID único, ubicación, descripción)
2. Seleccione las medidas de protección aplicadas
3. Ingrese los hashes SHA-256 para verificación de integridad
4. Guarde la evidencia

### 3. **Registro de Traspasos**
1. Seleccione la evidencia en la lista
2. Complete fecha, hora y motivo del traspaso
3. Identifique quién entrega y quién recibe
4. Añada firma o ID electrónico
5. Guarde el traspaso

### 4. **Funcionalidades Adicionales**
- 🌓 **Cambio de tema**: Haga clic en el ícono de luna/sol
- 📤 **Exportar datos**: Botón de exportación a JSON
- 🖨️ **Imprimir informes**: Use el botón de impresión o imprima secciones específicas
- 🗑️ **Borrar datos**: Opción en el footer para reiniciar la aplicación

## 📜 Estándares Forenses Implementados

### **RFC 3227 - Directrices para la Recopilación de Evidencias**
- Orden de volatilidad en la recolección
- Documentación de acciones y herramientas
- Preservación de la integridad de la evidencia

### **ISO/IEC 27037 - Directrices para la Identificación, Recopilación, Adquisición y Preservación de Evidencias Digitales**
- Cadena de custodia documentada
- Manejo de evidencias digitales
- Verificación de integridad mediante hashes

## 🚀 Instalación y Ejecución

### Opción 1: Uso directo
1. Descargue el archivo `index.html`
2. Ábralo en cualquier navegador web moderno
3. ¡Comience a documentar!

### Opción 2: Clonar repositorio
```bash
git clone https://github.com/tuusuario/laboratorio-forense-digital.git
cd laboratorio-forense-digital
# Abra index.html en su navegador
```

### Opción 3: Servidor local (recomendado)
```bash
# Usando Python
python -m http.server 8000

# Usando Node.js con live-server
npx live-server

# Luego acceda a http://localhost:8000
```

## 🎨 Personalización

### Variables CSS
```css
:root {
    --primary: #4f46e5;      /* Color principal */
    --secondary: #0ea5e9;     /* Color secundario */
    --bg-body: #f1f5f9;       /* Fondo en modo claro */
    --text-main: #0f172a;      /* Texto principal */
}
```

### Configuración de Almacenamiento
```javascript
const STORAGE_PRESERV = 'forensic_preserv_log';    // Registro de acciones
const STORAGE_CUSTODY = 'forensic_custody_v2';     // Evidencias
```

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Por favor:

1. Fork el proyecto
2. Cree una rama para su feature (`git checkout -b feature/AmazingFeature`)
3. Commit sus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abra un Pull Request

## 📄 Licencia

Distribuido bajo la Licencia MIT. Ver `LICENSE` para más información.

---
