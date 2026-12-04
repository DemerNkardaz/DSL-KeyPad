<table>
<tr>
<td>
<details open lang="en">
<summary>English</summary>

### [Successor — 2026–2027](https://github.com/Lampadion)
  
- LAMPADION
- Direct development of DSL KeyPad’s successor in Rust has begun. The new project is named Lampadion (Λαμπάδῐον, “small torch”) and features a slightly updated icon: the lowercase Greek lambda “λ” has been replaced with the uppercase Greek lambda “Λ”.
- Lampadion will offer significantly more features and conveniences compared to DSL KeyPad, including plans for a built-in full Unicode character map alongside the curated library.
- Planned platforms: Windows and Linux, with macOS support under consideration.
- The GUI is built on Dioxus 0.7 Desktop, with future plans to migrate to Dioxus 0.8 Native using the Blitz renderer. This enables a declarative UI approach with HTML-like markup and SCSS styling without requiring TS/JS, ensuring cross-platform compatibility and component reusability—for example, embedding an interactive demo of the application directly into a website.
- Data: Rusty Object Notation (RON) replaces JSON, alongside the rkyv crate for zero-copy (de)serialization. Release builds will embed data directly into the executable in the binary .rkyv format, significantly speeding up initialization and data processing compared to DSL KeyPad. Modders will still be able to add their own data in raw .ron format or build custom .rkyv data bundles.
- More efficient data model: Implementing data in RON also allowed for a thorough rethinking of the entry concept, making it more expressive and functional while improving readability and compactness.
- Localization: Project Fluent (FTL) replaces JSON. Switching to Fluent noticeably simplifies localization logic and reduces related boilerplate code while offering greater capabilities than DSL KeyPad.
- Modding changes: Support for Rune scripts with a fixed (yet updatable) application API will be introduced for mods. Several processes will be automated—for example, loading character bundles, which will no longer need to be manually registered through a mod's main script. Modders will be able to compile logic into bytecode, serialize data into binary .rkyv, and package the entire mod into a container.
- The curated character library will continue to expand, and Rust's performance makes it feasible to consider supporting massive sets such as Egyptian Hieroglyphs or Sumero-Akkadian Cuneiform.
- The project is in its early stages of development; as of December 2026, the project architecture and concepts for key application components are being designed.
- The first release is scheduled for 2027.

---

### [Reforging — Future](https://github.com/DemerNkardaz/DSL-KeyPad)
  
- A long-planned project to rewrite DSL KeyPad in Rust has finally begun. This will take some time and will include the development of own language(strikethrough) intended for storing dynamic data and implementing a mod system within DSL KeyPad(Now this will be done by Rusty Object Notation + Rune). There will most likely be no major updates to the AHK version. 
- The Rust version will be more performant; the interface is planned to use web technologies for greater flexibility and broader capabilities, with support for Linux systems and expanded symbol data accessible directly from the interface.


---

### [0.1.7.5 α — 2026-04-25](https://github.com/DemerNkardaz/DSL-KeyPad/releases/tag/0.1.7.5)

- Additions:
  - Added a combination for the Cyrillic “Epsilon” character (Ԑԑ) similar to the one for Latin “Epsilon” (L/RAlt + L/RShift + Е).
  - Added new Cyrillic characters:
    - [ Ꙕꙕ ◌⃝ ◌҈ ◌҉ ◌꙰ ◌꙱ ◌꙲ ]
  - Added new miscellaneous characters:
    - [ ⬚ ⯐ ⧺⧻ ⚦ ]
  - Added Block elements symbols.
- Changes:
  - Cyrillic “Reversed Ze” has been renamed to Cyrillic “Epsilon”, with the original name preserved as an alternative.
  - Both symbols ◌͡ and ◌͜ have been moved from combination 6 to 1, to place newely added Cyrillic diacritics on keys 5–0.
  - Made easier it to change character entries by means of modifications before they are registered in the local library.
- Fixes:
  - Fixed a name generation bug that caused the case and type labels of a character to be merged into a single word (the issue was noticeable on the “Egyptological Yod” letter).
  - Fixed an extra space being inserted before secondary names (“Ы⬚⬚(Yeru with Yer)” → “Ы⬚(Yeru with Yer)”).
  - Fixed alternative titles generation mistake with multiple postfixes.
  - Fixed not working bind for “Compose” mode.
  - Fixed not working Right Alt combinations on layouts without AltGr as Right Alt.

---

### [0.1.7.4 α — 2026-02-15](https://github.com/DemerNkardaz/DSL-KeyPad/releases/tag/0.1.7.4)

