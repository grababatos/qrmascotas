# 🐾 GRABABATOS — Sistema QR para Placas de Mascotas

Dos archivos HTML, cero servidores, funciona gratis en GitHub Pages.

---

## 📁 Archivos

```
/
├── index.html      ← Formulario generador (solo tú lo usas)
├── mascota.html    ← Página que ve quien escanea el QR
└── README.md
```

---

## 🚀 Despliegue en GitHub Pages

1. Crear repositorio en GitHub (puede ser privado)
2. Subir `index.html`, `mascota.html` y `README.md`
3. Ir a **Settings → Pages → Branch: main → Save**
4. Tu URL base: `https://TU-USUARIO.github.io/NOMBRE-REPO/`

---

## ✅ Cómo generar una placa por cliente

1. Abre `https://TU-USUARIO.github.io/NOMBRE-REPO/` en tu celular o computadora
2. Llena el formulario con los datos de la mascota y del dueño
3. Sube la foto de la mascota
4. Toca **"Generar QR de la plaquita"**
5. Aparece el QR y la URL. Copia la URL o escanea el QR para probar
6. Graba el QR en la plaquita usando tu máquina láser

---

## 📸 Cómo funciona la foto

La foto se comprime automáticamente (máx 400×400 px) y se guarda en el navegador (`localStorage`) del **dispositivo donde se generó la placa**.

> ⚠️ **Importante:** la foto solo se ve si la página se abre en el **mismo dispositivo** donde se generó. Si el cliente escanea el QR desde su celular, verá la página sin foto (solo emoji 🐾) a menos que uses la opción con URL externa.

### Para que la foto se vea en cualquier celular:

Sube la foto a **Cloudinary** (gratis, 25 GB):
1. Crear cuenta en [cloudinary.com](https://cloudinary.com)
2. Subir la foto → copiar la URL
3. En el campo "URL de foto externa" del formulario, pegar la URL

O sube la foto al mismo repositorio de GitHub:
1. Sube la foto a una carpeta `fotos/` en el repo
2. La URL será: `https://TU-USUARIO.github.io/NOMBRE-REPO/fotos/max.jpg`

---

## 🔗 Estructura de la URL generada

```
mascota.html?id=max_abc123&nombre=Max&raza=Golden+Retriever&edad=3+años&dueno=Carlos+Ríos&tel=51987654321&msg=Si+encontraste+a+Max...
```

Todos los datos viajan en la URL — no hay base de datos.

---

## ✏️ Personalizar el diseño

Edita las variables CSS en `mascota.html`:
```css
:root {
  --emerald: #1A6B4A;   /* Verde del botón de ubicación */
  --gold:    #C9922A;   /* Dorado de la barra superior */
  --gold-lt: #E8B84B;   /* Dorado del anillo de la foto */
}
```

---

*GRABABATOS · Lima, Perú*
