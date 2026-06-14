# Лабораторная работа №3 — «QtWidgets. Печать графиков»

Тема: **построение и печать графиков** из разных источников данных (SQLite, JSON)
средствами `QtWidgets` + `QtCharts`. Приложение читает временной ряд, строит по
нему столбчатую или круговую диаграмму в выбранном стиле и печатает её в PDF.

Архитектура построена на **интерфейсах**, **IoC-контейнере** (внедрение
зависимостей) и схеме **MVC**: связность модулей минимальна, новый формат данных,
вид графика или стиль добавляется одной строкой в композиционном корне.

---

## Постановка задачи

### Вспомогательная часть

Реализовать чтение данных из файлов двух форматов и приведение их к единому
внутреннему представлению (временной ряд «метка → значение»).

### Основная часть

1. Прочитать данные из выбранного файла (SQLite или JSON).
2. Построить по ним график одного из видов: **столбчатый (Bar)** или
   **круговой (Pie)**.
3. Применить выбранный стиль оформления: **цветной** или **чёрно-белый**.
4. Напечатать готовый график в **PDF**.

---

## Часть №1. Форматы входных данных

Любой источник приводится к единому виду — `Series` (имя ряда + набор точек
`ChartPoint { label, value }`).

### SQLite

Таблица с двумя колонками `[Time, Value]`. В одном файле может быть несколько
таблиц — пользователь выбирает нужную (`источник = "путь|таблица"`).

### JSON

Поддерживаются два варианта одного формата `[дата, значение]`:

```jsonc
// 1) массив точек
[ { "date": "01.01.2024", "value": 1.0 }, ... ]

// 2) объект ряда
{ "name": "Ряд", "points": [ { "date": "01.01.2024", "value": 1.0 } ] }
```

Длинные ряды (> 50 точек) автоматически агрегируются по префиксу метки
(группировка по месяцам `MM.YYYY` / годам `YYYY` со средним в группе) —
см. `data/Aggregator`.

---

## Предлагаемое решение

### Зависимости

| Компонент | Версия / модуль                                  |
| --------- | ------------------------------------------------ |
| Язык      | C++17                                            |
| Фреймворк | Qt 5: `core gui widgets charts sql printsupport` |
| Сборка    | `qmake` (`Lab3_PrintChart.pro`) / Qt Creator     |

### Сборка и запуск

Через Qt Creator: открыть `Lab3_PrintChart.pro` и запустить.

Из консоли:

```bash
mkdir -p build && cd build
qmake ../Lab3_PrintChart.pro
make
./Lab3_PrintChart
```

---

## Документация (UML)

### Данные и парсеры

```mermaid
classDiagram
    class ChartPoint {
        +QString label
        +double value
    }
    class Series {
        +QString name
        +QVector~ChartPoint~ points
    }
    class IDataReader {
        <<interface>>
        +extensions() QStringList
        +canRead(filePath) bool
        +listSubSources(filePath) QStringList
        +read(source) Series
    }
    class JsonDataReader
    class SqliteDataReader
    class IReaderRegistry {
        <<interface>>
        +readerFor(filePath) IDataReader
        +supportedExtensions() QStringList
    }
    class ReaderRegistry

    Series o-- ChartPoint
    IDataReader <|.. JsonDataReader
    IDataReader <|.. SqliteDataReader
    IReaderRegistry <|.. ReaderRegistry
    ReaderRegistry o-- IDataReader
    IDataReader ..> Series
```

### Доступ к БД

```mermaid
classDiagram
    class IDatabaseManager {
        <<interface>>
        +tables(dbPath) QStringList
        +readSeries(dbPath, table, labelCol, valueCol) QVector~ChartPoint~
    }
    class SqliteDatabaseManager
    class SqliteDataReader

    IDatabaseManager <|.. SqliteDatabaseManager
    SqliteDataReader o-- IDatabaseManager : внедрение зависимости
```

### Графики и стили

