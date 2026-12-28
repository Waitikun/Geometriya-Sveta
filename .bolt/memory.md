# Project memory

## Product intent & audience

- Single-page static site „Геометрия Света" (Bulgarian): glazing/services business site.
- Sections: hero rotatable photo gallery, services (windows, partitions, balconies, terraces) with PVC/aluminum toggle over images, interactive price calculator with drawing/sketch, inquiry form, contact footer.
- Audience: Bulgarian homeowners seeking windows/glazing installation.

## Brand personality & voice

- Bulgarian-language content; practical, service-oriented presentation.

## Visual design & UX direction

- Photo-driven marketing page with rotating image gallery at top.
- Interactive elements are central: services switcher (ПВХ/алуминий overlaying photos), live-price calculator with a visual drawing.

## Decisions, constraints & rationale

- Originally a lone HTML file with no runnable config; added minimal Vite setup (`package.json`) + installed deps so the site builds and shows in preview. Build verified error-free.
- Keep as a simple static/Vite single-page site unless scope changes.

## Open questions & assumptions

- Form submission is likely front-end only; no known backend — confirm desired endpoint/behavior.
- Calculator pricing logic source/rules not yet documented; verify against business requirements.
- Deploy target not specified.