- Additions:

  - Added new Astrological characters:
    - [ ⛎︎ ]
  - Added new Glagolitic characters:
    - [ ⰯⱟⰥⱕ ]
  - Added new Hellenic characters:
    - [ ϶ ]
  - Added new Latin characters:
    - [ ꟖꟗꞚꞛꞜꞝꞞꞟ ]
  - Added new miscellaneous characters:
    - [ ⧼⧽ ⫽ ⫻ ◌⃫ ]
  - Partially added musical notation characters.
  - Added the option to disable interpretation of input as a regular expression in the main Panel search.
  - Also added the options to toggle case-sensitivity and select search mode in the main Panel search.

- Changes:

  - Binds for IPA tone bars moved from right Alt to left (to keep ⟨⟩ on the original right Alt + 9/0 combination).
  - Removed long recipe versions for symbols of Alchemy, Astrology and Astronomy (due to their lack of relevance and violation of the “Composition” mode concept).
  - In the main Panel now shows Unicode name of character in the side preview.
  - Space key now disables current Alternative mode/Glyph variation/TELEX-like mode when Selector is open.
  - Search in the main Panel now supports searching for symbols’ entries by their symbols.
  - “Search modes” in the main Panel was changed: starting type with “R:” search will be limited to recipes, with “K:” limited to keys (for recipes and keys must be in the corresponding tab), with “C:” limited to symbols.
  - Localization system was improved to make it easier to create language modifications.

- Fixes:

  - Fixed wrong parenthesis in TELEX/VNI-like tooltip.

---

### [0.1.7.3 α — 2025-10-04](https://github.com/DemerNkardaz/DSL-KeyPad/releases/tag/0.1.7.3)

- Additions:

  - Library extended to 6,300+ Unicode characters.
  - Added symbol sets: Yin and Yang (☯︎); monograms, bigrams, trigrams and hexagrams of Yijing; monograms, bigrams and tetragrams of Taixuanjing; Majiang tiles/dices; Xiangqi pieces; Domino tiles.
  - Extended Chess symbols set.
  - Added segmented variants of numbers, outlined variants A-Z letters and numbers.
  - Added new Alternative modes:
    - Yijing & Taixuanjing.
  - Added new IPA characters:
    - [ ˥ ˦ ˧ ˨ ˩ ꜒ ꜓ ꜔ ꜕ ꜖ ꜈ ꜉ ꜊ ꜋ ꜌ ꜍ ꜎ ꜔ ꜐ ꜑ ]
  - Added new miscellaneous characters:
    - [ ¦ ⸨⸩ ⹉ ⹍ ⹎ ⸚ ⸛ ⸞ ⸟ ⹊  ⸜⸝ ⸌⸍ ⹕⹖ ⹗⹘ ] [ 🙶🙷🙸🙻🙺🙹 ] [ 𐆠 𐆐𐆑𐆒𐆓𐆔𐆕𐆛𐆜 ]

- Changes:

  - When searching for tags, if the query does not contain a space, it now looks for the presence of a whole word before proceeding with other comparison options.
  - Titltes/tags generation for symbols entries, also “Search” and filtering in main window was improved.
  - “Compose” mode now accepts both normal characters and surrogate pairs.
  - Main window’s tabs now have a separate list element for displaying all symbols and a separate list for displaying search results (now there is no need to fill the list again when the search is canceled).
  - “Enter” key in “Compose” mode now allows to confirm any input. If the recipe was not completed, the input field will contain the entered sequence.

- Fixes:

  - Fixed Windows 11 error, when symbols are ignored in the “Compositions” mode.
  - Fixed “Compose” mode crash with typing “()[]+” symbols.

### [0.1.6.3 α — 2025-09-29](https://github.com/DemerNkardaz/DSL-KeyPad/releases/tag/0.1.6.3)

- Additions:

  - Library extended to 5,800+ Unicode characters.
  - Bundle of Alchemical, Astrological, Astronomical symbols was reworked and extended.
  - Added the Sixteen Figures of Geomancy.
  - Added Chess, Card Suits and Playing Cards symbols.
  - Added new latin characters:
    - [ 𐞥 𐞀 ⁱ ] [ ꟱ ᶧ ᵾ ᵿ] [ ꜣ Ꜣ ꜥ Ꜥ (Egyptological Alef and Ain) ]
  - Added new IPA characters:
    - [ 𐞁 𐞂 ]
  - Added new miscellaneous characters:
    - [ ⸢ ⸣ ⸤ ⸥ ] [ ꜛ ꜜ ] [ ℥ ℈ ℀ ℁ ⅍ ℅ ℆ ℄ ] [ ℣ ℟ ] [ ◌͞ ◌͟ ◌͝ ]
  - IPA characters now have dedicated tabs for binds and recipes.
  - Added “ModTools” class with useful methods and parameters for creating mods.
  - Added “Create mod” button in Mods GUI.
  - Added “Options” button in Mods GUI (requires the modmaker to create own GUI in <Mod Class>.tools.config_editor).
  - Added more information in the “Help” tab.
  - Added possibility to use separate preview-16.(ico|png|jpg) icon for displaying in the list of mods.
  - Added option for “Compose” that toggles visibility of alternative (related to input) recipes (now by default does not display).

