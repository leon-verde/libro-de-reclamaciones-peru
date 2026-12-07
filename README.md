# Libro de reclamaciones virtual (Perú)

Generador gratuito, en una sola página estática, de los textos del **Libro de Reclamaciones** que exige el INDECOPI: la hoja de reclamación con los campos mínimos, el aviso para tu web o local y un modelo de respuesta al consumidor, con el cálculo del plazo de 15 días hábiles.

**Para quién:** pequeños negocios y emprendedores en Perú (tiendas, restaurantes, hospedajes, servicios) que necesitan cumplir con la norma sin pagar una plataforma.

**Demo:** https://leonverde.pe/servicios/web/libro-de-reclamaciones/ · https://leon-verde.github.io/libro-de-reclamaciones-peru/

## Qué hace

- Escribes el nombre del negocio, RUC, correo, dirección y modalidad (online / local).
- Obtienes la hoja de reclamación, el aviso y la respuesta, listos para copiar.
- Calcula el último día para responder (15 días hábiles).
- Enlaces a los requisitos oficiales de INDECOPI.

Todo ocurre en tu navegador: no se envía ningún dato a ningún servidor, no hay analítica ni claves.

## Cómo usarlo

Es HTML, CSS y JavaScript puros, sin compilación.

```bash
git clone https://github.com/leon-verde/libro-de-reclamaciones-peru.git
cd libro-de-reclamaciones-peru
python3 -m http.server 8000   # abre http://localhost:8000
```

O sube la carpeta a cualquier hosting estático (GitHub Pages, Cloudflare Pages, Netlify).

**Aviso:** esta herramienta es una ayuda, no asesoría legal. Verifica los requisitos vigentes en consumidor.gob.pe.

Más herramientas y servicios para pequeños negocios: https://leonverde.pe/servicios/

Hecho por [León Verde](https://leonverde.pe/servicios/web/libro-de-reclamaciones/). Licencia MIT.

---

## English

Free, single-page static generator for Peru's mandatory **Complaints Book (Libro de Reclamaciones)** required by INDECOPI: the complaint form with the minimum fields, the notice text for your website or shop, and a reply template for the consumer, plus the 15-business-day deadline calculator.

**Who it's for:** small businesses in Peru that need to comply without paying for a platform.

**Demo:** https://leonverde.pe/servicios/web/libro-de-reclamaciones/ · https://leon-verde.github.io/libro-de-reclamaciones-peru/

**Run it:** plain HTML/CSS/JS, no build step. Clone the repo and run `python3 -m http.server 8000`, or drop the folder on any static host. Everything runs in the browser; no data is sent anywhere, no analytics, no keys. The page text is in Spanish. This is a helper, not legal advice.

More tools and services: https://leonverde.pe/servicios/

Made by [León Verde](https://leonverde.pe/servicios/web/libro-de-reclamaciones/). MIT License.
