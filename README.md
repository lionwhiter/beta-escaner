# Escáner de Texto OCR Mejorado

Escáner web de texto con reconocimiento OCR usando Tesseract.js y cámara del dispositivo.

## Características

- **Indicadores visuales en cámara**: Encuadre, retícula central, línea de escaneo animada
- **Detección de estabilidad**: Solo escanea cuando la cámara está quieta
- **Auto-Scan**: Modo de escaneo automático continuo
- **Preprocesamiento de imagen**: Mejora de contraste y brillo para mejor OCR
- **Validación mejorada**: Algoritmo de similitud con tolerancia
- **Medidor de confianza**: Muestra la confianza del motor OCR
- **Barra de progreso**: Visualización del progreso de reconocimiento
- **Responsive**: Diseño adaptable a diferentes tamaños de pantalla

## Tecnologías

- HTML5
- CSS3 (animaciones y diseño responsive)
- JavaScript (ES6+)
- Tesseract.js (OCR)

## Uso

1. Abre el archivo `index.html` en un navegador moderno
2. Permite el acceso a la cámara cuando se solicite
3. Enfoca el texto dentro del recuadro verde
4. Presiona "Escanear Texto" o activa "Auto-Scan"
5. Espera el resultado del reconocimiento

## Despliegue en GitHub Pages

### Opción 1: Desde la interfaz web

1. Crea un nuevo repositorio en GitHub
2. Sube el archivo `index.html`
3. Ve a Settings > Pages
4. En "Source", selecciona la rama `main` (o `master`)
5. Guarda y espera a que se despliegue

### Opción 2: Desde línea de comandos

```bash
# Inicializar git
git init

# Agregar archivos
git add .
git commit -m "Initial commit"

# Crear repositorio en GitHub y conectar
git remote add origin https://github.com/TU_USUARIO/TU_REPOSITORIO.git
git branch -M main
git push -u origin main

# Activar GitHub Pages
# Ve a Settings > Pages en GitHub
# Selecciona la rama main como source
```

### Opción 3: Usando GitHub CLI

```bash
# Crear repositorio y publicar
gh repo create beta-escaner --public --source=.
git push -u origin main

# Activar Pages
gh repo edit --enable-pages=true
```

## Configuración

El código secreto a buscar está configurado como:
```javascript
const CODIGO_SECRETO = "ej-2026AB";
```

Para cambiarlo, edita esta constante en el archivo `index.html`.

## Requisitos del navegador

- Chrome/Edge 90+
- Firefox 88+
- Safari 14+
- Acceso a cámara (HTTPS requerido en producción)

## Notas

- El escaneo OCR puede tardar varios segundos dependiendo del dispositivo
- Para mejores resultados, asegúrate de buena iluminación y enfoque
- El auto-scan requiere que la cámara esté estable para funcionar
