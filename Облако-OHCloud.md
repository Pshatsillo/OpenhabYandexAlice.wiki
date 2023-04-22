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

## **Составные устройства**


1. Создаём Item Group и в тэге указываем что за устройство, исходя из [списка](https://yandex.ru/dev/dialogs/smart-home/doc/concepts/device-types.html)
2. Добавляем нужные нам Items, указываем нужные тэги.
   * Тэги указываем по [умениям](https://yandex.ru/dev/dialogs/smart-home/doc/concepts/capability-types.html) или [свойствам](https://yandex.ru/dev/dialogs/smart-home/doc/concepts/properties-types.html)
   * Если тэгов нет, то будут применяться свойства по умолчанию, а Number будет применять в качестве настроек [свойства](https://yandex.ru/dev/dialogs/smart-home/doc/concepts/float.html) float
   * [режимы](https://yandex.ru/dev/dialogs/smart-home/doc/concepts/mode-instance-modes.html) работы реализованы до американо, если нужно добавить какие-то свяжитесь со мной