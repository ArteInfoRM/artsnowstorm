# Bundled components and notices

| Component | Files | Attribution and terms |
|---|---|---|
| DHTML Snowstorm 1.44.20131208 | `views/js/snowstorm.js` | Scott Schiller. The bundled header credits 2007. The upstream license credits 2003 and is reproduced in `licenses/Snowstorm-BSD-3-Clause.txt`. The bundled adaptation reads module configuration from `window.artsnowstormConfig`. |
| PrestaShop directory guards | The module's `index.php` files | Copyright 2007–2015 PrestaShop SA. Each file retains its upstream header. The full text is in `licenses/PrestaShop-AFL-3.0.txt`. |
| Module icon and publisher logo | `logo.png`, `views/img/logo-tecnoacquisti.svg` | Distributed artwork. The inventory records the exact file hashes. Tecnoacquisti.com® is a registered mark of Arte e Informatica. Separate source or license records for the artwork were not supplied. |

The bundled adaptation includes upstream fixes for [bottom positioning](https://github.com/scottschiller/Snowstorm/commit/862ff293) and [decorative flake accessibility](https://github.com/scottschiller/Snowstorm/commit/99ee9265).

The snow effect loads from the installed module. PrestaShop supplies the module APIs, configuration storage and Smarty engine. No JavaScript CDN or package-manager installation is required for the effect.

[Original Snowstorm project](https://www.schillmania.com/projects/snowstorm/) · [Publisher's BSD license text](https://www.schillmania.com/projects/snowstorm/license.txt)
