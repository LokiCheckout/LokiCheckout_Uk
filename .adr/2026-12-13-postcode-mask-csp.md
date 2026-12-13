# Authorize the UK postcode mask independently of its parent

- Date: 2026-12-13
- Status: Accepted

## Context
The postcode mask relied on the CSP allowlisting of `loki-components.script.component-extender`. Moving the block outside that parent could cause strict CSP to block the script.

## Decision
Enable `csp_utilities` on the mask block in `view/frontend/layout/loki_checkout.xml`. In `view/frontend/templates/script/component-extender/uk-postcode-mask.phtml`, mark only the mask script when the block provides a CSP marker.

## Consequences
The mask no longer needs its parent for CSP authorization when marker support is available. Theme overrides should retain both the block argument and the script marker, and still load the script after `LokiComponentExtender` is defined. The billing and shipping mask logic is unchanged.
