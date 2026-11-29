<!-- credits:start -->
> **Credits & license.** Port and maintenance by [JackStar6677-1](https://github.com/JackStar6677-1) and [DrakesCraft Labs](https://github.com/SlimefunNewHorizons). Original authors: [jack](https://github.com/jack), NCBPFluffyBear (plugin.yml), JackStar (plugin.yml). Upstream license: **GNU General Public License v3.0** (see [LICENSE](LICENSE)). Details: [docs/UPSTREAM_ATTRIBUTION.md](docs/UPSTREAM_ATTRIBUTION.md) · Policy: [Rights & Attribution](https://github.com/SlimefunNewHorizons/.github/blob/main/RIGHTS_AND_ATTRIBUTION.md). Independent community project, not affiliated with or endorsed by the original authors or the official Slimefun team.
>
> **Créditos y licencia.** Port y mantenimiento por [JackStar6677-1](https://github.com/JackStar6677-1) y [DrakesCraft Labs](https://github.com/SlimefunNewHorizons). Autores originales: [jack](https://github.com/jack), NCBPFluffyBear (plugin.yml), JackStar (plugin.yml). Licencia original: **GNU General Public License v3.0**. Detalle en [docs/UPSTREAM_ATTRIBUTION.md](docs/UPSTREAM_ATTRIBUTION.md).
<!-- credits:end -->

> **Branches / Ramas.** `main`: Paper/Purpur 1.21.11 (Java 21). `port-26x`: Paper/Purpur 26.x (production: Purpur 26.2, Java 25). If another section of this README says otherwise, this note prevails. / Si otra seccion de este README dice otra cosa, prevalece esta nota.

<p align="center">
  <img src="https://raw.githubusercontent.com/SlimefunNewHorizons/SlimeCustomizer/main/banner.svg" alt="SlimeCustomizer for DrakesCraft" width="100%">
</p>

# SlimeCustomizer for DrakesCraft

> ### 🏰 ¡Únete a la Comunidad Oficial de DrakesCraft!
> 
> * 🎮 **IP del Servidor**: `mc.drakescraft.cl` *(Java 1.21.11 & Bedrock)*
> * 💬 **Discord Oficial**: [discord.gg/drakescraft](https://discord.gg/rv3vtXZTk7)
> * 🌐 **Web & Guía**: [web.drakescraft.cl](https://web.drakescraft.cl) — 🛒 **Tienda**: [web.drakescraft.cl/store](https://web.drakescraft.cl/store.html)
> 
> *¡Juega con este addon y más de 80 expansiones optimizadas en vivo en nuestra network de supervivencia técnica!*

---

Maintained compatibility port of SlimeCustomizer for the DrakesCraft Slimefun ecosystem on Paper/Purpur 1.21.11.

SlimeCustomizer lets server administrators define Slimefun items, recipes and machines through configuration instead of compiling a new addon for every content adjustment. This repository keeps that workflow compatible with the DrakesCraft Slimefun core and its legacy package bridge.

## Player guide

Players should use the public [DrakesCraft Slimefun guide](https://web.drakescraft.cl/guia-slimefun.html#slimecustomizer). It documents the content enabled on the live server rather than every feature supported by the engine.

## Development

```bash
mvn -DskipTests package
```

Requirements:

- Java 21
- Paper/Purpur 1.21.11
- DrakesCraft Slimefun core
- Maven 3.9+

The distributable JAR is generated under `target/`.

## Maintenance policy

- Runtime update checks and telemetry are disabled in production builds.
- Public documentation links point to the canonical DrakesCraft guide.
- Compatibility changes stay scoped to the Drake core and Minecraft 1.21.11.
- Secrets, live server configuration and player data never belong in this repository.

---

## 📄 License & Upstream Attribution

This project is a sovereign fork maintained by [**JackStar6677-1**](https://github.com/JackStar6677-1) under [**DrakesCraft Labs**](https://github.com/SlimefunNewHorizons).

- **Original Project:** Created by the upstream authors and the open-source community.
- **DrakesCraft Optimizations:** Modernized for Paper/Purpur 1.21.11+, Java 21, high concurrency, asynchronous safety, and exploit/duplication prevention.
- **License:** Distributed under the original **GNU General Public License v3.0 (GPLv3)** (or original upstream license). See the [LICENSE](LICENSE) file for complete terms.
