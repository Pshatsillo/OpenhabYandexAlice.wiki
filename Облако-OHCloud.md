Инструкция как подключиться к https://ohcloud.ru

В Openhab Market скачиваем последнюю версию, регистрируемся в облаке  https://ohcloud.ru/, устанавливаем его как основное
В Умном Доме Яндекс находим навык OH Cloud

## Работа с Openhab

1. Добавляем в желаемый Item Non-Semantic Tags - Yandex, обновляем приложение "Умный дом" Яндекса
2. Тип устройства определяется по Semantic Class, [Устройства Алисы](https://yandex.ru/dev/dialogs/smart-home/doc/concepts/device-types.html)

| OpenHab tag/item                     | Yandex                                                                     |  Describe   |
|--------------------------------------|----------------------------------------------------------------------------|-----|
| (Semantic)Lightbulb                  | devices.types.light                                                        |   Лампочка, светильник, ночник, люстра  |
| (Semantic)PowerOutlet                | devices.types.socket                                                       |  Розетка   |
| (Item no tag)Switch                  | devices.types.switch                                                       |  Выключатель   |
| (Item) Number (Semantic) Temperature | devices.types.sensor/ devices.properties.float/ temperature                |  Отображение показаний температуры   |
| (Item) Number (Semantic) Humidity    | devices.types.sensor/ devices.properties.float/           humidity         |  Отображение показаний влажности.   |
| (Item) Number (Semantic) CO2         | devices.types.sensor/ devices.properties.float/           co2_level        |   Отображение показаний уровня углекислого газа.|
| (Item) Color                         | devices.types.light/ devices.capabilities.color_setting                    |  Управление цветом для светящихся элементов в устройстве   |
| (Item) Dimmer                        | devices.types.light/                            devices.capabilities.range |  Изменение яркости световых элементов.   |
| (Item) RolleRshutter                 |   devices.types.openable.curtain                                                   |  Шторы, жалюзи.   |
| (Item) Contact Тэги (Door, BackDoor, Blinds, Window, GarageDoor, FrontDoor, CellarDoor, SideDoor )|   devices.types.sensor.open                                                   |  Датчик открытия.   |

## **Составные устройства**


1. Создаём Item Group и в тэге указываем что за устройство, исходя из [списка](https://yandex.ru/dev/dialogs/smart-home/doc/concepts/device-types.html)
2. Добавляем нужные нам Items, указываем нужные тэги.
   * Тэги указываем по [умениям](https://yandex.ru/dev/dialogs/smart-home/doc/concepts/capability-types.html) или [свойствам](https://yandex.ru/dev/dialogs/smart-home/doc/concepts/properties-types.html)
   * Если тэгов нет, то будут применяться свойства по умолчанию, а Number будет применять в качестве настроек [свойства](https://yandex.ru/dev/dialogs/smart-home/doc/concepts/float.html) float
   * [режимы](https://yandex.ru/dev/dialogs/smart-home/doc/concepts/mode-instance-modes.html) работы реализованы до американо, если нужно добавить какие-то свяжитесь со мной

## Пример

Предположим, что мы хотим создать термостат, для регулировки температуры.
   * Первый шаг: Создаём группу, добавляем тег Yandex и тип нашего устройства. Оно будет `devices.types.thermostat`, но отсюда нужна только последняя часть, `thermostat`

![step1](https://github.com/Pshatsillo/OpenhabYandexAlice/assets/10221853/fa1b224a-8b8c-4dec-be15-1bdaf457e52e)
   * Второй шаг: добавляем регулятор температуры, датчик температуры, выключатель батарей
> В группу можно добавить множество устройств, но они должны быть в одном экземпляре. Так, например, невозможно добавить в один термостат два датчика температуры и влажности, учитываем это. 

![step2](https://github.com/Pshatsillo/OpenhabYandexAlice/assets/10221853/6ecad05a-5a44-4fb3-b282-90dd0bc8c38b)
    
* Третий шаг: настройка устройств внутри группы.
Теперь нам нужно обозначить, какой item соответствует какому датчику. 
Switch определится автоматически, а вот с остальными нужно разобраться. 
Итак: 
Item **температура**. 
    * Нажимаем на него, далее в правом верхнем углу edit.
    * По ссылке на устройство "Термостат" (https://yandex.ru/dev/dialogs/smart-home/doc/concepts/device-type-thermostat.html) понимаем, что датчики в Алисе определяются свойством [devices.properties.float](https://yandex.ru/dev/dialogs/smart-home/doc/concepts/float.html)
    * Добавляем тег **temperature** и **float**, сохраняем

    * ![step3](https://github.com/Pshatsillo/OpenhabYandexAlice/assets/10221853/7847dfdf-1e32-43fb-b359-364162d8b90a)
    
    * Влажность делаем по аналогии, **float**, [humidity](https://yandex.ru/dev/dialogs/smart-home/doc/concepts/float-instance.html#float-instance__humidity)
    * Теперь нужно настроить регулировку температуры. По версии Яндекс это у нас [Умение](https://yandex.ru/dev/dialogs/smart-home/doc/concepts/capability-types.html) (**range**), и так же температура (**temperature**). Ставим теги, сохраняем
    * ![Step4](https://github.com/Pshatsillo/OpenhabYandexAlice/assets/10221853/293992fb-6d8e-448a-be85-fd1edbb17424)
* Готово. Можно обновлять список устройств в Алисе