- Changes:

  - “Compose” character preview in the tooltip now changes depending on the active “Glyph Variations” mode.
  - Modification’s “options.ini” replaced with “manifest.json,” base keys now stored in root instead of “[options]” section.
  - Entries “Lat. Capital/Small Letter O With Overlay Tilde” renamed to “Lat. Capital/Small Letter Barred O”, recipe changed from using middle tilde to hyphen-minus (using middle tile was mistaken).
  - Recipe of “Lat. Capital/Small Letter Open O” now uses solidus instead of hyphen-minus.
  - Search in “Panel”: matching tags now replace displayed symbol name in the first column.

- Fixes:

  - Fixed missing Space key in the “Keyboard Default” bind list.
  - Fixed mistake with applying character’s styles to the incorrect UI element of “Legends”.
  - Fixed wrong letter in recipe of “Ӛ” (Cyrillic Schwa with Diaeresis): “◌̈Ӛ/Ӛ◌̈” → “◌̈Ә/Ә◌̈”.
  - Fixed wrong description of “Glyph variations” in the “Help” tab.
  - Fixed error on startup when checking recipes with multi-reference for entries (like ${\m,u,l,t,i/}) would cause an error instead of splitting them for check each separately.
  - Fixed error with duplication of entries in the “Favorites” tab, also fixed error with removing entries from the “Favorites” tab when there are duplicates.
  - Fixed mistake with “Ħħ” recipe which used short solidus instead of short stroke.
  - Fixed wrong ordering on processing of multientries.
  - Fixed critical error with launching on Windows 11 caused by Fonts.Validation().

---

### [0.1.5.3 α — 2025-09-11](https://github.com/DemerNkardaz/DSL-KeyPad/releases/tag/0.1.5.3)

- Additions:

  - Library extended to 5,500+ Unicode characters.
  - Added new latin characters:
    - [ ȷ ɟ ʄ ᶡ 𐞘 ]
  - Added new miscellaneous characters:
    - [ ⸸ ⸶ ⸷ ] [ ⹀ ⹝ ⸗ ] [ ⅏ ]
  - Added support for new Latin layouts:
    - Blaze, Canary (Ortho variant), Engrammer, Focal, Pine v4, Rain, Recurva
  - Added support for new Cyrillic layouts:
    - Kharlamak, Rulemak (2018)
  - Added new Alternative modes:
    - Imperial Aramaic, Manichaean, Samaritan
  - Added new Glyphs variations:
    - Regional Indicator, Circled, Double Circled, Negative Circled, Parenthesized, Squared, Negative Squared, with Dot, with Comma, Tags
  - Added new options:
    - “Scripter” selector: max items per page/max columns/threshold for max columns now can be customized via settings window.
  - Added function for conversion between symbols and tag-symbols.
  - Added information about converters to the “Help” tab.
  - Added more “mirror” Shift combinations and their description in the “Help” tab.
  - “Help” info for roman numerals mode extended.
  - Added “ToolTipOptions” external library, allowing changing the appearance of tooltips. https://www.autohotkey.com/boards/viewtopic.php?f=83&t=113308
  - Added options for “Compose” customization.

- Changes:

  - Noto Sans and Noto Sans Symbols now required fonts.
  - Suggestion to download missing required fonts now opens the corresponding Google Fonts page instead of downloading the TTF file from GitHub.
  - Format for referencing variables/function calls inside strings for the parser changed from %…% to <% … %/>.
  - Tooltips (including the “Composition” mode) now use the Noto Sans font.
  - Wallet, Miscellaneous, Alchemical, Astrololigical symbol sets reordered.

- Fixes:

  - Fixed “Compositing” mode crash with “?” recipes.
  - Fixed a mistake where the small letter [ ꚋ ] was actually capital [ Ꚋ ].

---

### [0.1.4.3 α — 2025-08-15](https://github.com/DemerNkardaz/DSL-KeyPad/releases/tag/0.1.4.3)

