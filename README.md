# 📚 Te Leo - Política de Privacidad

Este directorio contiene la política de privacidad de **Te Leo** para su publicación en GitHub Pages.

## 🚀 Cómo Desplegar en GitHub Pages

### Opción 1: Usar GitHub Desktop (Más Fácil)

1. **Crear un nuevo repositorio en GitHub:**
   - Ve a https://github.com/new
   - Nombre: `te-leo-privacy` (o el nombre que prefieras)
   - Marca como "Public"
   - NO inicialices con README
   - Clic en "Create repository"

2. **Subir los archivos:**
   - Abre GitHub Desktop
   - Clic en "File" → "Add local repository"
   - Selecciona la carpeta `te-leo/docs`
   - Si no está inicializado, clic en "Create repository here"
   - Sube todos los archivos con un commit: "Añadir política de privacidad"
   - Clic en "Publish repository"

3. **Activar GitHub Pages:**
   - Ve a tu repositorio en GitHub
   - Clic en "Settings" → "Pages"
   - En "Source", selecciona "main" o "master" branch
   - Selecciona carpeta "/ (root)"
   - Clic en "Save"

4. **Obtener tu URL:**
   - Espera 1-2 minutos
   - Tu URL será: `https://TU-USUARIO.github.io/te-leo-privacy/`
   - Esta es la URL que pondrás en Google Play Console

### Opción 2: Línea de Comandos (Git)

```bash
# Desde la carpeta docs
cd C:\Users\Maxim\Desktop\MaxsDev\te-leo\docs

# Inicializar repositorio
git init

# Añadir archivos
git add .

# Commit inicial
git commit -m "Añadir política de privacidad"

# Conectar con GitHub (reemplaza TU-USUARIO y te-leo-privacy)
git remote add origin https://github.com/TU-USUARIO/te-leo-privacy.git

# Subir a GitHub
git branch -M main
git push -u origin main
```

Luego sigue el paso 3 de la Opción 1.

### Opción 3: GitHub Web Interface

1. Crea un nuevo repositorio en GitHub
2. Arrastra y suelta los archivos `index.html` y `te-leo.png`
3. Activa GitHub Pages (paso 3 de Opción 1)

## 📝 Archivos Incluidos

- `index.html` - Política de privacidad completa en HTML
- `te-leo.png` - Logo de Te Leo
- `README.md` - Este archivo con instrucciones

## 🔗 Para Google Play Console

Una vez desplegado, usa la URL completa en Google Play Console:

```
https://TU-USUARIO.github.io/te-leo-privacy/
```

O si usas un dominio personalizado:

```
https://privacy.teleo.app
```

## 🎨 Personalización

Si necesitas modificar la política:

1. Edita `privacy_policy.html` en la raíz del proyecto
2. Copia el archivo actualizado:
   ```powershell
   Copy-Item privacy_policy.html docs\index.html -Force
   ```
3. Haz commit y push de los cambios
4. GitHub Pages se actualizará automáticamente

## 📧 Contacto

Recuerda actualizar el email de contacto en la política si es necesario:
- Actualmente: `privacy@teleo.app`

## ✅ Checklist Pre-Publicación

- [ ] Política desplegada en GitHub Pages
- [ ] URL accesible públicamente
- [ ] Logo se muestra correctamente
- [ ] Email de contacto actualizado
- [ ] URL añadida en Google Play Console
- [ ] Responder "SÍ" a "¿Tu app usa un ID de publicidad?" en Play Console

