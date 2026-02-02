# 🎨 Guía de Personalización Rápida

## 1️⃣ Cambiar tu Nombre y Logo

**Busca y reemplaza** "TU NOMBRE" en todo el archivo HTML con tu nombre real.

Para el logo, busca este código (aparece 2 veces):
```html
<div class="w-10 h-10 bg-marvel-red flex items-center justify-center font-black text-xl">
    M  <!-- Cambia esta letra -->
</div>
<span class="text-2xl font-black tracking-wider">TU NOMBRE</span>
```

## 2️⃣ Actualizar Estadísticas

Busca la sección `<!-- Stats Section -->` y modifica:

```html
<div class="text-5xl font-black text-marvel-red">1.2M</div>
<div class="text-gray-400 uppercase tracking-wider">Suscriptores</div>
```

Cambia los números por tus estadísticas reales.

## 3️⃣ Agregar tus Redes Sociales

Busca los enlaces de redes sociales (aparecen 2 veces):

```html
<a href="#" class="text-3xl hover:text-marvel-red...">
    <i class="fab fa-youtube"></i>
</a>
```

Reemplaza `href="#"` con tus URLs:
- YouTube: `https://youtube.com/@tucanal`
- Instagram: `https://instagram.com/tuusuario`
- Twitter: `https://twitter.com/tuusuario`
- Twitch: `https://twitch.tv/tucanal`
- TikTok: `https://tiktok.com/@tuusuario`

## 4️⃣ Cambiar Imágenes

### Imagen Principal (Hero):
```html
<img src="https://images.unsplash.com/photo-1535713875002-d1d0cf377fde?w=800">
```

Opciones:
- Subir tu imagen a tu hosting y usar la URL
- Usar un servicio como Imgur
- Formato recomendado: JPG/PNG, 800x800px

### Miniaturas de Videos:
```html
<img src="https://images.unsplash.com/photo-1614680376573-df3480f0c6ff?w=800">
```

Usa thumbnails reales de tus videos (click derecho en YouTube > Copiar URL de imagen)

## 5️⃣ Personalizar Colores

En el `<head>`, busca:

```javascript
colors: {
    'marvel-red': '#ed1d24',    // Color principal
    'marvel-dark': '#151515',   // Fondo negro
    'marvel-gray': '#202020',   // Fondo gris
}
```

**Ejemplos de paletas alternativas:**

**Azul Eléctrico:**
```javascript
'marvel-red': '#00d4ff',
'marvel-dark': '#0a0e27',
'marvel-gray': '#1a1f3a',
```

**Verde Neón:**
```javascript
'marvel-red': '#39ff14',
'marvel-dark': '#0d0d0d',
'marvel-gray': '#1a1a1a',
```

**Púrpura Gaming:**
```javascript
'marvel-red': '#9d4edd',
'marvel-dark': '#10002b',
'marvel-gray': '#240046',
```

## 6️⃣ Actualizar Videos

Para cada video, modifica:

```html
<div class="bg-marvel-dark rounded-lg overflow-hidden hover-scale cursor-pointer">
    <div class="aspect-video bg-gray-700 relative group">
        <img src="URL_THUMBNAIL" alt="Video">
    </div>
    <div class="p-6 space-y-3">
        <h3 class="text-xl font-bold">TÍTULO DEL VIDEO</h3>
        <p class="text-gray-400">Descripción corta</p>
        <div class="flex items-center justify-between text-sm text-gray-500">
            <span><i class="fas fa-eye"></i> 2.5M vistas</span>
            <span><i class="fas fa-clock"></i> hace 2 días</span>
        </div>
    </div>
</div>
```

## 7️⃣ Conectar Newsletter

Busca el formulario de newsletter:

```html
<form class="flex flex-col sm:flex-row gap-4 max-w-2xl mx-auto">
    <input type="email" placeholder="tu@email.com">
    <button type="submit">SUSCRIBIRSE</button>
</form>
```

### Opciones de integración:

**Mailchimp:**
1. Ve a Mailchimp > Audience > Signup Forms
2. Copia el form action
3. Reemplaza `<form>` con tu código de Mailchimp

**ConvertKit:**
1. Crea un formulario en ConvertKit
2. Copia el embed code
3. Pégalo en lugar del formulario actual

## 8️⃣ Agregar Google Analytics

Antes de `</head>`, agrega:

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=TU-ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'TU-ID');
</script>
```

## 9️⃣ Cambiar Tipografía

Actual: Roboto Condensed

Para cambiar:
1. Ve a [Google Fonts](https://fonts.google.com)
2. Selecciona tu fuente
3. Reemplaza este enlace:
```html
<link href="https://fonts.googleapis.com/css2?family=Roboto+Condensed:wght@300;400;700;900&display=swap">
```

4. Y actualiza:
```javascript
fontFamily: {
    'marvel': ['TU_FUENTE', 'sans-serif'],
}
```

## 🔟 Agregar más Secciones

### Para agregar un nuevo bloque de contenido:

```html
<section class="py-20 bg-marvel-dark">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <!-- Tu contenido aquí -->
    </div>
</section>
```

**Tips:**
- Alterna `bg-marvel-dark` y `bg-marvel-gray` para contraste
- Usa `py-20` para padding vertical consistente
- Mantén el contenedor `max-w-7xl` para alineación

## 🎯 Checklist Final

Antes de publicar, verifica:

- [ ] Cambiado "TU NOMBRE" por tu nombre real
- [ ] Actualizado logo/inicial
- [ ] Estadísticas reales agregadas
- [ ] URLs de redes sociales actualizadas
- [ ] Imágenes personales cargadas
- [ ] Colores de marca aplicados (opcional)
- [ ] Videos destacados agregados
- [ ] Newsletter conectado
- [ ] Google Analytics instalado
- [ ] Testeado en móvil y desktop
- [ ] Links del footer funcionando
- [ ] Meta tags actualizados (título, descripción)

## 📱 Testear en Diferentes Dispositivos

1. **Desktop**: Abre normalmente en Chrome/Firefox
2. **Móvil**: Click derecho > Inspeccionar > Toggle device toolbar
3. **Tablet**: Prueba en iPad (768px)

## 🚀 Publicar

### Opción 1: Netlify (GRATIS)
1. Arrastra la carpeta a [netlify.com/drop](https://app.netlify.com/drop)
2. ¡Listo!

### Opción 2: GitHub Pages (GRATIS)
1. Sube a GitHub
2. Settings > Pages > Enable
3. Tu sitio estará en `tuusuario.github.io/repo`

### Opción 3: Tu Hosting
1. Sube index.html por FTP
2. Apunta tu dominio

---

**¿Dudas?** Recuerda que solo necesitas conocimientos básicos de HTML para personalizar todo. ¡Es más fácil de lo que parece! 💪