- Additions:

  - Library extended to 4,900+ Unicode characters.
  - Added new cyrillic characters:
    - [ Ӫ ӫ ] [ Ӿ ӿ Ѝ ѝ Ӳ ӳ ᲅ ᲆ ᲄ ᲀ ᲂ ᲃ ᲁ ҂ ]
  - Added new latin characters:
    - [ ᶴ ] [ Ꜩ ꜩ ] [ ꝱ ꝲ ꝳ ꝴ ꝶ ꝵ ꝷ ꝸ ] [ Ꝫ ꝫ Ꝭ ꝭ Ꝯ ꝯ ꝰ ] [ Ꝇ ꝇ ]
  - Added new miscellaneous characters:
    - [ ₠ ]
  - Added support for new Latin layouts:
    - Workman, Halmak, Norman, AZERTY default/local variants, Canary, Asset, JCUKEN, Graphite, Gallium, Nerps, Sturdy, Stronk, Dhorf, PanQWERTY (Own), Qwickly
  - Added support for new Cyrillic layouts:
    - ЯШЕРТЫ
  - Added new Latin bindings:
    - “RAlt LAlt LShift RShift N” → “Ɲɲ”
  - Added new Alternative modes:
    - Aghwan (Caucasian Albanian), Inscriptional Parthian, Palmyrene

- Changes:

  - Tray menu: Added display of bindings for few commands.
  - Symbols 『』 moved to “RAlt LAlt LShift CapsLock On []” bind.
  - Binding “RAlt RShift N”: characters “Ɲɲ” replaced with “Ŋŋ”.
  - Submenu “Layouts” in tray now has columns for Latin, Cyrillic and Hellenic characters.
  - Variant selection for locale now moved directly to Locale.Read() method.
  - Recipe “et” of symbol “&” changed to “amp” to release “et” for symbol “Ꝫ” (Latin letter Et).
  - IPA and Math Alternative modes moved to the top of selector for faster access.

- Fixes:

  - Disabled update check error message during background update checking.
  - Fixed minor localization mistakes.
  - Fixed mistake in recipes for “ꭂ” and “ꭁ” symbols.
  - Fixed incorrect url to change log.
  - Removed erroneous tabulation in the ‱ symbol’s LaTeX command.
  - Fixed missing Shift remapping of letter-keys for keyboard layouts.
  - Fixed mistake in “Ɏ”, “Ꞑ” bindings.
  - Fixed displaying numerals of some scripts in the “Scripts” tab list.

---

### [0.1.3.2 α — 2025-07-25](https://github.com/DemerNkardaz/DSL-KeyPad/releases/tag/0.1.3.2)

- First full release of “DSL KeyPad”.

- Main features:

  - Support for inputting over 4,700 Unicode symbols.
  - Multi-layer keyboard bindings for symbol input.
    - Support for custom bindings.
  - “Composition” mode for converting character sequences into other characters.
    - Support for custom sequences.
  - “Alternative input” — additional binding sets for various writing systems.
  - “Glyph variations” — a set of modes for inputting symbol variants (A — 𝐴𝙰𝕬…).
  - TELEX/VNI-like input processor for Vietnamese (with Jarai symbols) and for Pinyin.
  - Search and insert system for symbols by their tags.
  - Internal keyboard layouts with support for custom layouts.
  - Support for modifications.

</details>
</td>
<td>
<details open lang="ru">
<summary>Русский</summary>

### [Преемник — 2026–2027](https://github.com/Lampadion)

- ЛАМПАДИОН
- Начата непосредственная разработка преемника DSL KeyPad на языке Rust. Новый проект получил название Лампадион, «факелок» (Λαμπάδῐον), и слегка отличную иконку: теперь вместо строчной греческой лямбды «λ» → прописная греческая лямбда «Λ».
- Лампадион получит куда больше возможностей и удобств по сравнению с DSL KeyPad, например, планируется реализация встроенной полной карты символов Юникода помимо курируемой библиотеки.
- Планируемые платформы: Windows и Linux, рассматривается возможность поддержки и macOS.
- Графический интерфейс строится на основе Dioxus 0.7 Desktop, но в будущем планируется переход на Dioxus 0.8 Native с рендерером Blitz. Это позволит использовать декларативный подход к построению интерфейсов, HTML-подобную разметку и SCSS для стилизации без необходимости в TS/JS, обеспечивая кроссплатформенность и переиспользуемость компонентов, например, для встраивания демонстрационного интерфейса приложения непосредственно в веб-сайт.
- Данные: Rusty Object Notation (RON) заменил формат JSON, также для данных будет применяться крейт rkyv для zero-copy (де-)сериализации, а данные релизных сборок будут встроены в бинарном формате .rkyv прямо в исполняемый файл. Это позволит существенно ускорить инициализацию и обработку данных по сравнению с DSL KeyPad. Мододелы по-прежнему смогут добавлять свои данные в «сыром виде» через .ron или даже создавать свои .rkyv бандлы данных.
- Более эффективная модель данных: реализация данных в RON также позволила достаточно хорошо переосмыслить концепцию записей, сделав её выразительнее и функциональнее, повысив читаемость и сделав местами компактнее.
- Локализация: Project Fluent (FTL) заменил формат JSON. Переход на Fluent  позволит заметно облегчить логику локализации и уменьшить объём связанного кода, получив при этом больше возможностей, чем есть у DSL KeyPad.
- Изменения для моддинга: Для модов будет внедрена поддержка Rune-скриптов с фиксированным (но обновляемым) API взаимодействия с приложением. Некоторые вещи станут автоматизированными, например, загрузка бандлов символов — их больше не придётся регистрировать через главный скрипт мода вручную. Мододелы получат возможность компилировать логику в байткод, сериализации данных в бинарный .rkyv, а сам мод поместить в контейнер.
- Курируемая библиотека символов будет только расширяться, а производительность Rust позволит рассматривать возможность поддержки крупных наборов, например, Древнеегипетских иероглифов или Шумеро-аккадской клинописи.
- Проект находится на ранней стадии разработки, по состоянию на декабрь 2026 года разрабатывается структура проекта и концепты ключевых элементов приложения.
- Первый релиз намечается на 2027-й год.

