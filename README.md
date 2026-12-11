<p align="center">
  <img src="assets/banner.jpg" alt="Shelly&#x27;s Burgers: Web para un cliente" width="100%">
</p>

<p align="center">
<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-estado-oscuro.png"><img src="assets/ui-estado-claro.png" alt="Estado: En producción" height="44"></picture>
&nbsp;
<a href="https://shellysburgers.com"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-boton-web-oscuro.png"><img src="assets/ui-boton-web-claro.png" alt="Ver la web" height="44"></picture></a>
&nbsp;
<a href="https://miguellcruzz.github.io/Escaparate-Shellys-Burgers/assets/recorrido.mp4"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-boton-video-oscuro.png"><img src="assets/ui-boton-video-claro.png" alt="Ver el vídeo" height="44"></picture></a>
&nbsp;
<a href="https://portfolio-miguellcruzz.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-boton-portfolio-oscuro.png"><img src="assets/ui-boton-portfolio-claro.png" alt="Portfolio" height="44"></picture></a>
</p>

> [!IMPORTANT]
> **Esto es un escaparate.** El código de Shelly&#x27;s Burgers es privado. Aquí está todo lo demás: para qué sirve, cómo está hecho, cómo está organizado, con qué tecnologías, capturas y un vídeo. Si estás en un proceso de selección y quieres ver el código, [escríbeme](mailto:miguel.digitaltech.ai@gmail.com) y te doy acceso.

<p align="center">
  <img src="assets/mockup.jpg" alt="Shelly&#x27;s Burgers en el escritorio y en el móvil" width="100%">
</p>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-que-oscuro.png"><img src="assets/ui-titulo-que-claro.png" alt="Qué es" width="100%"></picture>

**Shelly&#x27;s Burgers** · Web para un cliente. La web de una hamburguesería de Ciudad Real, con la carta completa, fotos, alérgenos y precios. En producción.

<img src="assets/ui-ficha.png" alt="Mi papel: Diseño y desarrollo · freelance. Cuándo: 2026. Contexto: Cliente real. Estado: En producción." width="100%">

**El problema.** Shelly's hace smash burgers en Ciudad Real y no tenía web: la carta vivía en Instagram y en fotos por WhatsApp. Querían algo rápido, con la carta entera y que saliera en Google.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-para-oscuro.png"><img src="assets/ui-titulo-para-claro.png" alt="Para qué sirve" width="100%"></picture>

<img src="assets/ui-para-que.png" alt="Los clientes del local: Ven la carta entera con fotos, precios y alérgenos, la hamburguesa del mes, y reservan o piden en Glovo. El restaurante: Tiene una web rápida que sale en Google y que se actualiza sola cuando cambia la carta." width="100%">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-video-oscuro.png"><img src="assets/ui-titulo-video-claro.png" alt="En vídeo" width="100%"></picture>

<p align="center">
  <a href="https://miguellcruzz.github.io/Escaparate-Shellys-Burgers/assets/recorrido.mp4"><img src="assets/recorrido.gif" alt="Recorrido por Shelly&#x27;s Burgers" width="100%"></a>
  <br>
  <sub>Recorrido de medio minuto. <a href="https://miguellcruzz.github.io/Escaparate-Shellys-Burgers/assets/recorrido.mp4">Ver el vídeo en alta calidad</a>.</sub>
</p>

> [!NOTE]
> La marca, el logotipo, las fotos y la carta pertenecen a Shelly's Burgers.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-hice-oscuro.png"><img src="assets/ui-titulo-hice-claro.png" alt="Qué hice" width="100%"></picture>

- **Una web en React pensada para el móvil,** con la carta entera: foto de cada plato, alérgenos, precio en el local y precio en Glovo.
- **Cada ruta se genera de forma previa en HTML** con Puppeteer al compilar, así Google la lee sin ejecutar JavaScript. Lleva datos estructurados de restaurante.
- **Despliegue automático:** un push a main compila la web con GitHub Actions y la publica en el hosting del cliente.
- **La hamburguesa del mes** con su propia página, reservas por teléfono o WhatsApp y las páginas legales.
- **Sin cookies:** sin analítica, sin mapas incrustados y con las fuentes alojadas en la propia web, así que no necesita banner de cookies.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-arq-oscuro.png"><img src="assets/ui-titulo-arq-claro.png" alt="Arquitectura" width="100%"></picture>

```mermaid
flowchart LR
    A["Código en main<br/>React + TypeScript"] -->|push| B["GitHub Actions"]
    B -->|compila| C["Web compilada"]
    C -->|Puppeteer abre cada ruta| D["Un HTML por ruta<br/>con el SEO ya escrito"]
    D -->|rama de producción| E["Hosting del cliente<br/>shellysburgers.com"]
```

- **La carta sale de un solo archivo:** platos, precios, fotos y alérgenos. Para cambiar un precio no hay que tocar ningún componente.
- **El precio de Glovo se calcula solo,** un 20 % por encima del precio en el local, salvo que un plato tenga el suyo.
- **Generación previa para Google:** al compilar, un navegador sin interfaz visita cada ruta y guarda el HTML ya pintado.
- **Publicación sin tocar nada:** cada push a main compila y publica la web en el hosting del cliente.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-org-oscuro.png"><img src="assets/ui-titulo-org-claro.png" alt="Cómo está organizado" width="100%"></picture>

