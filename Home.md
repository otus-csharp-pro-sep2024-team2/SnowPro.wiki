# Полезные ссылки
## Внутри проекта
 - [[Глоссарий]]
 - [[Протоколы созвонов (Meeting Minutes)]]
 - [Backlog задач](https://github.com/orgs/otus-csharp-pro-sep2024-team2/projects/1/views/1)

## Внешние ссылки
 - [refactoring-guru](https://refactoring.guru/) - полезные советы  по рефакторингу кода (работает только под vpn)
 - [Гайд по Docker](https://badtry.net/docker-tutorial-dlia-novichkov-rassmatrivaiem-docker-tak-iesli-by-on-byl-ighrovoi-pristavkoi/) - рекомендация от Павла Нилова (вел ретро 2)


***


# Проектирование
## Требования к проекту
1. База данных
2. Асинхронность
3. Многопоточность
4. Шаблоны проектирования
5. Общение с микросервисом по RabbitMQ

## Выбор темы проекта, описание проекта
 - [[Агрегирующее описание видения проекта]]
 - [[UseCase диаграмма системы]]

## Планирование сервисов
|Тип|                       Сервис                         | Ответственный|Приоритет|Описание|UseCase диаграмма|ER-диаграмма|Диаграмма классов|
|---|                --------------------------                            |     ----     |   ---   |   ---   |     ---         | ---| --- |
|Тех|   [[UserIdentityService\|Сервис. Технический. UserIdentityService]]  |     Гузель   |    1    |    ✔   |       n/a       |
|Тех|   [[NotificationService\|Сервис. Технический. NotificationService]]  |    Вика      |    2    |    ✔   |       n/a       |
|Тех|          [[MediaService\|Сервис. Технический. MediaService]]         |  Таня        |    2    |    ✔   |       ✔(n/a)       |
|Биз|          [[ScheduleService\|Сервис. Бизнес. ScheduleService]]        |  Максим      |    1    |    ✔   |       ✔         |✔   |
|Биз|          [[ProfileService\|Сервис. Бизнес. ProfileService]]          | Таня         |    1    |    ✔   |       ✔         |✔   |    ✔   
|Биз|           [[LessonService\|Сервис. Бизнес. LessonService]]           |      Саша    |    1    |    ✔   |       ✔         |✔   |    ✔
|Биз|   [[ClientReviewService\|Сервис. Бизнес. ClientReviewService]]       |   Максим     |    2    |    ✔   |       ✔         |✔   |
|Биз|     [[SubscriptionService\|Сервис. Бизнес. SubscriptionService]]     |      Вика    |    2    |    ✔   |       ✔         |
|Биз| [[SlopeInformationService\|Сервис. Бизнес. SlopeInformationService]] |      Гузель  |    3    |    ✔   |                |