---

### [Перековка — Будущее](https://github.com/DemerNkardaz/DSL-KeyPad)

- Начат давно запланированный проект по переписи DSL KeyPad  на языке Rust. Это займёт какое-то время, включая разработку собственного языка(зачёркнуто), который будет использоваться для хранения динамических данных и реализации системы модов в DSL KeyPad(теперь это будет выполнять Rusty Object Notation + Rune). Скорее всего больших обновлений AHK-версии не последует.
- Версия на Rust будет производительнее, планируется использование веб-технологий в интерфейсе для гибкости и больших возможностей, поддержка Linux систем, расширение данных о символах, доступных напрямую из интерфейса.


---

### [0.1.7.5 α — 2026-04-25](https://github.com/DemerNkardaz/DSL-KeyPad/releases/tag/0.1.7.5)

- Добавления:
  - Для символа «Эпсилон» кириллицы (Ԑԑ) добавлена комбинация аналогичная для «Эпсилон» латиницы (L/RAlt + L/RShift + Е).
  - Добавлены новые символы кириллицы:
    - [ Ꙕꙕ ◌⃝ ◌҈ ◌҉ ◌꙰ ◌꙱ ◌꙲ ]
  - Добавлены новые прочие символы:
    - [ ⬚ ⯐ ⧺⧻ ]
  - Добавлены символы Блочных элементов.
- Изменения:
  - Символ «Обратная З» кириллицы переименован в «Эпсилон» кириллицы, но исходное название сохранено как альтернативное.
  - Символы ◌͡ и ◌͜ перемещены с комбинации «6» на комбинацию «1» для расположения нововведённых кириллических диакритических знаков на клавишах «5–0».
  - Упрощено изменение записей символов через модификации перед их регистрацией в локальной библиотеке.
- Исправления:
  - Исправлена ошибка генерации названий, из-за которой название регистра и типа символа слипались в одно слово (проблема была заметна на букве «Египтологический Йод»).
  - Исправлена вставка лишнего пробела перед вторичными именами («Ы⬚⬚(Еры с Ерем)» → «Ы⬚(Еры с Ерем)»).
  - Исправлена ошибка при генерации альтернативных названий с множественными постфиксами.
  - Исправлена неработоспособность бинда режима «Композиции» на версиях AHK 2.0.22 и выше.
  - Исправлена неработоспособность комбинаций с правым Alt на раскладках без AltGr в качестве «правого Alt».


---

### [0.1.7.4 α — 2026-02-15](https://github.com/DemerNkardaz/DSL-KeyPad/releases/tag/0.1.7.4)

- Добавления:

  - Добавлены новые символы астрологии:
    - [ ⛎︎ ]
  - Добавлены новые символы глаголицы:
    - [ ⰯⱟⰥⱕ ]
  - Добавлены новые символы эллиницы:
    - [ ϶ ]
  - Добавлены новые символы латиницы:
    - [ ꟖꟗꞚꞛꞜꞝꞞꞟ ]
  - Добавлены новые прочие символы:
    - [ ⧼⧽ ⫽ ⫻ ◌⃫ ]
  - Частично добавлены символы музыкальной нотации.
  - Для поиска в Главной панели добавлена возможность отключить интерпретацию ввода как регулярного выражения.
  - Так же добавлены опции для переключения чувствительности к регистру и выбора режима поиска в Главной панели.

