Welcome to the SnowPro wiki!

***
# Деление на сервисы
**Цель** -  Разбить на сервисы и распределить между участниками
|Тип|                               Сервис                                 | Ответственный|Приоритет|
|---|                --------------------------                            |     ----     |   ---   |
|Тех|   [[UserIdentityService\|Сервис. Технический. UserIdentityService]]  |     Гузель   |    1    |
|Тех|   [[NotificationService\|Сервис. Технический. NotificationService]]  |    Вика      |    2    |
|Тех|          [[MediaService\|Сервис. Технический. MediaService]]         |  Таня        |    2    |
|Биз|          [[ScheduleService\|Сервис. Бизнес. ScheduleService]]        |  Максим      |    1    |
|Биз|          [[ProfileService\|Сервис. Бизнес. ProfileService]]          | Таня         |    1    |
|Биз|           [[LessonService\|Сервис. Бизнес. LessonService]]           |      Саша    |    1    |
|Биз|   [[ClientReviewService\|Сервис. Бизнес. ClientReviewService]]       |   Максим     |    2    |
|Биз|     [[SubscriptionService\|Сервис. Бизнес. SubscriptionService]]     |      Вика    |    2    |
|Биз| [[SlopeInformationService\|Сервис. Бизнес. SlopeInformationService]] |      Максим  |    3    |

Необходимый минимум
1. База данных
2. Асинхронность
3. Многопоточность
4. Шаблоны проектирования
5. Общение с микросервисом по RabbitMQ