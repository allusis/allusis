<!-- Profile README for github.com/allusis -->

![Tony Montemorano](https://capsule-render.vercel.app/api?type=waving&height=260&color=0:ff3d7f,50:a23cff,100:1fd1f9&section=header&fontColor=ffffff&animation=fadeIn&text=Tony%20Montemorano&fontSize=72&fontAlignY=36&desc=Design%20leader%20%C2%B7%20Automation%20junkie%20%C2%B7%20Las%20Vegas&descSize=20&descAlignY=56)

<p align="center">
  <a href="https://tonymontemorano.com"><img src="https://img.shields.io/badge/tonymontemorano.com-111?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website" /></a>
  <a href="https://linkedin.com/in/allusis"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://codepen.io/allusis"><img src="https://img.shields.io/badge/CodePen-000?style=for-the-badge&logo=codepen&logoColor=white" alt="CodePen" /></a>
  <a href="https://x.com/allusis"><img src="https://img.shields.io/badge/@allusis-000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <a href="mailto:tony@allusis.net"><img src="https://img.shields.io/badge/Email-ff3d7f?style=for-the-badge&logo=maildotru&logoColor=white" alt="Email" /></a>
</p>

### Hey, I'm Tony 👋

I'm the **Senior Director of Customer Experience at [BrainGu](https://braingu.com)**. My job is shortening the loop: what we hear from customers should show up on the website, in sales conversations and in the product backlog within weeks, not quarters. Nineteen years of making complicated software feel simple taught me that's mostly a systems problem, and designers build systems.

After hours I build things for Las Vegas, wire up my house with Home Assistant, and turn free public data into websites that are fun to browse.

- 🎰 **Based in** Las Vegas, NV
- 🛠️ **Side projects:** scrapers, SQLite, server-rendered sites, home dashboards, e-paper displays
- 💬 **Ask me about** design systems, CSS, Home Assistant, coffee, or where to see a show this weekend

---

## 🌵 Made for Vegas

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🎸 <a href="https://concertsin.vegas">concertsin.vegas</a></h3>
      <p><b>Every show coming to Las Vegas, from arenas to dive bars.</b> You can filter by genre, venue, date and distance.</p>
      <ul>
        <li>Collects shows from Ticketmaster and any venue page with schema.org data, then merges duplicates into one listing</li>
        <li>Genres come from each artist's <b>Last.fm tags</b>, not the ticket site, so a metal opener on a rock bill still shows up under Metal</li>
        <li>Lists each residency once instead of every night, and has RSS, ICS and JSON feeds</li>
        <li>Has a party mode 🪩</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
        <img src="https://img.shields.io/badge/Starlette-111?style=flat-square" />
        <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" />
        <img src="https://img.shields.io/badge/Tailwind_v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" />
        <img src="https://img.shields.io/badge/~60MB_RAM-2ea44f?style=flat-square" />
      </p>
    </td>
    <td width="50%" valign="top">
      <h3>🍤 <a href="https://foodin.vegas">foodin.vegas</a></h3>
      <p><b>Every place to eat in Las Vegas, and what kind of place it actually is.</b> It's a directory, not a ranking.</p>
      <ul>
        <li>Built from <b>health department permits</b>, Overture Maps, OpenStreetMap and Wikidata</li>
        <li>Tells a sit-down restaurant from a counter spot, a food hall stall or a ghost kitchen</li>
        <li>Browse by area, cuisine, <i>"around me"</i>, or <i>"at my hotel"</i></li>
        <li>Pulls photos, hours and menus from each restaurant's own site, with Common Crawl as a fallback</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
        <img src="https://img.shields.io/badge/Starlette-111?style=flat-square" />
        <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" />
        <img src="https://img.shields.io/badge/OpenStreetMap-7EBC6F?style=flat-square&logo=openstreetmap&logoColor=white" />
        <img src="https://img.shields.io/badge/no_build_step-2ea44f?style=flat-square" />
      </p>
    </td>
  </tr>
</table>

> Both sites run on the same idea: pull from free sources, clean up the data, and make it easy to browse. No JavaScript framework and no database server, just a box running nginx.

---

## 🏠 In the workshop

Home-lab projects that are mostly running on my own network.

| | Project | What it is |
|---|---|---|
| 🏡 | **Hone** | A home security dashboard that places Home Assistant doors, locks, motion sensors and cameras on a **3D Gaussian-splat scan of the house** (Three.js, 3.5M splats). |
| 🦀 | **rust-assist** | A native **Rust + wgpu** version of Hone that renders the splat scene and controls Home Assistant entities over its WebSocket API. |
| 🌦️ | **Leather** | A self-hosted weather dashboard that combines my Ecowitt station and ESPHome sensors with NWS alerts, AirNow AQI, NASA FIRMS fire data, USGS quakes and radar. |
| 🏎️ | **F1 e-paper** | An F1 race-weekend dashboard on a 7.3" color e-paper screen. Python renders the image and ESPHome fetches it. It shows the countdown, circuit map, weather, standings and the driver of the moment. |

<p>
  <img src="https://img.shields.io/badge/Home_Assistant-18BCF2?style=flat-square&logo=homeassistant&logoColor=white" />
  <img src="https://img.shields.io/badge/ESPHome-000?style=flat-square&logo=esphome&logoColor=white" />
  <img src="https://img.shields.io/badge/Nuxt-00DC82?style=flat-square&logo=nuxt&logoColor=white" />
  <img src="https://img.shields.io/badge/Three.js-000?style=flat-square&logo=threedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Rust-000?style=flat-square&logo=rust&logoColor=white" />
</p>

---

## 📦 Open source

| Repo | |
|---|---|
| [**home-assistant-snippets**](https://github.com/allusis/home-assistant-snippets) | My family taught me to share, so here are some of my Home Assistant snippets. |
| [**Geeklets**](https://github.com/allusis/Geeklets) ⭐ | GeekTool desktop widgets for macOS, the repo with the most stars here. |
| [**tailwind-eleventy**](https://github.com/allusis/tailwind-eleventy) | The Eleventy + Tailwind starter I use for static sites. |
| [**protobase**](https://github.com/allusis/protobase) · [**base-scss**](https://github.com/allusis/base-scss) · [**base-pug**](https://github.com/allusis/base-pug) | Older boilerplates: tricks I used so often they needed their own repos. |

---

## 🧰 Toolbox

<p>
  <img src="https://skillicons.dev/icons?i=figma,tailwind,css,sass,html,js,ts,vue,nuxtjs,threejs&perline=10" alt="Design and front end" />
  <br/>
  <img src="https://skillicons.dev/icons?i=py,sqlite,nodejs,laravel,rust,nginx,linux,git,raspberrypi,arduino&perline=10" alt="Back end and hardware" />
</p>

<p>
  <img src="https://img.shields.io/badge/Eleventy-222?style=flat-square&logo=eleventy&logoColor=white" />
  <img src="https://img.shields.io/badge/Statamic-FF269E?style=flat-square&logo=statamic&logoColor=white" />
  <img src="https://img.shields.io/badge/Home_Assistant-18BCF2?style=flat-square&logo=homeassistant&logoColor=white" />
  <img src="https://img.shields.io/badge/ESPHome-000?style=flat-square&logo=esphome&logoColor=white" />
  <img src="https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white" />
</p>

---

<p align="center">
  <a href="https://tonymontemorano.com">Résumé</a> ·
  <a href="https://frontalnerdity.com">Frontal Nerdity</a> ·
  <a href="https://allusis.net">Allusis</a> ·
  <a href="https://www.buymeacoffee.com/allusis">☕ Buy me a coffee</a>
</p>

![footer](https://capsule-render.vercel.app/api?type=waving&height=120&color=0:1fd1f9,50:a23cff,100:ff3d7f&section=footer)
