# Publicar la web en tranquiloit.es (gratis)

**Recomendado: GitHub Pages.** Es gratis, usa el mismo repositorio que el proyecto e incluye HTTPS. El único coste es el dominio, que ya está pagado.

## 1. Repositorio
1. Crea en GitHub un repositorio llamado `tranquilo-it`. Puede ser privado si tienes GitHub Pro; con una cuenta gratuita, Pages exige que sea público. La web no tiene nada secreto.
2. Sube esta carpeta al repositorio. Claude puede hacerlo si añades el repositorio a la sesión.

## 2. Activar Pages
1. En el repositorio, ve a *Settings → Pages → Build and deployment → Source* y elige **GitHub Actions**.
2. El flujo `.github/workflows/pages.yml` publica la carpeta `web/` cada vez que cambia.
3. En *Custom domain* escribe `tranquiloit.es`. El archivo `web/CNAME` ya lo contiene. Cuando el DNS funcione, marca **Enforce HTTPS**.

## 3. DNS en DonDominio (pestaña Parking & Zona DNS)
1. **Desactiva el parking** y borra el ANAME o A de la raíz que apunta al parking, y el CNAME `www`.
2. Añade:

| Tipo | Nombre | Valor |
|---|---|---|
| A | (vacío) | 185.199.108.153 |
| A | (vacío) | 185.199.109.153 |
| A | (vacío) | 185.199.110.153 |
| A | (vacío) | 185.199.111.153 |
| CNAME | www | TU_USUARIO.github.io |

3. **No toques** los MX, el SPF, el DKIM ni el DMARC de Zoho.
4. Espera de 10 minutos a 1 hora y comprueba https://tranquiloit.es.

## Alternativa: Cloudflare Pages
Si el repositorio tiene que ser privado y gratuito: Cloudflare Pages, carpeta de salida `web`, sin comando de compilación, y dominio propio desde su panel. Exige pasar el DNS a Cloudflare, o usar un CNAME para `www` y una redirección de la raíz.

## Coste total
- Dominio: unos 10 €/año (pagado hasta el 9/12/2027)
- Hosting: 0 €
- Correo Zoho Mail Lite: unos 12 €/año
