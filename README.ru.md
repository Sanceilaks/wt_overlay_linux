<p align="center">
  <img src="docs/logo-centered.svg" width="481" alt="War Thunder HUD">
</p>

<h3 align="center">Твой HUD. Твои правила. Твой Linux.</h3>

<p align="center">
  Программируемый телеметрический оверлей для War Thunder на Rust, не перехватывающий клики.<br>
  Открытый исходный код, нативный Wayland и никакого вмешательства в игру.
</p>

<p align="center">
  <a href="https://www.rust-lang.org/"><img src="https://img.shields.io/badge/Rust-000000?style=flat-square&amp;logo=rust&amp;logoColor=white" alt="Rust" height="20"></a>
  <a href="https://wayland.freedesktop.org/"><img src="https://img.shields.io/badge/Wayland-Linux-555555?style=flat-square" alt="Wayland" height="20"></a>
  <a href="https://github.com/Sanceilaks/wt_overlay_linux/releases/latest"><img src="https://img.shields.io/github/v/release/Sanceilaks/wt_overlay_linux?style=flat-square" alt="Latest release" height="20"></a>
  <a href="https://github.com/Sanceilaks/wt_overlay_linux/actions/workflows/rust.yml"><img src="https://img.shields.io/github/actions/workflow/status/Sanceilaks/wt_overlay_linux/rust.yml?branch=master&amp;style=flat-square" alt="Rust CI" height="20"></a>
  <a href="https://github.com/Sanceilaks/wt_overlay_linux/blob/master/LICENSE"><img src="https://img.shields.io/github/license/Sanceilaks/wt_overlay_linux?style=flat-square" alt="License: WTFPL" height="20"></a>
  <a href="https://github.com/Sanceilaks/made-in-russia-badge"><img src="https://raw.githubusercontent.com/Sanceilaks/made-in-russia-badge/main/badges/signal.svg" alt="Made in Russia" height="20"></a>
</p>

<p align="center">
  <a href="README.md">English</a> · <strong>Русский</strong>
</p>

<p align="center">
  <a href="#-возможности">Возможности</a> ·
  <a href="#-быстрый-старт">Быстрый старт</a> ·
  <a href="#-пишем-скрипты">Скрипты</a> ·
  <a href="SCRIPTING.md">API скриптов (EN)</a>
</p>

<p align="center">
  <img width="800" alt="Скриншот оверлея" src="https://github.com/user-attachments/assets/4594740f-8089-44ee-be57-ac49feef7d0e" />
</p>

## 🤔 Зачем это вообще нужно?

Большинство оверлеев для War Thunder — закрытые программы под Windows. Линуксоводы тоже заслуживают крутых вещей. Желательно таких, в которых можно самостоятельно разобраться, что-нибудь переделать и даже сломать.

## ✨ Возможности

- 🎯 **Не мешает играть.** Прозрачный оверлей на выбранном мониторе, пропускающий все клики.
- 🙅 **Без инжектов.** Читает только телеметрию, которую сама игра отдаёт по адресу `127.0.0.1:8111`.
- 🧠 **Не просто настраиваемый, а программируемый.** Показатели, условия отображения и предупреждения описываются скриптами на Scheme.
- 🔥 **Горячая перезагрузка.** Сохрани скрипт и сразу увидишь изменения прямо в бою. Если в новой версии ошибка, на экране останется последний рабочий HUD.
- 📈 **Помнит недавнее прошлое.** До 30 секунд истории для отслеживания тенденций, скорости изменения показателей и предупреждений вроде «ты слишком быстро теряешь скорость».
- 🎨 **Выглядит так, как тебе нравится.** Цвета, размеры, тени, мигание и плавные цветовые градиенты.
- 🧪 **Игра не обязательна.** Эмулятор телеметрии позволяет разрабатывать HUD, не запуская War Thunder.

## 📜 Пишем скрипты

Индикатор перегрузки, который краснеет и мигает, когда ты слишком сильно тянешь ручку на себя:

