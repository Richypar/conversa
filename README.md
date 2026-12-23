# Conversa: subtítulos en vivo para la abuela

Webapp que transcribe conversaciones en tiempo real (interfaz y transcripción en español, inglés, francés, alemán, portugués, italiano o japonés; v1.4),
**distinguiendo quién habla** (cada persona con su color y su nombre), pensada
para personas sordas. No guarda nada: al cerrar la app la conversación se borra.

Por defecto transcribe el propio navegador, sin clave ni cuenta. Con clave se puede usar Deepgram (Nova-3) o Speechmatics.

## Motor sin clave y voces caseras (v1.4)

- Usa `SpeechRecognition` del navegador. En Chrome el audio va a Google. Firefox no lo tiene.
- La distinción de voces se calcula en el dispositivo: tono + timbre (13 MFCC) por frase, y se reagrupa toda la
  conversación en el número de personas elegido (Ajustes). Las frases se cortan por los silencios de 0,4 s.
- Medido el 23-12-2026 con lectores reales en español no usados en el ajuste, audio limpio: 96 a 100 % de frases
  bien atribuidas con 2 personas y 88 a 99 % con 3. En una mesa real con ruido será peor. Sin medir todavía.
- En móviles y tablets empieza en «No distinguir voces»: el micrófono puede no compartirse. Sin probar en tablet.
- Si no se distinguen voces, el reconocimiento usa el micrófono del sistema, también en pruebas automáticas.

## Puesta en marcha con Deepgram (opcional, una sola vez)

1. **Clave de Deepgram**: crea una cuenta en https://console.deepgram.com
   (regalan 200 $ de saldo; a ~0,41 $/hora dan para más de 480 horas de uso).
   En *API Keys* → *Create a New API Key*, copia la clave.
2. **Publicar la webapp** (necesita HTTPS para que Chrome permita el micrófono).
   Opciones gratuitas:
   - **GitHub Pages**: sube esta carpeta a un repositorio y activa Pages.
   - **Netlify Drop** (https://app.netlify.com/drop): arrastra la carpeta y listo.
3. **En la tablet**: abre la URL en Chrome → menú ⋮ → **"Añadir a pantalla de
   inicio"**. Queda instalada como una app a pantalla completa.
4. Abre la app → ⚙️ Ajustes → pega la clave → Guardar.

## Uso

- Botón verde **🎤 Empezar**: empieza a subtitular. Cada persona sale en una
  burbuja de un color («Persona 1», «Persona 2»…).
- Tocar el nombre de una burbuja permite ponerle el nombre real («Marta»,
  «Abuela»…). Los nombres solo duran esa sesión.
- **A− / A+**: tamaño de letra. **🌙/☀️**: tema oscuro o claro.
- **🗑️**: borra la conversación (pide confirmación con un segundo toque).
- La pantalla se mantiene encendida mientras escucha, y si se corta el wifi
  reconecta sola.

## Modo demostración

Para probar la interfaz sin clave ni micrófono: ⚙️ Ajustes → **Ver
demostración**, o abre la URL con `?demo=1`.

## Privacidad

- Sin clave, el audio lo procesa el servicio del navegador (en Chrome, Google).
- Con Deepgram, el audio se envía en streaming a Deepgram solo para transcribirlo; con la
  configuración por defecto del proyecto no se almacena el audio de forma
  permanente (opción `mip_opt_out` disponible en la cuenta para desactivar
  también el programa de mejora de modelos).
- La transcripción vive solo en la memoria de la pestaña: cerrar = borrar.
- En la tablet solo se guardan la clave de API y las preferencias (letra, tema).

## Coste

Deepgram Nova-3 en español con diarización: ~0,41 $/hora (tarifa promocional
verificada en agosto de 2026). Uso típico de 30 a 60 h/mes ≈ 12 a 25 $/mes, pero los
200 $ de crédito inicial cubren aproximadamente el primer año.

## Idiomas (v1.3)

- La interfaz está en 7 idiomas: se elige por `?lang=xx` en la URL, por la preferencia guardada
  (⚙️ Ajustes → «Idioma de la app») o por el idioma del navegador.
- «Idioma de la conversación» (Ajustes) es lo que se transcribe: se pasa como `language` a
  Deepgram Nova-3 y a Speechmatics. Por defecto es el idioma de la app.
- Hay un manifest por idioma (`manifest-xx.webmanifest`) para que «Añadir a pantalla de inicio»
  muestre el nombre traducido; el service worker (caché `conversa-v7`) los precarga.

## Dónde vive

La app está publicada en **https://airpic.app/conversa/app/** (copia de estos 4 archivos + manifests
en `cloud/web/conversa/app/` del repo de Airpic, con `noindex` y canonical añadidos en el `<head>`),
con una landing en 7 idiomas en https://airpic.app/conversa/.