```mermaid
classDiagram
    class IPalette {
        <<interface>>
        +colorFor(index, total) QColor
    }
    class IChartBuilder {
        <<interface>>
        +build(data, palette) QChart
    }
    class IChartStyle {
        <<interface>>
        +apply(chart) void
    }
    class BarChartBuilder
    class PieChartBuilder
    class ColorChartStyle
    class GrayChartStyle

    IChartBuilder <|.. BarChartBuilder
    IChartBuilder <|.. PieChartBuilder
    IPalette <|-- IChartStyle
    IChartStyle <|.. ColorChartStyle
    IChartStyle <|.. GrayChartStyle
    IChartBuilder ..> IPalette
```

### Печать и IoC

```mermaid
classDiagram
    class IChartPrinter {
        <<interface>>
        +print(view, filePath, grayscale) bool
    }
    class PdfChartPrinter
    class IocContainer {
        +RegisterFactory()
        +RegisterFunctor()
        +RegisterInstance()
        +GetObject() T
    }

    IChartPrinter <|.. PdfChartPrinter
```

### GUI (MVC)

```mermaid
classDiagram
    class ChartModel {
        +setSource(source)
        +setChartType(name)
        +setGrayscale(grayscale)
        +chartReady(chart) signal
        +errorOccurred(message) signal
    }
    class MainWindow {
        +displayChart(chart) slot
        +showError(message) slot
    }

    ChartModel o-- IReaderRegistry
    ChartModel o-- IChartBuilder
    ChartModel o-- IChartStyle
    MainWindow o-- ChartModel
    MainWindow o-- IChartPrinter
```

---

## Взаимодействие сигнал-слот

Отдельного контроллера в схеме нет — его роль выполняют сигнал-слотовые
соединения между `MainWindow` (View) и `ChartModel` (Model).

```mermaid
flowchart LR
    subgraph View [MainWindow]
        FS[выбор файла]
        CT[выбор типа графика]
        GR[чекбокс ч/б]
        PR[кнопка Печать]
        DISP[displayChart / showError]
    end
    subgraph Model [ChartModel]
        SS[setSource]
        SCT[setChartType]
        SG[setGrayscale]
        RDY[chartReady / errorOccurred]
    end
    FS -- сигнал --> SS
    CT -- сигнал --> SCT
    GR -- сигнал --> SG
    RDY -- сигнал --> DISP
    PR --> Printer[IChartPrinter]
```

| Отправитель (signal)        | Получатель (slot)          | Назначение                   |
| --------------------------- | -------------------------- | ---------------------------- |
| `MainWindow` выбор файла    | `ChartModel::setSource`    | загрузить источник           |
| `MainWindow` список типов   | `ChartModel::setChartType` | сменить вид графика          |
| `MainWindow` чекбокс ч/б    | `ChartModel::setGrayscale` | переключить стиль            |
| `ChartModel::chartReady`    | `MainWindow::displayChart` | показать готовый график      |
| `ChartModel::errorOccurred` | `MainWindow::showError`    | показать сообщение об ошибке |

---

## Тестирование

| №   | Сценарий                                  | Ожидаемый результат                     |
| --- | ----------------------------------------- | --------------------------------------- |
| 1   | Открыть валидный JSON-массив точек        | Построен график                         |
| 2   | Открыть валидный JSON-объект ряда         | Построен график                         |
| 3   | Открыть SQLite с одной таблицей           | Построен график                         |
| 4   | Открыть SQLite с несколькими таблицами    | Предложен выбор таблицы                 |
| 5   | Переключить тип графика Bar → Pie         | График перестроен                       |
| 6   | Включить чёрно-белый стиль                | График перекрашен в градации серого     |
| 7   | Печать графика в PDF (цветной)            | Создан PDF-файл                         |
| 8   | Печать графика в PDF (ч/б)                | Создан PDF в оттенках серого            |
| 9   | Открыть ряд > 50 точек                    | Сработала агрегация по месяцам          |
| 10  | Открыть пустой файл                       | Сообщение об ошибке, без падения        |
| 11  | Открыть JSON с битым синтаксисом          | Сообщение об ошибке                     |
| 12  | Открыть файл неподдерживаемого расширения | Читатель не найден, сообщение об ошибке |
| 13  | Открыть SQLite без подходящих колонок     | Пустой ряд, сообщение об ошибке         |
| 14  | Печать без построенного графика           | Действие недоступно / сообщение         |
