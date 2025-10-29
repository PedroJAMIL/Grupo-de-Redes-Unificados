# Tema EABModel (tema mínimo)

Archivos creados:

- `core/img/logo.svg` — logo de marcador de posición vertical.
- `core/img/logo-wide.svg` — logo de marcador de posición horizontal.
- `core/css/custom.css` — CSS básico para ajustar tamaño del logo.

Cómo activar el tema:

1. Reemplaza los archivos `logo.svg` y `logo-wide.svg` por tus imágenes reales (SVG preferido).
2. Desde la interfaz de Nextcloud: Ajustes > Administración > Apariencia (Theming) debería detectar el tema; si no, ve a `config/config.php` y añade o cambia la entrada:

```php
'theme' => 'EABModel',
```

3. Vacía la caché del navegador y (si aplica) reinicia PHP/servidor web. También puedes ejecutar `occ` para limpiar caché si lo deseas.

Notas:
- No modificamos archivos core; este tema es reemplazable y seguro para actualizaciones.
- Si quieres, puedo buscar todas las plantillas que referencien logos y actualizar rutas automáticamente. Pide que lo haga y lo ejecuto.
