# 🪟 Конфигуратор пластиковых окон

Интерактивный конфигуратор окон с SVG-визуализацией. Клиент выбирает тип, размеры, профиль, стеклопакет и опции — видит окно и цену в реальном времени.

![HTML](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JS](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

## Демо

**[Открыть конфигуратор →](https://anllane.github.io/window-configurator/)**

## Возможности

- 3 типа окон: одно-, дву-, трёхстворчатое с SVG-превью
- Ввод размеров (ширина x высота) в мм
- 3 профиля: Rehau, KBE, Veka
- 3 типа стеклопакета: одно-, двухкамерный, энергосберегающий
- 5 доп. опций: москитная сетка, подоконник, откосы, монтаж, демонтаж
- SVG-визуализация окна, меняется при выборе типа
- Расчёт с учётом площади окна
- Детализация: окно + доп. опции + площадь
- Полная адаптивность

## Настройка

- Типы окон: `data-price` в `#type-opt`
- Профили: `data-price` в `#profile-opt`
- Стеклопакеты: `data-price` в `#glass-opt`
- Доп. опции: `data-price` в `.toggles`
- Размеры по умолчанию: `value` у полей `#dim-w`, `#dim-h`

## Лицензия

MIT
