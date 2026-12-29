# Shell Calendar

How to link Google Calendar to a personal desktop shell for Linux, with a free key of your own, and the two public pages that Google asks for.

- **[Step-by-step guide](docs/google-calendar.md)**: create the key, link the account, what to do if something fails, and how to remove it all.
- **[Home page](index.html)** and **[privacy policy](privacy.html)**: Google requires them to publish the application, which is what keeps the permission from
  expiring every 7 days.

## Use the pages for your own application

Google wants the pages to belong to whoever publishes the application, so make your own copy: press **Fork** and, in it, **Settings** → **Pages** →
**Deploy from a branch** → `main`, `/ (root)` → **Save**. They work without changing anything; the guide tells what to write in Google
[afterwards](docs/google-calendar.md#for-it-not-to-expire-every-7-days).

If you change what the shell does with the data, change the privacy policy too. **Never add the key** (`client_secret….json`) to this repository.

The shell itself is not published yet. This is a personal project, not a product of Google.

## En español

Cómo vincular Google Calendar a una shell de escritorio personal para Linux, con una llave propia y gratuita, y las dos páginas públicas que pide Google.

- **[Guía paso a paso](docs/google-calendar.es.md)**: crear la llave, vincular la cuenta, qué hacer si algo falla y cómo quitarlo todo.
- **[Página de inicio](index.html)** y **[política de privacidad](privacy.html)**: Google las exige para publicar la aplicación, que es lo que evita que el
  permiso caduque cada 7 días.

### Usar las páginas para tu propia aplicación

Google quiere que las páginas sean de quien publica la aplicación, así que haz tu copia: pulsa **Fork** y, en ella, **Settings** → **Pages** →
**Deploy from a branch** → `main`, `/ (root)` → **Save**. Sirven sin cambiar nada; la guía dice qué poner
[después en Google](docs/google-calendar.es.md#que-no-caduque-cada-7-días).

Si cambias lo que la shell hace con los datos, cambia también la política de privacidad. **Nunca subas la llave** (`client_secret….json`) a este repositorio.

La shell todavía no está publicada. Es un proyecto personal, no un producto de Google.