- Изменения:

  - Привязки для символов тона МФА перемещены с правого Alt на левый (чтобы оставить ⟨⟩ на прежней комбинации правый Alt + 9/0).
  - Удалены длинные версии рецептов для символов Алхимии, Астрологии и Астрономии (в связи с отсутствием их уместности и нарушением концепции режима «Композиции»).
  - В главной панели теперь отображается имя символа в Юникоде в боковом превью.
  - Теперь пробел отключает текущий Альтернативный режим/Вариант глифа/TELEX-подобный режим, когда открыто соответствующее окно селектора.
  - Поиск в Главной панели теперь поддерживает поиск записей символов по самим же символам.
  - Изменены «режимы» поиска в Главной панели: начав ввод с «R: или Р:» поиск будет происходить строго по рецептам, с «K: или К:» строго по ключам (для рецептов и ключей необходимо находится в соответствующей вкладке), с «C: или С:» строго по символам.
  - Улучшена система локализации для упрощения создания языковых модификаций.

- Исправления:

  - Исправлено использование некорректных скобок в подсказке TELEX/VNI-подобного режима.

---

### [0.1.7.3 α — 2025-10-04](https://github.com/DemerNkardaz/DSL-KeyPad/releases/tag/0.1.7.3)

- Добавления:

  - Библиотека расширена до 6,300+ символов Unicode.
  - Добавлены наборы символов: Инь и Ян (☯︎); монограммы, диграммы, триграммы и гексаграммы И-Цзин; монограммы, диграммы и тетраграммы Тайсюань-Цзин; Плитки/кости Мацзян; фигуры Сянци; Плитки домино.
  - Расширен набор символов шахматных фигур.
  - Добавлены сегментированные варианты цифр, контурные варианты A-Z и цифр.
  - Добавлены новые Альтернативные режимы:
    - И-Цзин и Тайсюань-Цзин.
  - Добавлены новые символы МФА:
    - [ ˥ ˦ ˧ ˨ ˩ ꜒ ꜓ ꜔ ꜕ ꜖ ꜈ ꜉ ꜊ ꜋ ꜌ ꜍ ꜎ ꜔ ꜐ ꜑ ]
  - Добавлены новые прочие символы:
    - [ ¦ ⸨⸩ ⹉ ⹍ ⹎ ⸚ ⸛ ⸞ ⸟ ⹊  ⸜⸝ ⸌⸍ ⹕⹖ ⹗⹘ ] [ 🙶🙷🙸🙻🙺🙹 ] [ 𐆠 𐆐𐆑𐆒𐆓𐆔𐆕𐆛𐆜 ]

- Изменения:

  - При поиске тегов, если запрос не содержит пробела, теперь ищет наличие целого слова в теге перед тем, как провести остальные варианты сравнения.
  - Улучшены: генерация названий/тегов для записей символов, «Поиск» и фильтрация в главном окне.
  - Режим «Композиции» теперь одновременно принимает ввод и обычных символов, и символов из суррогатных пар.
  - Вкладки главного окна теперь имеют по два элемента списков: один для отображения всех символов, второй для отображения результатов поиска по списку (теперь не требуется повторное заполнения списка при отмены поиска).
  - Теперь клавиша «Enter» в режиме «Композиции» позволяет подтвердить любой ввод. Если рецепт не был завершён — в поле ввода окажется введённая последовательность символов.

- Исправления:

  - Исправлена ошибка в Windows 11, при которой символы привязок игнорировались режимом «Композиции».
  - Исправлена ошибка режима «Композиции», когда ввод символов «()[]+» останавливал его работу.

---

### [0.1.6.3 α — 2025-09-29](https://github.com/DemerNkardaz/DSL-KeyPad/releases/tag/0.1.6.3)

- Дополнения:

  - Библиотека расширена до 5,800+ символов Unicode.
  - Набор Алхимических, Астрологических, Астрономических символов переработан и расширен.
  - Добавлены фигуры геомантии.
  - Добавлены символы шахмат, карточных мастей и игральных карт.
  - Добавлены новые символы латиницы:
    - [ 𐞥 𐞀 ⁱ ] [ ꟱ ᶧ ᵾ ᵿ ] [ ꜣ Ꜣ ꜥ Ꜥ (Египтологические Алеф и Айн) ]
  - Добавлены новые символы МФА:
    - [ 𐞁 𐞂 ]
  - Добавлены новые прочие символы:
    - [ ⸢ ⸣ ⸤ ⸥ ] [ ꜛ ꜜ ] [ ℥ ℈ ℀ ℁ ⅍ ℅ ℆ ℄ ] [ ℣ ℟ ] [ ◌͞ ◌͟ ◌͝ ]
  - Теперь символы МФА имеют собственные вкладки со списками биндов и рецептов.
  - Добавлен класс «ModTools» с полезными методами и параметрами для создания модов.
  - Добавлена кнопка «Создать мод» в GUI модификаций.
  - Добавлена кнопка «Настройки» в GUI модификаций (требует от мододела создание собственного GUI в <Mod Class>.tools.config_editor).
  - Добавлено больше информации во вкладке «Помощь».
  - Добавлена возможность использовать отдельную preview-16.(ico|png|jpg) иконку для отображения в списке модификаций.
  - Добавлена настройка режима «Композиции» для отображения альтернативных (по отношению ко вводу) рецептов совпадающих символов (теперь по умолчанию не отображает).

