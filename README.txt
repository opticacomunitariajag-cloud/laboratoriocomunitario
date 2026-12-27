LABORATORIO COMUNITARIO - PAQUETE INICIAL PARA GITHUB PAGES

ARCHIVOS
- index.html: aplicación web inicial en español.

PUBLICACIÓN
1. En el repositorio GitHub laboratorio-comunitario, entra en Agregar archivo > Subir archivos.
2. Sube index.html y README.txt (o README.md).
3. Confirma con el botón para confirmar cambios.
4. Después se configurará GitHub Pages desde Configuración > Pages.

IMPORTANTE
- Este paquete es una primera versión funcional en desarrollo, no una versión certificada ni probada de producción.
- Usa Supabase Auth y la clave publicable del proyecto existente. No contiene service_role ni contraseñas.
- Antes de registrar información real se debe probar inicio de sesión, permisos RLS, inserciones, lectura y el trigger de abonos/caja con una cuenta autenticada.
- Los formularios actuales permiten registrar pacientes, medidas, pedidos, abonos, productos, ventas y movimientos de caja. Aún faltan funciones avanzadas como edición/eliminación, detalle de artículos de venta, automatización contable completa, impresión formal de recetas/recibos y pruebas integrales.
- El expediente muestra historial asociado. El logo oficial aún debe sustituir el símbolo provisional.
- No compartas contraseñas ni claves privadas. La clave incluida es una clave publicable (sb_publishable).