```scheme
(define danger
  (style (foreground "#ff3030") (font-weight 'bold) (blink-hz 3)))

(define (build-hud t)
  (let ((g (telemetry t 'overload-g)))
    (if (number? g)
        (list
          (text 'g-load (slot 'crosshair-left)
            (value (format-value "G " g 1 ""))
            (text-style (if (> g 8) danger (style)))))
        '())))
```

**Не знаешь Scheme?** Большинство пилотов тоже. Скорми файл [`SCRIPTING.md`](SCRIPTING.md) любимой LLM, опиши нужный показатель и вставь результат в `hud.scm`. Документация API пока на английском.

## ⚡ Быстрый старт

Скачай архив для Linux x86_64 и файл с контрольной суммой SHA-256 из [последнего релиза](https://github.com/Sanceilaks/wt_overlay_linux/releases/latest). Помести оба файла в одну директорию и выполни:

```bash
sha256sum -c wt-overlay-linux-x86_64-unknown-linux-gnu.tar.gz.sha256
tar -xzf wt-overlay-linux-x86_64-unknown-linux-gnu.tar.gz
cd wt-overlay-linux
cp config.example.toml config.toml
cp hud.example.scm hud.scm
wayland-info
$EDITOR config.toml
./wt-overlay-linux config.toml
```

Перед запуском укажи в конфигурации правильное имя выхода Wayland (монитора). Перечисленные ниже требования к композитору относятся и к готовому бинарнику из релиза.

## 🧰 Требования

- Linux и Wayland-композитор с поддержкой `zwlr_layer_shell_v1`. См. [список совместимых композиторов](https://wayland.app/protocols/wlr-layer-shell-unstable-v1#compositor-support).
- Рабочий графический бэкенд Vulkan или OpenGL для wgpu.
- Тулчейн Rust для сборки из исходников.
- Утилита `wayland-info` поможет узнать точное имя выхода Wayland.

## 🔨 Сборка из исходников

```bash
cargo build --locked --release
cp config.example.toml config.toml
cp hud.example.scm hud.scm
wayland-info                 # найти имена вроде DP-1 или HDMI-A-1
$EDITOR config.toml
./target/release/wt-overlay-linux config.toml
```

Порядок запуска не важен: оверлей продолжает работать, даже если War Thunder не запущен, и автоматически восстанавливает подключение при опросе телеметрии. Для дополнительной диагностики установи `RUST_LOG=debug`.

## 🧪 Тестирование без War Thunder

Запусти отдельный эмулятор телеметрии в одном терминале:

```bash
cargo run --example telemetry_mock
```

Он слушает только `127.0.0.1:8111` и возвращает динамически изменяющиеся данные через `/state` и `/indicators`. Угол атаки (AoA) периодически пересекает порог предупреждения из примера скрипта, поэтому можно проверить смену цвета и мигание. В другом терминале запусти HUD с обычной конфигурацией:

```bash
cp config.example.toml config.toml
cp hud.example.scm hud.scm
# Сначала укажи реальное имя выхода Wayland в config.toml.
cargo run -- config.toml
```

Перед запуском War Thunder останови эмулятор через Ctrl+C: оба используют порт 8111.

Файл `config.toml` содержит параметры работы приложения, и после их изменения требуется перезапуск. Путь к скрипту определяется относительно файла конфигурации. Изменения в `hud.scm` отслеживаются автоматически: если в новой версии скрипта есть ошибка, активными останутся последняя корректная программа и сцена.

## 🛠️ Разработка

При сборке в CI на Debian/Ubuntu устанавливаются `pkg-config` и `libwayland-dev`. В других дистрибутивах используй аналогичные пакеты.

```bash
cargo fmt --all -- --check
cargo clippy --locked --all-targets -- -D warnings
cargo test --locked --all-targets
```

## 📄 Лицензия

[WTFPL](LICENSE). Встроенные шрифты Noto Sans распространяются по [собственной лицензии](assets/fonts/LICENSE-Noto.txt). Рендерер использует встроенный Noto Sans, поэтому кириллица поддерживается из коробки.