- Изменения:

  - Теперь превью символов в подсказке режима композиции изменяется в зависимости от активного режима Вариации глифов.
  - Для модификаций «options.ini» заменен на «manifest.json», базовые ключи теперь хранятся в корне вместо секции «[options]».
  - Записи «Лат. прописная/строчная буква О с тильдой по середине» переименованы в «Лат. прописная/строчная буква перечёркнутая О», рецепт изменён на использование дефисо-минуса вместо тильды по середине (использование тильды по середине было ошибочно).
  - Рецепт «Лат. прописная/строчная буква открытая О» теперь использует косую черту вместо дефисо-минуса.
  - Поиск в «Панели»: совпадения тегов теперь заменяют отображаемое имя символа в первой колонке.

- Исправления:

  - Исправлено отсутствие клавиши пробела в списке биндов «Keyboard Default».
  - Исправлена ошибка с присвоением стилей символа неверному элементу интерфейса «Легенды».
  - Исправлена неверная буква в рецепте «Ӛ» (Кириллическая Шва с диезерисом): «◌̈Ӛ/Ӛ◌̈» → «◌̈Ә/Ә◌̈».
  - Исправлено неверное описание режима Вриации глифов в вкладке «Помощь».
  - Исправлена ошибка при запуске: при проверке рецептов с мульти-ссылками на записи (например, ${\m,u,l,t,i/}) раньше возникала ошибка «запись не найдена» вместо разделения мульти-ссылки для проверки каждой по отдельности.
  - Исправлена ошибка с дублированием записи во вкладке «Избранное» и ошибка, возникающая при попытке убрать запись из избранного при дублировании.
  - Исправлена ошибка с рецептом символа «Ħħ», который использовал косую черту вместо штриха.
  - Исправлена неправильная последовательность при обработке мультизаписей.
  - Исправлена критичная ошибка при запуске на Windows 11, вызванная Fonts.Validation().

---

### [0.1.5.3 α — 2025-09-11](https://github.com/DemerNkardaz/DSL-KeyPad/releases/tag/0.1.5.3)

- Дополнения:

  - Библиотека расширена до 5,500+ символов Unicode.
  - Добавлены новые символы латиницы:
    - [ ȷ ɟ ʄ ᶡ 𐞘 ]
  - Добавлены новые прочие символы:
    - [ ⸸ ⸶ ⸷ ] [ ⹀ ⹝ ⸗ ] [ ⅏ ]
  - Добавлена поддержка новых раскладок латиницы:
    - Blaze, Canary (Ortho вариант), Engrammer, Focal, Pine v4, Rain, Recurva
  - Добавлена поддержка новых раскладок кириллицы:
    - Харламак, Рулемак (2018)
  - Добавлены новые Альтернативные режимы:
    - Имперское арамейское, Манихейское, Самаритянское письмо
  - Добавлены новые Вариации глифов:
    - Региональные индикаторы, в круге, двойном круге, закрашенном круге, скобках, квадрате, закрашенном квадрате, с точкой и с запятой, теги
  - Добавлены новые настройки:
    - Селектор «скриптера»: макс. элементов на странице/макс. колонок/порог макс. колонок теперь могут быть настроены через окно настроек.
  - Добавлена функция конвертации между символами и тег-символами.
  - Добавлена информация о конвертерах во вкладку «Помощь».
  - Добавлено больше «зеркальных Shift-комбинаций» и описание их во вкладке «Помощь».
  - Расширена информация во вкладке «Помощь» о режиме ввода римских чисел.
  - Добавлена сторонняя библиотека «ToolTipOptions», позволяющая изменять вид всплывающих подсказок. https://www.autohotkey.com/boards/viewtopic.php?f=83&t=113308
  - Добавлены настройки для кастомизации режима «Композиции».

