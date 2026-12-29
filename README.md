# Shell Calendar pages

The two public pages that Google asks for to publish an application that uses Google Calendar: a home page and a privacy policy. They are for those who
link Google Calendar to the shell with a key of their own, so that Google does not ask to link it again every 7 days.

To use them, make your own copy, as Google wants the pages to belong to whoever publishes the application:

1. Press **Fork**.
2. In your copy: **Settings** → **Pages** → **Deploy from a branch** → `main`, `/ (root)` → **Save**.
3. In a few minutes they are at `https://YOUR-USER.github.io/REPOSITORY/` and `https://YOUR-USER.github.io/REPOSITORY/privacy.html`.
4. In Google Cloud, open [Branding](https://console.cloud.google.com/auth/branding) and fill in the home page, the privacy policy and, as authorized
   domain, `YOUR-USER.github.io`.

The name of your application in Google should be the one in the pages. If you change what the shell does with the data, change the privacy policy too.
Never add the key (`client_secret….json`) to this repository.

## En español

Las dos páginas públicas que pide Google para publicar una aplicación que usa Google Calendar: una de inicio y una política de privacidad. Son para quien
vincula Google Calendar a la shell con su propia llave, y evitan que Google pida vincularlo otra vez cada 7 días.

Para usarlas, haz tu propia copia, porque Google quiere que las páginas sean de quien publica la aplicación:

1. Pulsa **Fork**.
2. En tu copia: **Settings** → **Pages** → **Deploy from a branch** → `main`, `/ (root)` → **Save**.
3. En unos minutos están en `https://TU-USUARIO.github.io/REPOSITORIO/` y `https://TU-USUARIO.github.io/REPOSITORIO/privacy.html`.
4. En Google Cloud, abre [Desarrollo de la marca](https://console.cloud.google.com/auth/branding) y rellena la página principal, la política de privacidad
   y, como dominio autorizado, `TU-USUARIO.github.io`.

El nombre de tu aplicación en Google debería ser el de las páginas. Si cambias lo que la shell hace con los datos, cambia también la política de privacidad.
Nunca subas la llave (`client_secret….json`) a este repositorio.
