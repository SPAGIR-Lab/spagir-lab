<p align="center">
  <img src="./assets/overview.jpg" alt="SPAGIR Lab — Интерактивная химическая лаборатория" width="100%" />
</p>

# SPAGIR Lab — Открытая документация, наборы SMILES и трекер обратной связи

[English (README.md)](./README.md) | **Русский**

**SPAGIR Lab** ([https://lab.spagir.com/ru](https://lab.spagir.com/ru)) — бесплатная веб-платформа по химии и десктопная 3D-лаборатория на едином расчётном ядре **SimCore 5.6** (с интеграцией **PHREEQC**, **UNIFAC**, **RDKit** и **SpagirRetro v5**).

Этот публичный репозиторий — открытая витрина проекта: здесь лежат описание расчётных моделей и их честных ограничений, готовые подборки SMILES и стоков реагентов для учёбы и экспериментов, а также открытые **Issues** для химиков, студентов и преподавателей.

---

## Разделы платформы (работают прямо в браузере)

1. **ИИ-ретросинтез (`SpagirRetro v5`)** — [lab.spagir.com/ru/retrosynthesis](https://lab.spagir.com/ru/retrosynthesis)
   Многостадийные деревья синтеза от доступного или пользовательского сырья (`.smi` / `.csv`), обратная проверка `SpagirNet v5.2` + `SimCore`, ручной выбор разрываемых и защищаемых связей, расчёт BOM, атомной экономии, PMI и экспорт в `PDF`, `DOCX`, `CSV`, `JSON`.
2. **2D / 3D-конструктор молекул и орбитали** — [lab.spagir.com/ru/constructor](https://lab.spagir.com/ru/constructor)
   Скелетный редактор, импорт SMILES, 3D-конформеры RDKit MMFF94, квантовые орбитали HOMO/LUMO, ESP-карты, симулятор 3D-столкновений молекул и экспорт в `SDF`, `PDB`, `XYZ`, `ORCA`, `GLB`, `OBJ`, `STL`, `PDF`, `DOCX`.
3. **Химический реактор (Синтез, равновесия, кинетика)** — [lab.spagir.com/ru/sandbox](https://lab.spagir.com/ru/sandbox) · [Каталог из 3 062 примеров реакций](https://lab.spagir.com/ru/sandbox/reactions)
   Водные равновесия, pH и осадки через **PHREEQC**, кипение неидеальных смесей через **UNIFAC**, кинетические кривые, титрование, адиабатический ΔT и выгрузка лабораторных отчётов. В ядре **42 693** расчётных вещества и **65 246** реакций.
4. **Справочник веществ (1,74 млн соединений)** — [lab.spagir.com/ru/substances](https://lab.spagir.com/ru/substances)
   Поиск по названию, формуле, CAS, InChIKey и SMILES: 3D-модели, температуры плавления и кипения, pKa, растворимость, классы опасности GHS и связанные реакции.
5. **Таблица Менделеева** — [lab.spagir.com/ru/periodic-table](https://lab.spagir.com/ru/periodic-table)
   Все 118 элементов с 3D-орбиталями, электронными оболочками, изотопами и спектрами испускания.
6. **Интерактивный учебный курс** — [lab.spagir.com/ru/learn](https://lab.spagir.com/ru/learn)
   **34 раздела и 171 урок** (от школьной программы до вузовской органики и физхимии) с живыми опытами и 538 задачами с проверкой.

---

## Что лежит в этом репозитории

- [`examples/smiles/common_pharmaceuticals.smi`](./examples/smiles/common_pharmaceuticals.smi) — подборка SMILES популярных фармсубстанций и природных соединений для тестов в Конструкторе и Ретросинтезе.
- [`examples/smiles/retrosynthesis_starter_stock.csv`](./examples/smiles/retrosynthesis_starter_stock.csv) — готовый базовый сток реагентов (`.csv`), который можно загрузить в `/ru/retrosynthesis`.
- [`examples/smiles/teaching_organic_sets.smi`](./examples/smiles/teaching_organic_sets.smi) — учебный набор молекул по функциональным группам и изомерии для семинаров и практикумов.
- [`docs/MODELS_AND_LIMITATIONS.md`](./docs/MODELS_AND_LIMITATIONS.md) — какие расчётные модели используются под капотом и какие ограничения есть сейчас.
- [`CONTRIBUTING.md`](./CONTRIBUTING.md) — как сообщить о расхождении расчёта, предложить реакцию или подключить учебную группу.

---

## Преподавателям, вузам и исследователям

Если вы ведёте курс химии, готовите лабораторные практикумы или хотите погонять платформу на реальных задачах — открывайте Issue в этом репозитории или пишите напрямую:
- Страница для партнёров, школ и вузов: [https://lab.spagir.com/ru/partners](https://lab.spagir.com/ru/partners)
- Telegram: [@spagir_info](https://t.me/spagir_info)
