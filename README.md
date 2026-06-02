# 🍛 Hindu Restaurant — Gestión de Costos

App web para gestión de costos, platos y facturación del Hindu Restaurant.  
Desarrollada como PWA (Progressive Web App) en HTML puro, sin frameworks ni dependencias.

## ✨ Funciones

- **Dashboard** — resumen de platos, insumos, ventas y ganancias estimadas
- **Insumos** — carga de ingredientes con precio en ARS o USD, con cotización del dólar
- **Costos extra** — mano de obra, gas/luz, delivery, comisión Mercado Pago
- **Platos / Menús** — recetas con cálculo automático de costo, ganancia y margen
- **Calculadora de precios** — precio ideal según margen objetivo
- **Factura cliente** — remito con opciones de pago, compartir por WhatsApp y Email
- **Notas** — múltiples notas internas
- **Backup** — exportar/importar JSON, CSV y PDF

## 🚀 Deploy en Vercel

1. Subir este repositorio a GitHub
2. Ir a [vercel.com](https://vercel.com) → **Add New Project**
3. Conectar el repositorio
4. Vercel detecta automáticamente el proyecto estático
5. Click en **Deploy** — sin ninguna configuración adicional

## 📱 PWA — Instalación en iPhone

1. Abrir la URL del deploy en Safari
2. Tocar el botón compartir (⬜↑)
3. Seleccionar **"Añadir a pantalla de inicio"**
4. La app aparece con el ícono oficial de Hindu Restaurant

## 🗂 Estructura del proyecto

```
hindu-restaurant/
├── index.html          ← App completa (HTML + CSS + JS todo en uno)
├── manifest.json       ← Configuración PWA
├── vercel.json         ← Configuración de deploy en Vercel
├── icon-192.png        ← Ícono PWA 192×192
├── icon-512.png        ← Ícono PWA 512×512
├── apple-touch-icon.png       ← Ícono iPhone 1024×1024
├── apple-touch-icon-180.png   ← Ícono iPhone 180×180
├── favicon.ico         ← Favicon navegador
├── favicon-32x32.png   ← Favicon 32×32
├── favicon-16x16.png   ← Favicon 16×16
├── .gitignore
└── README.md
```

## 💾 Datos

Todos los datos se guardan localmente en el navegador (`localStorage`).  
Usar la función **Backup → Exportar JSON** para hacer copias de seguridad.

## 🔧 Tecnología

- HTML5 + CSS3 + JavaScript vanilla
- Sin frameworks, sin dependencias, sin npm
- PWA con Web App Manifest
- Compatible con Chrome, Safari, Firefox
- Optimizado para iPhone (Safari)
