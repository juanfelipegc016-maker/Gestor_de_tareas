# 📋 KanFlow — Tablero Kanban Personal

Aplicación web de gestión de proyectos con tablero Kanban, construida en HTML/CSS/JavaScript puro. Sin frameworks, sin dependencias — funciona abriendo el archivo directamente en el navegador, con persistencia local automática.

## 🎯 Funcionalidades

| Funcionalidad | Detalle |
|---------------|---------|
| **4 columnas Kanban** | Por Hacer → En Progreso → En Revisión → Completado |
| **Drag & Drop** | Arrastrar tarjetas entre columnas (HTML5 Drag API) |
| **CRUD completo** | Crear, leer, editar y eliminar tareas |
| **Campos por tarea** | Título, descripción, columna, prioridad, etiqueta, fecha límite |
| **Búsqueda en tiempo real** | Filtra por texto en título y descripción |
| **Filtros** | Por prioridad (alta/media/baja) y por etiqueta |
| **Indicadores visuales** | Tarjetas vencidas marcadas en rojo, badges de prioridad con color |
| **Stats bar** | Contadores en tiempo real por columna y total |
| **Exportar JSON** | Descarga el estado completo del tablero |
| **Persistencia** | Los datos se guardan automáticamente en `localStorage` |
| **Teclado** | `Enter` para guardar, `Escape` para cerrar modal |
| **Modo oscuro** | Diseño oscuro profesional como IDE |

## 🚀 Cómo Usar

```bash
git clone https://github.com/tu-usuario/03-kanflow-js.git
cd 03-kanflow-js
# Abrir index.html en cualquier navegador moderno
```

No requiere Node.js, npm, ni servidor web.

## 🗂️ Estructura

```
03-kanflow-js/
├── index.html    → Aplicación completa (HTML + CSS + JS)
└── README.md
```

## 🛠️ Tecnologías y Conceptos Aplicados

**JavaScript (ES6+)**
- Arquitectura MVC simple: estado central (`state`), funciones de CRUD, renderizado
- HTML5 Drag and Drop API (`dragstart`, `dragover`, `dragleave`, `drop`)
- `localStorage` para persistencia entre sesiones
- `Blob` + `URL.createObjectURL` para exportar JSON sin backend
- Sanitización de entradas con `escapeHTML` (prevención XSS)
- Eventos de teclado globales (`keydown`)

**CSS3**
- CSS Custom Properties (variables globales de diseño)
- Flexbox y layout adaptativo
- Transiciones y animaciones (`@keyframes`, `transition`)
- Diseño responsive con `min-width` y `overflow-x: auto`
- Pseudo-elementos y estados `::hover`, `:focus`

## 📂 Modelo de Datos

```json
{
  "tareas": [
    {
      "id": 1,
      "titulo": "Título de la tarea",
      "desc": "Descripción opcional",
      "col": "todo",
      "prioridad": "alta",
      "tag": "frontend",
      "fecha": "2024-12-31",
      "creado": "2024-03-01T10:00:00.000Z"
    }
  ],
  "counter": 2
}
```

## 👨‍💻 Autor

**Juan Felipe González Castro**  
Ingeniería de Sistemas · Universidad Libre · Bogotá, Colombia  
📧 juanfelipegc016@gmail.com
