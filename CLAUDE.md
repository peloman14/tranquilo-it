# Tranquilo IT: contexto del proyecto

Este archivo reúne todo lo necesario para trabajar en el negocio. Léelo al empezar cada sesión. Responde siempre en español.

## Quién y qué
- **Titular:** Antonio José López, ingeniero en sistemas y administrador de sistemas. Vive en Moratalaz (Madrid) y le dedica 2-3 horas al día.
- **Negocio:** Tranquilo IT. Lema: "Tu informática, en calma".
- **Servicio:** soporte informático, sistemas y seguridad, e IA aplicada para pymes y autónomos de Madrid capital, sobre todo en remoto, con cuota fija mensual.
- **Objetivo:** 1.000 € netos al mes de ingreso extra (unos 1.300-1.500 € de facturación), con un 80 % recurrente.

## Oferta (precios sin IVA)
| Plan | Precio/mes | Incluye |
|---|---|---|
| Básico | 149 € | Hasta 5 equipos, copias verificadas, actualizaciones, antivirus, soporte remoto en horario laboral, respuesta en 24 h, informe mensual |
| Profesional | 299 € | Hasta 15 equipos, Microsoft 365 o Google Workspace, red y wifi, monitorización, 1 visita al mes, respuesta en 4 h |
| Profesional + IA | 449 € | Lo anterior más 1 automatización con IA al trimestre, asistente para web o WhatsApp y formación |

**Servicios puntuales:** auditoría 99 € (se descuenta si contrata), puesta en marcha 300-800 €, chatbot 600-1.200 € + 79 €/mes, hora suelta 45 €. Permanencia de 3 meses y después mes a mes.

## Infraestructura
- **Dominio:** tranquiloit.es, en DonDominio (DNS de DonDominio). Registrado el 9/12/2026, caduca el 9/12/2027. Parking desactivado. A en la raíz → GitHub Pages (185.199.108-111.153) y CNAME www → peloman14.github.io. Comodín y CNAME de servicios de DonDominio borrados.
- **Correo:** hola@tranquiloit.es en Zoho Mail (centro de datos de la UE). Registros DNS ya configurados y verificados:
  - MX: mx.zoho.eu (10), mx2.zoho.eu (20), mx3.zoho.eu (50)
  - SPF: `v=spf1 include:zohomail.eu ~all`
  - DKIM: `zmail._domainkey`
  - DMARC: `p=none`
  - Firma: Antonio José López · Tranquilo IT · +34 603555644
- **Conectores de Claude:** Zoho Mail (correo del negocio), Gmail personal (no usar para el negocio), Metricool y Claude Docs.
- **Metricool:** Tranquilo IT tiene su propia cuenta de Metricool (hola@tranquiloit.es, plan gratuito, 1 marca). El conector de Metricool de Claude está enlazado a la cuenta de otro proyecto (bykristhall): **no usarlo para Tranquilo IT ni tocar esa marca**. Claude prepara las publicaciones en `marketing/publicaciones.md` y Antonio José las programa a mano.
- **Documento del plan:** https://claude.ai/artifact/LgjG9CxRMjMyQJJffC4tCW (Claude Docs): estrategia, mensajes, prospectos, calendario y contactos.
- **Web:** publicada en https://tranquiloit.es desde el 9/12/2026. Carpeta `web/`, HTML y CSS estáticos, sin cookies ni recursos de terceros. Repositorio público peloman14/tranquilo-it; GitHub Pages la publica con `.github/workflows/pages.yml`. Ver `docs/despliegue-web.md`.
- **Repositorio público:** no subir contraseñas, NIF, datos de clientes ni correos personales.

## Pendientes del titular
- [x] Verificación en dos pasos activada en hola@tranquiloit.es (Zoho OneAuth, 9/12/2026).
- [x] Nombre visible "Antonio José López | Tranquilo IT" configurado en Zoho.
- [x] Prueba en mail-tester.com: 10/10 (9/12/2026).
- [ ] Alta de autónomo al cerrar el primer cliente (tarifa plana de unos 80 €/mes). No existe un límite de 10.000 € para no darse de alta; si la actividad es habitual, el alta es obligatoria.
- [ ] Completar NIF y domicilio en `web/legal.html`.
- [x] Cuentas de Instagram, TikTok, Perfil de Google y Metricool creadas (9/12/2026).
- [ ] Programar en Metricool las publicaciones de `marketing/publicaciones.md`.

## Captación: reglas
1. **Correo comercial no solicitado (LSSI, art. 21):** en España está prohibido enviar publicidad por correo sin consentimiento previo, también a empresas según el criterio habitual de la AEPD, con multas de miles de euros. Por eso:
   - El **primer contacto es por teléfono, en persona, por LinkedIn o por el formulario de la web del negocio**. En esa conversación se pide permiso para enviar información por correo, y entonces el correo ya está solicitado.
   - Nada de envíos masivos ni de listas compradas.
   - Cada correo comercial debe identificar al remitente e incluir cómo darse de baja.
2. Máximo 10-15 correos al día en las primeras semanas para calentar la cuenta.
3. Ningún correo sale sin la aprobación de Antonio José.
4. Contestar cada respuesta en menos de 24 horas y apuntar el estado en el documento del plan.
5. Del 22 de diciembre al 7 de enero no hay campañas.

## Prospectos (primera ola, Moratalaz)
En Zoho hay 17 borradores. Tres tienen destinatario: Asesoría Marroquina, Globalpiso y VOhome. Unidental queda descartada porque es una cadena. Los teléfonos, los canales y el calendario están en el documento del plan. Según la regla 1, esos 3 correos deberían ir después de una llamada o visita.

## Estructura de la carpeta
- `web/`: la web (index.html, legal.html, assets/)
- `docs/`: despliegue y procedimientos
- `marketing/`: plan de redes sociales, guiones e identidad visual
