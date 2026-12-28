# Project memory

## Product intent & audience

- Single-page static marketing site «Геометрия света» — Russian-language glazing/services business site.
- Tagline: «Дом, в котором светло». Positioning: превращаем проёмы в часть интерьера — проектируем, изготавливаем, монтируем.
- Sections: hero photo gallery (8 slides), «Что остекляем» services with ПВХ/алюминий toggle over images, interactive price calculator, inquiry form, «О компании», blue contact footer.
- Exactly 5 service objects: Окна, Перегородки, Балконы и лоджии, Террасы, Входные группы (примеры «Гармошка» и «Портал»). «Витражи» и «Противопожарные двери» удалены по запросу из карточек, меню и калькулятора.
- Audience: Russian-speaking homeowners/clients seeking glazing installation.

## Brand personality & voice

- Russian content, engineering-confident tone: «проектируем под объект, а не под стандартный каталог», сочетание эстетики и инженерной точности, расчёты/нагрузки/экспертиза.

## Visual design & UX direction

- Photo-driven page; все изображения — локальные файлы проекта (внешние image-сервисы нестабильны в preview и не используются).
- Hero gallery: 8 слайдов; подпись первого слайда синхронизирована с входными группами.
- Service cards: фото показываются ТОЛЬКО внутри основной области объекта (области переключения) — отдельные мини-галереи под карточками запрещены и удалены.
- Переключатель ПВХ/алюминий есть у всех объектов, включая Входные группы; фото меняются в зависимости от варианта профиля. Перегородки: только алюминий, вариант ПВХ отсутствует.
- «Перегородки»: стрелки влево/вправо для перелистывания трёх фотографий (карусель).
- Footer плашка — синяя, цвет синхронизирован с логотипом; логотип в шапке и внизу.
- Калькулятор содержит ровно 5 типов, соответствующих карточкам.

## Decisions, constraints & rationale

- Minimal Vite setup; build verified error-free after each change round.
- Keep as simple static/Vite single-page site unless scope changes.
- All images must be local project assets — external hosting caused broken photos.
- When removing service types, purge them from cards, menu, and calculator together.
- Changing card visuals requires purging redundant photo blocks below cards (частичное удаление ранее оставляло лишние блоки).

## Open questions & assumptions

- Form submission likely front-end only; no known backend — confirm endpoint/behavior.
- Calculator pricing logic for types not fully documented; verify against business requirements.
- Deploy target not specified.
- Email dinas174@mail.ru and hours Пн–Вс 09:00–21:00 displayed in footer.