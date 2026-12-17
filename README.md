# Barrio-Torices

- `index.html` — Noche de Hogar: Servir y compartir el Evangelio.
- `formularios/` — Módulo para completar y firmar en línea el **Formulario de bautismo y confirmación (miembro inscrito)**.

## Formularios: cómo se usa

1. **Secretario**: abra `formularios/` e importe el PDF que genera LCR (puede subir varios). Los datos personales se leen solos.
   La primera vez, ponga su nombre y WhatsApp en *Configuración*.
2. Toque **Enviar para firmar**, elija las secciones que debe completar la persona (entrevista/firma del obispado,
   firma del padre o tutor, ordenanza, datos personales) y envíe el enlace por WhatsApp.
3. **Quien recibe** abre el enlace en el celular, llena su parte, firma con el dedo y toca **Firmar y devolver**:
   le llega al secretario un enlace de vuelta por WhatsApp.
4. **Secretario**: al abrir el enlace devuelto, los datos y firmas se combinan con su copia.
   Puede enviar otro enlace para la siguiente firma, llenar la ordenanza y **descargar el PDF**:
   los datos y firmas se imprimen sobre el PDF original de LCR (o sobre una plantilla equivalente si no lo tiene).

## Privacidad

No hay servidor ni base de datos. El contenido del formulario viaja comprimido dentro del enlace, después de `#`,
y esa parte nunca se envía al servidor web. La copia de trabajo y el PDF original se guardan solo en el navegador
del secretario (localStorage / IndexedDB). Elimine los formularios del dispositivo cuando ya estén archivados.

Las firmas son trazos dibujados, sin verificación de identidad: tienen el mismo valor que una firma en papel
escaneada. Cualquiera que tenga el enlace puede ver los datos, así que envíelo solo a la persona indicada.

Librerías incluidas en `formularios/vendor/`: pdf-lib 1.17.1 (MIT) y pdf.js 4.10.38 (Apache-2.0).
