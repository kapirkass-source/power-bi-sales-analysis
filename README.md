# Sales Analysis | Анализ продаж

[English](#english) · [Русский](#русский)

## English

### Project overview
An interactive Power BI report developed during the IT Career Hub Data Analytics training program. The project explores sales performance, profitability, product categories, customer segments and shipping performance.

**Tools:** Power BI Desktop, Power Query, DAX, Excel.

### 1. Sales Report
![Sales Report](sales_screeenshots/sales_screenshots_1.png)

Revenue, profit, average order value (AVG_Check), return on sales (ROS), monthly profit compared with the same period last year, and market-level performance.

### 2. Product Analysis
![Product Analysis](sales_screeenshots/sales_screenshots_2.png)

Profit by product subcategory, top subcategories and monthly trends with a switch between orders, profit and sales.

### 3. Customer Analysis
![Customer Analysis](sales_screeenshots/sales_screenshots_3.png)

Customer order-frequency groups, leading customers by sales, segment distribution, geographic visualization and age groups.

### 4. Shipping Analysis
![Shipping Analysis](sales_screeenshots/sales_screenshots_4.png)

Order decomposition tree, regional shipping costs, average shipping duration and quarterly trends.

### Key findings
The screenshots show the 2013 selection, with all months and segments selected.

| Metric | Reported value |
|---|---:|
| Sales | €2,597,035.8 |
| Profit | 298,344.9 |
| Average check | €487.7 |
| Return on sales | 11.49% |
| Average shipping cost | €26.0 |
| Average shipping duration | 4.00 |

- Asia Pacific leads in sales, while Europe leads in profit among the displayed markets.
- Technology contributes the highest category profit (approximately 144K).
- Copiers lead subcategory profit (approximately €52K), while Tables show a negative result.
- Southern Asia has the highest displayed average shipping cost (€38.1), compared with €6.5 in Central Asia.

These observations are based on the displayed report; the underlying DAX calculations have not been independently audited.

### Data model
![Data model](sales_screeenshots/sales_screenshots_data_model.png)

The model includes an Orders fact table, Customers, Products, Locations, Calendar and Returns tables, relationships, auxiliary analytical tables and dedicated DAX measure tables for sales, profit, orders, average check and ROS.

### Files and instructions
- [Power BI report](sales.pbix)
- [Source datasets](data_sales/)
- [Screenshots](sales_screeenshots/)

Download the PBIX file and open it in Power BI Desktop. To refresh the data, download the Excel sources and update the Power Query source paths if necessary. Map visuals may require enabling them in Power BI Desktop security settings.

Source datasets were provided by IT Career Hub for training. Publication was authorized by the school.

---

## Русский

### О проекте
Интерактивный отчёт Power BI, выполненный в рамках обучения аналитике данных в IT Career Hub. Цель проекта — анализ продаж, прибыльности, товарного ассортимента, клиентских сегментов и логистики.

**Инструменты:** Power BI Desktop, Power Query, DAX, Excel.

### Страницы отчёта
- [Sales Report](sales_screeenshots/sales_screenshots_1.png) — продажи, прибыль, средний чек, рентабельность продаж, сравнение прибыли с аналогичным периодом прошлого года и анализ рынков.
- [Product Analysis](sales_screeenshots/sales_screenshots_2.png) — прибыль по подкатегориям, лидирующие подкатегории, динамика заказов, прибыли и продаж.
- [Customer Analysis](sales_screeenshots/sales_screenshots_3.png) — группировка клиентов по частоте заказов, лидеры по продажам, сегменты, география и возрастные группы.
- [Shipping Analysis](sales_screeenshots/sales_screenshots_4.png) — дерево декомпозиции заказов, средняя стоимость и продолжительность доставки по регионам, квартальная динамика.

### Основные результаты
На скриншотах выбран 2013 год, все месяцы и сегменты.

| Показатель | Значение отчёта |
|---|---:|
| Продажи | 2 597 035,8 € |
| Прибыль | 298 344,9 |
| Средний чек | 487,7 € |
| Рентабельность продаж (ROS) | 11,49% |
| Средняя стоимость доставки | 26,0 € |
| Средняя продолжительность доставки | 4,00 |

- Азиатско-Тихоокеанский регион лидирует по продажам, Европа — по прибыли среди представленных рынков.
- Категория Technology формирует наибольшую прибыль (около 144 тыс.).
- Копировальная техника лидирует по прибыли среди подкатегорий (около 52 тыс. евро), а подкатегория Tables показывает отрицательный результат.
- Средняя стоимость доставки в Южной Азии составляет 38,1 евро против 6,5 евро в Центральной Азии.

Выводы основаны на отображаемых показателях отчёта; независимый аудит DAX-расчётов не проводился.

### Модель данных
[Посмотреть модель данных](sales_screeenshots/sales_screenshots_data_model.png)

Модель включает таблицу фактов Orders, таблицы Customers, Products, Locations, Calendar и Returns, связи между таблицами, вспомогательные аналитические таблицы и отдельные таблицы DAX-мер для продаж, прибыли, заказов, среднего чека и ROS.

### Файлы и запуск
- [Отчёт Power BI](sales.pbix)
- [Исходные данные](data_sales/)
- [Скриншоты](sales_screeenshots/)

Скачайте PBIX и откройте в Power BI Desktop. Для обновления данных скачайте Excel-файлы и при необходимости измените пути к источникам в Power Query. Для отображения карт может потребоваться разрешить соответствующие визуализации в настройках безопасности Power BI Desktop.

Исходные данные предоставлены IT Career Hub в рамках обучения. Публикация разрешена школой.