- Изменения:

  - Noto Sans и Noto Sans Symbols теперь обязательные шрифты.
  - Предложение скачать отсутствующие обязательные шрифты теперь открывает соответствующую страницу Google Fonts вместо загрузки TTF-файла с GitHub.
  - Формат записи ссылок на переменные/вызовы функций внутри строк для парсера изменены с %…% на <% … %/>.
  - Всплывающие подсказки (в том числе режима «Композиции») теперь используют шрифт «Noto Sans».
  - Изменён порядок для наборов валютных, алхимических, астрологических и других разных символов.

- Исправления:

  - Исправлена остановка режима «Композиции» с рецептами символа «?».
  - Исправлена ошибка, когда строчный символ [ ꚋ ] на самом деле был прописным [ Ꚋ ].

---

### [0.1.4.3 α — 2025-08-15](https://github.com/DemerNkardaz/DSL-KeyPad/releases/tag/0.1.4.3)

- Дополнения:

  - Библиотека расширена до 4,900+ символов Unicode.
  - Добавлены новые символы кириллицы:
    - [ Ӫ ӫ ] [ Ӿ ӿ Ѝ ѝ Ӳ ӳ ᲅ ᲆ ᲄ ᲀ ᲂ ᲃ ᲁ ҂ ]
  - Добавлены новые символы латиницы:
    - [ ᶴ ] [ Ꜩ ꜩ ] [ ꝱ ꝲ ꝳ ꝴ ꝶ ꝵ ꝷ ꝸ ] [ Ꝫ ꝫ Ꝭ ꝭ Ꝯ ꝯ ꝰ ] [ Ꝇ ꝇ ]
  - Добавлены новые прочие символы:
    - [ ₠ ]
  - Добавлена поддержка новых раскладок латиницы:
    - Workman, Halmak, Norman, стандартный/локальный вариант AZERTY, Canary, Asset, JCUKEN, Graphite, Gallium, Nerps, Sturdy, Stronk, Dhorf, PanQWERTY (Собственная), Qwickly
  - Добавлена поддержка новых раскладок кириллицы:
    - ЯШЕРТЫ
  - Добавлены новые привязки латиницы:
    - «RAlt LAlt LShift RShift N» → «Ɲɲ»
  - Добавлены новые Альтернативные режимы:
    - Агванское, Парфянское, Пальмирское письмо

- Изменения:

  - Меню трея: Добавлено отображение привязок для некоторых команд.
  - Символы 『』 перемещены на привязку «RAlt LAlt LShift CapsLock On []».
  - Привязка «RAlt RShift N»: символы «Ɲɲ» заменены на «Ŋŋ».
  - Подменю «Раскладки» в трее теперь имеет вид колонок для латиницы, кириллицы и эллиницы.
  - Выбор варианта локали теперь перенесён непосредственно в метод Locale.Read().
  - Рецепт «et» символа «&» изменён на «amp» для освобождения «et» для символа «Ꝫ» (Latin letter Et).
  - МФА и Математический Альтернативные режимы перемещены в начало селектора для более быстрого доступа.

- Исправления:

  - Отключено сообщение об ошибке проверки обновлений при фоновой проверке обновлений.
  - Исправлены мелкие ошибки локализации.
  - Исправлены ошибки в рецептах символов «ꭂ» и «ꭁ».
  - Исправлена некорректная ссылка на журнал изменений.
  - Удалена ошибочная табуляция в LaTeX-команде символа ‱.
  - Исправлены отсутствующие переназначения буквенных клавиш на Shift для клавиатурных раскладок.
  - Исправлена ошибка в привязках для ввода «Ɏ», «Ꞑ».
  - Исправлено отображение чисел некоторых письменностей в списке вкладки «Письменности».

---

### [0.1.3.2 α — 2025-07-25](https://github.com/DemerNkardaz/DSL-KeyPad/releases/tag/0.1.3.2)

- Первый полноценный релиз «DSL KeyPad».

- Основные возможности:

  - Поддержка ввода более 4 700 символов Юникода.
  - Многослойные клавиатурные привязки для ввода символов.
    - Поддержка пользовательких привязок.
  - Режим «Композиции» для конверсии последовательности символов в другой символ.
    - Поддержка пользовательских последовательностей.
  - «Альтернативный ввод» — дополнительные наборы привязок для различных форм письменности.
  - «Вариации глифа» — набор режимов для ввода вариантов символа (A — 𝐴𝙰𝕬…).
  - TELEX/VNI-подобный процессор ввода для Вьетнамского языка (с символами Джарайского) и для Пиньиня.
  - Система поиска и вставки символов по их тегам.
  - Внутренние раскладки клавиатуры с поддержкой пользовательских разметок.
  - Поддержка модификаций.

</details>
</td>
</tr>
</table>
