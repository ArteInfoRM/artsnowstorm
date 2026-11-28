# CRA readiness record

## Product and intended use

Art Free Snow Storm 1.0.6 adds a decorative browser animation to a PrestaShop storefront. Authorized shop staff configure the effect in Module Manager. The module description lists PrestaShop 1.7, 8 and 9. Its entry point declares a minimum of 1.6. This inventory records the existing declaration. Compatibility testing must identify the precise shop and PHP versions exercised.

## Data and execution

The module stores animation settings through PrestaShop Configuration. The displayHeader hook reads the settings, supplies them to a Smarty template and loads the local Snowstorm script. The browser creates the snowflakes and can react to pointer movement and window focus. The reviewed animation has no remote service endpoint and does not read customer accounts or order records.

## Maintenance and verification

The repository-side CycloneDX inventory identifies the bundled Snowstorm adaptation, upstream directory guards, artwork and host-supplied dependencies. Update it when the script, icon or distributed components change. See THIRD-PARTY-NOTICES.md for provenance and SECURITY.md for private reporting.

Before distribution, test handling of saved snow characters and resource limits for flake counts in the browser. Record the tested settings, theme and platform versions. Verify installation and upgrade using the final ZIP and retain its digest with the validation and test evidence. The maintainer still needs to establish the security support period and complete the product risk assessment and conformity decision.
