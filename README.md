<p align="center">
  <img src="assets/banner.jpg" alt="Shelly&#x27;s Burgers: Web para un cliente" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/En%20producci%C3%B3n-0A84FF?style=for-the-badge" alt="En producción">
  <a href="https://shellysburgers.com"><img src="https://img.shields.io/badge/Ver%20la%20web-0A84FF?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Ver la web"></a>
</p>

<p align="center">
  <a href="#para-qué-sirve">Para qué sirve</a> ·
  <a href="#en-vídeo">En vídeo</a> ·
  <a href="#arquitectura">Arquitectura</a> ·
  <a href="#cómo-está-organizado">Organización</a> ·
  <a href="#lenguajes-y-tecnologías">Tecnologías</a> ·
  <a href="#cómo-se-trabaja">Cómo se trabaja</a> ·
  <a href="#capturas">Capturas</a>
</p>

> [!IMPORTANT]
> **Esto es un escaparate.** El código de Shelly&#x27;s Burgers es privado. Aquí está todo lo demás: para qué sirve, cómo está hecho, cómo está organizado, con qué tecnologías, capturas y un vídeo. Si estás en un proceso de selección y quieres ver el código, [escríbeme](mailto:miguel.digitaltech.ai@gmail.com) y te doy acceso.

<p align="center">
  <img src="assets/mockup.jpg" alt="Shelly&#x27;s Burgers en el escritorio y en el móvil" width="94%">
</p>

## Qué es

**Shelly&#x27;s Burgers** · Web para un cliente. La web de una hamburguesería de Ciudad Real, con la carta completa, fotos, alérgenos y precios. En producción.

<table>
  <tr><td><b>Mi papel</b></td><td>Diseño y desarrollo · freelance</td></tr>
  <tr><td><b>Cuándo</b></td><td>2026</td></tr>
  <tr><td><b>Contexto</b></td><td>Cliente real</td></tr>
  <tr><td><b>Estado</b></td><td>En producción</td></tr>
</table>

### El problema

Shelly's hace smash burgers en Ciudad Real y no tenía web: la carta vivía en Instagram y en fotos por WhatsApp. Querían algo rápido, con la carta entera y que saliera en Google.

## Para qué sirve

| Quién | Qué hace con él |
| --- | --- |
| **Los clientes del local** | Ven la carta entera con fotos, precios y alérgenos, la hamburguesa del mes, y reservan o piden en Glovo. |
| **El restaurante** | Tiene una web rápida que sale en Google y que se actualiza sola cuando cambia la carta. |

## En vídeo

<p align="center">
  <img src="assets/recorrido.gif" alt="Recorrido por Shelly&#x27;s Burgers" width="92%">
  <br>
  <sub>Recorrido de medio minuto. <a href="https://miguellcruzz.github.io/Escaparate-Shellys-Burgers/assets/recorrido.mp4">Ver el vídeo en alta calidad</a>.</sub>
</p>

> [!NOTE]
> La marca, el logotipo, las fotos y la carta pertenecen a Shelly's Burgers.

## Qué hice

- **Una web en React pensada para el móvil,** con la carta entera: foto de cada plato, alérgenos, precio en el local y precio en Glovo.
- **Cada ruta se genera de forma previa en HTML** con Puppeteer al compilar, así Google la lee sin ejecutar JavaScript. Lleva datos estructurados de restaurante.
- **Despliegue automático:** un push a main compila la web con GitHub Actions y la publica en el hosting del cliente.
- **La hamburguesa del mes** con su propia página, reservas por teléfono o WhatsApp y las páginas legales.
- **Sin cookies:** sin analítica, sin mapas incrustados y con las fuentes alojadas en la propia web, así que no necesita banner de cookies.

## Arquitectura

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

## Cómo está organizado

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

## Lenguajes y tecnologías

<p align="center"><img src="assets/lenguajes.png" alt="Reparto de lenguajes del código" width="100%"></p>

| | |
| --- | --- |
| **Base** | React 18, TypeScript, Vite y React Router |
| **Interfaz** | Tailwind CSS, shadcn/ui e iconos de Lucide; fuentes alojadas en la propia web |
| **SEO** | Etiquetas por ruta y datos estructurados de restaurante, web y organización |
| **Generación previa** | Puppeteer abre cada ruta al compilar y guarda su HTML |
| **Calidad** | ESLint y Vitest con Testing Library |
| **Despliegue** | GitHub Actions y hosting del cliente, con reglas de caché por tipo de archivo |

