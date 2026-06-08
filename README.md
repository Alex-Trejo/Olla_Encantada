# 🏺 La Olla Encantada — Mini-Juego 3D Interactivo

> Tradición ecuatoriana recreada como experiencia web interactiva con **Three.js** y **WebGL**.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=three.js&logoColor=white)

## 🎮 ¿Qué es?

**La Olla Encantada** es una tradición popular ecuatoriana donde se cuelga una olla de barro llena de dulces y caramelos. Los participantes, a menudo con los ojos vendados, deben golpear la olla con un palo para romperla y liberar las golosinas.

Este mini-juego recrea esa experiencia en 3D directamente en tu navegador.

## ✨ Características

- 🏺 **Olla 3D realista** generada mediante `LatheGeometry` con material terracota
- 🎨 **Decoraciones festivas**: papel picado, tiras de papel de seda y bandas decorativas
- 💥 **Explosión física**: más de 40 fragmentos con física de gravedad y rebote
- 🍬 **Caramelos**: 22 dulces de colores brillantes que caen con bounce
- 🎊 **Confetti**: 80 partículas de confetti con movimiento flotante
- 🔊 **Efecto de sonido** de ruptura (Web Audio API)
- 🖱️ **Controles de órbita**: rota la cámara arrastrando el mouse
- 📱 **Diseño responsivo**: funciona en escritorio y móvil
- 🔄 **Botón de reinicio** para jugar de nuevo

## 🚀 Demo en Vivo

👉 **[Jugar ahora](https://Alex-Trejo.github.io/Olla_Encantada/)**


## 📦 Instalación y Uso Local

No requiere instalación. Solo abre el archivo en tu navegador:

```bash
# Clona el repositorio
git clone https://github.com/Alex-Trejo/Olla_Encantada.git

# Abre el archivo directamente
start index.html
```

> **Nota:** Se requiere conexión a internet para cargar Three.js desde CDN.

## 🌐 Publicar en GitHub Pages

### Paso a paso:

1. **Crea un repositorio en GitHub** llamado `Olla_Encantada` (o el nombre que prefieras).

2. **Sube los archivos:**
   ```bash
   cd Olla_Encantada
   git init
   git add .
   git commit -m "feat: mini-juego La Olla Encantada 🏺"
   git branch -M main
   git remote add origin https://github.com/Alex-Trejo/Olla_Encantada.git
   git push -u origin main
   ```

3. **Activa GitHub Pages:**
   - Ve a tu repositorio en GitHub
   - Navega a **Settings** → **Pages**
   - En **Source**, selecciona **Deploy from a branch**
   - En **Branch**, selecciona `main` y carpeta `/ (root)`
   - Haz clic en **Save**

4. **¡Listo!** En unos minutos tu juego estará disponible en:
   ```
   https://Alex-Trejo.github.io/Olla_Encantada/
   ```

## 🎯 Cómo Jugar

1. Observa la olla de barro colgando de la cuerda
2. **Haz clic** directamente sobre la olla
3. ¡Mira cómo se rompe en pedazos y caen los caramelos!
4. Usa el botón **"Jugar de Nuevo"** para repetir

> 💡 Puedes rotar la cámara arrastrando con el mouse y hacer zoom con la rueda.

## 🛠️ Tecnologías

| Tecnología | Uso |
|---|---|
| **Three.js r160** | Motor 3D / WebGL |
| **OrbitControls** | Controles de cámara |
| **LatheGeometry** | Modelado de la olla |
| **Raycaster** | Detección de clics |
| **Web Audio API** | Efectos de sonido |
| **Google Fonts** | Tipografía (Fredoka One) |

## 📝 Contexto Cultural

La **Olla Encantada** es un juego tradicional ecuatoriano, especialmente popular durante fiestas patronales, carnavales y celebraciones comunitarias. Es similar a la piñata mexicana, pero utiliza ollas de barro (cerámica) en lugar de figuras de cartón. La olla se llena de caramelos, frutas, monedas y pequeños juguetes.

## 📄 Licencia

Este proyecto es de código abierto con fines educativos y culturales.

---

<p align="center">
  Hecho con ❤️ para preservar las tradiciones ecuatorianas 🇪🇨
</p>
