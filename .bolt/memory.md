# Project memory

## Product intent & audience

- Single-page static marketing site «Геометрия света» — Russian-language glazing/services business site (previously Bulgarian, fully translated to Russian per user request).
- Tagline: «Дом, в котором светло». Positioning: превращаем проёмы в часть интерьера — проектируем, изготавливаем, монтируем.
- Sections: hero rotatable photo gallery, «Что остекляем» services with ПВХ/алюминий toggle over images, interactive price calculator with drawing/sketch, inquiry form, «О компании», blue contact footer.
- Services/objects: Окна, Перегородки, Балконы и лоджии, Террасы, Витражи, Входные группы (примеры фото: Гармошка и портал, без подписей), противопожарные стеклянные двери.
- Audience: Russian-speaking homeowners/clients seeking glazing installation.

## Brand personality & voice

- Russian content, engineering-confident tone: «проектируем под объект, а не под стандартный каталог», сочетание эстетики и инженерной точности, расчёты/нагрузки/экспертиза.

## Visual design & UX direction

- Photo-driven page; hero gallery shows перегородки, витражи, входные группы, противопожарные стеклянные двери.
- Each service card has multiple photos; interactive ПВХ/алюминий switcher overlays images (Перегородки: только алюминий — ПВХ option removed).
- Footer плашка — синяя, цвет синхронизирован с логотипом; логотип (загруженный пользователем) в шапке и внизу.
- New service types wired into calculator without breaking existing types.

## Decisions, constraints & rationale

- Originally lone HTML file; minimal Vite setup added so site builds/preview works. Build verified error-free after each change round.
- Keep as simple static/Vite single-page site unless scope changes.
- Page title/meta updated to match new content and directions.

## Open questions & assumptions

- Form submission likely front-end only; no known backend — confirm endpoint/behavior.
- Calculator pricing logic for new types not documented; verify against business requirements.
- Deploy target not specified.
- Email dinas174@mail.ru and hours Пн–Вс 09:00–21:00 displayed in footer; no backend assumed.