<p>
  <img src="https://img.shields.io/badge/React-0A0A0B?style=for-the-badge&logo=react&logoColor=white" alt="React">
  <img src="https://img.shields.io/badge/TypeScript-0A0A0B?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Vite-0A0A0B?style=for-the-badge&logo=vite&logoColor=white" alt="Vite">
  <img src="https://img.shields.io/badge/Tailwind-0A0A0B?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind">
  <img src="https://img.shields.io/badge/shadcn%20ui-0A0A0B?style=for-the-badge&logo=shadcnui&logoColor=white" alt="shadcn/ui">
  <img src="https://img.shields.io/badge/React%20Router-0A0A0B?style=for-the-badge" alt="React Router">
  <img src="https://img.shields.io/badge/Puppeteer-0A0A0B?style=for-the-badge" alt="Puppeteer">
  <img src="https://img.shields.io/badge/GitHub%20Actions-0A0A0B?style=for-the-badge" alt="GitHub Actions">
  <img src="https://img.shields.io/badge/Hostinger-0A0A0B?style=for-the-badge" alt="Hostinger">
</p>

## Cómo se trabaja

- **Despliegue automático:** cada push a main compila la web, genera cada página y la publica en una rama de producción que el hosting sirve.
- **Si llegan dos despliegues a la vez,** el primero se cancela.
- **Caché pensada:** el HTML nunca se guarda; el JavaScript y el CSS, un año; las imágenes, un mes.
- **Sin secretos:** el despliegue solo usa el token que GitHub crea en cada ejecución.

## En cifras

<table>
  <tr>
    <td align="center" width="33%"><h1>1</h1><sub>cliente real con su web en producción</sub></td>
    <td align="center" width="33%"><h1>100 %</h1><sub>de las páginas generadas de forma previa para Google</sub></td>
    <td align="center" width="33%"><h1>1</h1><sub>push a main y la web se publica sola</sub></td>
  </tr>
</table>

## Capturas

<table>
  <tr><td width="50%"><img src="assets/captura-1.jpg" alt="Portada con una smash burger de fondo y los botones de ver carta y pedir por Glovo"></td><td width="50%"><img src="assets/captura-2.jpg" alt="«Nuestros favoritos»: las cuatro hamburguesas más pedidas y su precio"></td></tr>
  <tr><td align="center"><sub>Portada con una smash burger de fondo y los botones de ver carta y pedir por Glovo</sub></td><td align="center"><sub>«Nuestros favoritos»: las cuatro hamburguesas más pedidas y su precio</sub></td></tr>
  <tr><td width="50%"><img src="assets/captura-3.jpg" alt="La hamburguesa del mes, con precio, ingredientes y alérgenos"></td><td width="50%"><img src="assets/captura-4.jpg" alt="«Sobre nosotros», con una foto de ambiente y la historia de la casa"></td></tr>
  <tr><td align="center"><sub>La hamburguesa del mes, con precio, ingredientes y alérgenos</sub></td><td align="center"><sub>«Sobre nosotros», con una foto de ambiente y la historia de la casa</sub></td></tr>
  <tr><td width="50%"><img src="assets/captura-5.jpg" alt="Shelly&#x27;s Manzanares, el nuevo local, anunciado como próxima apertura"></td></tr>
  <tr><td align="center"><sub>Shelly&#x27;s Manzanares, el nuevo local, anunciado como próxima apertura</sub></td></tr>
</table>

<p align="center"><img src="assets/movil-6.jpg" alt="La portada en el móvil" width="300"><br><sub>La portada en el móvil</sub></p>

## Lo que aprendí

> A trabajar con un cliente de verdad: fotos que llegan tarde, precios que cambian y una web que no puede caerse un sábado por la noche.

## Licencia

© 2026 Miguel Cruz Ureña. **Todos los derechos reservados.** Las imágenes, el vídeo y los textos de este repositorio no se pueden copiar ni reutilizar sin permiso. Más detalles en [`LICENSE`](LICENSE).

---

<p align="center">
  <a href="https://portfolio-miguellcruzz.vercel.app"><b>Portfolio</b></a> ·
  <a href="https://www.linkedin.com/in/miguellcruzz-7b6874378"><b>LinkedIn</b></a> ·
  <a href="https://github.com/MiguellCruzz"><b>GitHub</b></a> ·
  <a href="mailto:miguel.digitaltech.ai@gmail.com"><b>Correo</b></a>
  <br><sub>Hecho por Miguel Cruz Ureña · Ingeniería Informática (Tecnologías de la Información), UCLM</sub>
</p>