```text
src/
  pages/          una página por ruta: portada, carta, hamburguesa del mes, legales y 404
  components/     barra de navegación, secciones de la portada, carta, SEO y reservas
  data/           toda la carta en un solo archivo y los 14 alérgenos de la UE
  lib/            datos estructurados para Google
  assets/         fotos de la carta y de las bebidas
scripts/          generación previa de cada ruta
public/           reglas del servidor, sitemap, robots.txt, imagen para redes y la fuente de la marca
```

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-tec-oscuro.png"><img src="assets/ui-titulo-tec-claro.png" alt="Tecnologías" width="100%"></picture>

<img src="assets/lenguajes.png" alt="Lenguajes del código: TypeScript 94,4 %, CSS 4,1 %, JavaScript 1,2 %, HTML 0,3 %" width="100%">

<img src="assets/ui-tecnologias.png" alt="Con qué está hecho: React, TypeScript, Vite, Tailwind, shadcn/ui, React Router, Puppeteer, GitHub Actions, Hostinger. Base: React 18, TypeScript, Vite y React Router. Interfaz: Tailwind CSS, shadcn/ui e iconos de Lucide; fuentes alojadas en la propia web. SEO: Etiquetas por ruta y datos estructurados de restaurante, web y organización. Generación previa: Puppeteer abre cada ruta al compilar y guarda su HTML. Calidad: ESLint y Vitest con Testing Library. Despliegue: GitHub Actions y hosting del cliente, con reglas de caché por tipo de archivo." width="100%">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-trabajo-oscuro.png"><img src="assets/ui-titulo-trabajo-claro.png" alt="Cómo se trabaja" width="100%"></picture>

- **Despliegue automático:** cada push a main compila la web, genera cada página y la publica en una rama de producción que el hosting sirve.
- **Si llegan dos despliegues a la vez,** el primero se cancela.
- **Caché pensada:** el HTML nunca se guarda; el JavaScript y el CSS, un año; las imágenes, un mes.
- **Sin secretos:** el despliegue solo usa el token que GitHub crea en cada ejecución.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-cifras-oscuro.png"><img src="assets/ui-titulo-cifras-claro.png" alt="En cifras" width="100%"></picture>

<img src="assets/ui-cifras.png" alt="1 cliente real con su web en producción · 100 % de las páginas generadas de forma previa para Google · 1 push a main y la web se publica sola" width="100%">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-capturas-oscuro.png"><img src="assets/ui-titulo-capturas-claro.png" alt="Capturas" width="100%"></picture>

<table>
  <tr><td width="50%"><img src="assets/captura-1.jpg" alt="Portada con una smash burger de fondo y los botones de ver carta y pedir por Glovo"></td><td width="50%"><img src="assets/captura-2.jpg" alt="«Nuestros favoritos»: las cuatro hamburguesas más pedidas y su precio"></td></tr>
  <tr><td align="center"><sub>Portada con una smash burger de fondo y los botones de ver carta y pedir por Glovo</sub></td><td align="center"><sub>«Nuestros favoritos»: las cuatro hamburguesas más pedidas y su precio</sub></td></tr>
  <tr><td width="50%"><img src="assets/captura-3.jpg" alt="La hamburguesa del mes, con precio, ingredientes y alérgenos"></td><td width="50%"><img src="assets/captura-4.jpg" alt="«Sobre nosotros», con una foto de ambiente y la historia de la casa"></td></tr>
  <tr><td align="center"><sub>La hamburguesa del mes, con precio, ingredientes y alérgenos</sub></td><td align="center"><sub>«Sobre nosotros», con una foto de ambiente y la historia de la casa</sub></td></tr>
  <tr><td width="50%"><img src="assets/captura-5.jpg" alt="Shelly&#x27;s Manzanares, el nuevo local, anunciado como próxima apertura"></td><td width="50%"><img src="assets/ui-movil.jpg" alt="La portada en el móvil"></td></tr>
  <tr><td align="center"><sub>Shelly&#x27;s Manzanares, el nuevo local, anunciado como próxima apertura</sub></td><td align="center"><sub>La portada en el móvil</sub></td></tr>
</table>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-aprendi-oscuro.png"><img src="assets/ui-titulo-aprendi-claro.png" alt="Lo que aprendí" width="100%"></picture>

<img src="assets/ui-aprendi.png" alt="Lo que aprendí: A trabajar con un cliente de verdad: fotos que llegan tarde, precios que cambian y una web que no puede caerse un sábado por la noche." width="100%">

<br>

<a href="https://portfolio-miguellcruzz.vercel.app"><img src="assets/ui-pie.png" alt="Miguel Cruz · Escaparate de Shelly&#x27;s Burgers · miguel.digitaltech.ai@gmail.com" width="100%"></a>

<p align="center">
<a href="https://portfolio-miguellcruzz.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-boton-portfolio-lleno-oscuro.png"><img src="assets/ui-boton-portfolio-lleno-claro.png" alt="Portfolio" height="44"></picture></a>
&nbsp;
<a href="https://www.linkedin.com/in/miguellcruzz-7b6874378"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-boton-linkedin-oscuro.png"><img src="assets/ui-boton-linkedin-claro.png" alt="LinkedIn" height="44"></picture></a>
&nbsp;
<a href="https://github.com/MiguellCruzz"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-boton-github-oscuro.png"><img src="assets/ui-boton-github-claro.png" alt="GitHub" height="44"></picture></a>
&nbsp;
<a href="mailto:miguel.digitaltech.ai@gmail.com"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-boton-correo-oscuro.png"><img src="assets/ui-boton-correo-claro.png" alt="Correo" height="44"></picture></a>
</p>

<div align="center">

<sub>© 2026 Miguel Cruz Ureña. **Todos los derechos reservados.** Las imágenes, el vídeo y los textos de este repositorio no se pueden copiar ni reutilizar sin permiso. Más detalles en [`LICENSE`](LICENSE).</sub>

</div>
