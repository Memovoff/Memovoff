<div align="center">
  <img src="assets/banner.svg" width="100%" alt="Memovoff — каталог приборов: интерактивные приборы и симуляции, оптика, электроника, физика">
</div>

Собираю интерактивные приборы и симуляции, в которые можно залезть руками: виртуальный микроскоп, телескоп, лабораторию электроники, симулятор двигателя и бактериальную чашку. Всё считается в браузере в реальном времени — Canvas, WebGL и физика вместо заранее нарисованных кадров. Результат можно покрутить, приблизить, сломать и пересобрать.

На Python пишу инструменты вроде **DEEP WEB ATLAS** и **NetWatch**, GPU-симуляции на Taichi и Telegram-ботов.

**Связь:** [Telegram — @Memovoff](https://t.me/Memovoff) · UTC+3 · открыт к новым задачам

<img src="assets/rule.svg" width="100%" alt="">

## Приборы

Четыре прибора с живыми демо — открывайте и крутите.

<a href="https://memovoff.github.io/microscope/"><img src="assets/plates/01-mikro.webp" width="100%" alt="МИКРО: интерфейс виртуального микроскопа — оптическая скамья с источником света, конденсором, каплей и объективом, панели объективов, режимов и оптических расчётов"></a>

### 01 · МИКРО — виртуальный микроскоп

[Живое демо ↗](https://memovoff.github.io/microscope/) · [Исходники](https://github.com/Memovoff/microscope) · `JavaScript` `Three.js` `WebGL2`

Соберите оптическую скамью из пяти узлов и загляните в окуляр: четыре объектива, четыре режима микроскопии, живая капля прудовой воды и оптика, посчитанная по формулам.

<a href="https://memovoff.github.io/telescope/"><img src="assets/plates/02-astro.webp" width="100%" alt="АСТРО: интерфейс виртуального телескопа — обсерватория под ночным небом, выбран телескоп Ньютон 150/750, объект Луна, справа оптические расчёты"></a>

### 02 · АСТРО — виртуальный телескоп

[Живое демо ↗](https://memovoff.github.io/telescope/) · [Исходники](https://github.com/Memovoff/telescope) · `JavaScript` `Three.js` `WebGL2`

Четыре телескопа и пять окуляров под ночным небом: двенадцать объектов от Луны и Сатурна до туманности Ориона. Что видно в окуляр, считается из реальной оптики, атмосферы и засветки.

<a href="https://memovoff.github.io/petri/"><img src="assets/plates/03-petri.webp" width="100%" alt="PETRI: светящаяся зелёная колония бактерий на тёмной агаровой чашке"></a>

### 03 · PETRI — бактериальная колония

[Живое демо ↗](https://memovoff.github.io/petri/) · [Исходники](https://github.com/Memovoff/petri) · `JavaScript` `Three.js` `WebGL2`

Агентная модель роста бактерий на агаровой чашке: до 12 000 клеток с хемотаксисом, делением и истощением среды. Посейте колонию, столкните два штамма или положите диск антибиотика.

<a href="https://memovoff.github.io/motorlab/"><img src="assets/plates/04-motorlab.webp" width="100%" alt="MotorLab: живой разрез двигателя ВАЗ-21126 «Приора» с подписанными деталями, сценариями поломок и пультом водителя"></a>

### 04 · MOTORLAB — симулятор двигателя

[Живое демо ↗](https://memovoff.github.io/motorlab/) · [Исходники](https://github.com/Memovoff/motorlab) · `JavaScript` `Canvas 2D` `Web Audio`

Живой разрез мотора: «8-клоп», «16-клоп», V8 и легенды вроде 2JZ-GTE. Крутите дроссель, зажигание и смесь — или сразу нажмите «Перегрев» и «Масляное голодание»: мотор сломается по-настоящему, а звук собран на Web Audio без единого сэмпла.

<img src="assets/rule.svg" width="100%" alt="">

## Инструменты

<a href="https://github.com/Memovoff/deep-web-atlas"><img src="assets/plates/05-deep-web-atlas.webp" width="100%" alt="DEEP WEB ATLAS: светлый интерфейс атласа — карта графа связей между сайтами, сущностями и темами, панель выбранного объекта и журнал доказательств"></a>

### 05 · DEEP WEB ATLAS — атлас публичного веба

[Исходники](https://github.com/Memovoff/deep-web-atlas) · `Python` `FastAPI` `React` `Sigma.js`

Локальный исследовательский атлас: управляемый обход сайтов, дедупликация страниц и граф связей с провенансом. У каждой связи видны первоисточник, метод, дата и уверенность. Запускается локально, без обязательных внешних сервисов.

### Ещё в мастерской

| Проект | Что делает |
| --- | --- |
| [**NetWatch**](https://github.com/Memovoff/NetWatch) | Сканер и монитор локальной сети для Windows: обнаружение устройств, история доступности, карта топологии и диагностика IPv4. `Python` `PySide6` |
| [**CIRCUIT LAB**](https://github.com/Memovoff/circuit-lab) | Виртуальная лаборатория электроники: сборка цепей из 28 компонентов, расчёт режимов методом узловых потенциалов (MNA), виртуальные приборы и 18 лабораторных работ с автопроверкой. `TypeScript` `React` |
| [**YMRPC-Next**](https://github.com/Memovoff/YMRPC-Next) | Discord Rich Presence для Яндекс Музыки и любого плеера Windows: синхронизированные тексты, мини-плеер, статистика и оверлей для OBS. `Python` `PySide6` |
| [**galaxy-nbody**](https://github.com/Memovoff/galaxy-nbody) | Столкновение двух спиральных галактик: GPU N-body на Taichi, симплектический интегратор и HDR-рендер. `Python` `Taichi` |
| [**tde-nbody**](https://github.com/Memovoff/tde-nbody) | Приливное разрушение звезды чёрной дырой — продолжение galaxy-nbody с кривой падения массы. `Python` `Taichi` |
| [**tg-circle-bot**](https://github.com/Memovoff/tg-circle-bot) | Telegram-бот, который превращает обычное видео в видеокружок 640×640 на ffmpeg. `Python` `aiogram` |
| [**ReSenderVKbot**](https://github.com/Memovoff/ReSenderVKbot) | Пересылает сообщения из VK в Telegram. `Python` |
| [**Memovoff.github.io**](https://memovoff.github.io/) | Petit HUB — фанатская база знаний по Petit Planet на Vite + React. `TypeScript` |

<img src="assets/rule.svg" width="100%" alt="">

<div align="center">
  <p><b>Есть задача или идея?</b><br>
  <a href="https://t.me/Memovoff">Написать в Telegram → @Memovoff</a></p>
  <sub>Memovoff · каталог приборов · 2026</sub>
</div>
