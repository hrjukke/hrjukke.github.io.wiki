# Курсовая работа

## Лабораторная работа 4
<br> **Тема ВКР:** разработка информационного обеспечения систем технической поддержки программных продуктов
<br> **Объект исследований:** системы технической поддержки программных продуктов
<br> **Предмет исследований:** процессы систем технической поддержки программных продуктов

**Процессы верхнего уровня:
<br> **А0** Деятельность технической поддержки программных продуктов
<br> **А1** Управлять технической поддержкой
<br> **А2** Назначать сотрудников
<br> **А3** Обрабатывать заявки
<br> **А4** Оценка сотрудников

<br> **Точка зрения:** начальник технической поддержки
<br> **Цель моделирования:** повышение качества процессов технической поддержки программных продуктов на основе разработки специального информационного обеспечения.

<br> **Создание контекстной диаграммы уровня А0 с 4 блоками**
<br> Ветка А0:
![](https://github.com/hrjukke/hrjukke.github.io/blob/master/b-0.png)
![](https://github.com/hrjukke/hrjukke.github.io/blob/master/b0.1png)
<br> <i>Прим.: под средствами информационной поддержки 
понимается несколько средств: система servicedesk и СУБД для анализа заявок.</i>
<br> **Декомпозиция автоматизируемых блоков до уровня, прямо сопоставляемого с программными модулями**
<br> <i>Прим.: для удобства, блоки, в дальнейшей декомпозируемые на DFD, выделены розовым.</i>

<br> Ветка А1:
![](https://github.com/hrjukke/hrjukke.github.io/blob/master/b1.png)

<br> Ветка А2:
![](https://github.com/hrjukke/hrjukke.github.io/blob/master/b2.png)

<br> Ветка А3:
![](https://github.com/hrjukke/hrjukke.github.io/blob/master/b3.png)

<br> Ветка А4:
![](https://github.com/hrjukke/hrjukke.github.io/blob/master/b4.png)

<br> Ветка А32:
![](https://github.com/hrjukke/hrjukke.github.io/blob/master/b32.png)

Лабораторная работа 5

<br> Определение основных средств автоматизации:
* Определение конфигурации технических средств (рабочие станции, серверы, другое оборудование) - Рабочие станции (ПК), сервер.
* Определение конфигурации программных средств (одноуровневые, многоуровневые, встроенные, распределенные) - для анализа заявок корпоративная СУБД (архитектура клиент-сервер), для работы с заявками servicedesk в форме веб-сайта.
* Определение допустимых видов хранилищ и их размещения - ПО на сервере, память на рабочих станциях.

<br> Декомпозиция всех автоматизируемых блоков до DFD

<br> DFD для блока А31:
<br> <i>Прим.: БД: Заявки SD - база данных заявок системы servicedesk, чтение данных из которой и запись этих данных в базу данных для анализа заявок БД:Заявки происходит в DFD для блока А33.</i>
![](https://github.com/hrjukke/hrjukke.github.io/blob/master/d31.png)

<br> DFD для блока А321:
![](https://github.com/hrjukke/hrjukke.github.io/blob/master/d321.png)

<br> DFD для блока А322:
![](https://github.com/hrjukke/hrjukke.github.io/blob/master/d322.png)

<br> DFD для блока А324:
![](https://github.com/hrjukke/hrjukke.github.io/blob/master/b324_2.png)

<br> DFD для блока А33:
![](https://github.com/hrjukke/hrjukke.github.io/blob/master/d33.png)

<br> DFD для блока А41:
![](https://github.com/hrjukke/hrjukke.github.io/blob/master/d41.png)

* Определение типа каждого блока в DFD (экранная форма, печатная форма, модуль обработки)

* Определение типа каждого хранилища в DFD (файл, таблица БД, структура в памяти, внешний сервис) - БД.


## Лабораторная работа 6

<br> ERD для всех потоков: [Код](https://github.com/hrjukke/hrjukke.github.io/blob/master/dp) 
![](https://github.com/hrjukke/hrjukke.github.io/blob/master/ppmatinf.png)
Код
<br> ERD для всех ролей: [Код](https://github.com/hrjukke/hrjukke.github.io/blob/master/dr) 
![](https://github.com/hrjukke/hrjukke.github.io/blob/master/roles.png)

<br> ERD для всех модулей: [Код 1](https://github.com/hrjukke/hrjukke.github.io/blob/master/dm1) [Код 2](https://github.com/hrjukke/hrjukke.github.io/blob/master/dm2) 
![](https://github.com/hrjukke/hrjukke.github.io/blob/master/1-6.png)
![](https://github.com/hrjukke/hrjukke.github.io/blob/master/7-14.png)

