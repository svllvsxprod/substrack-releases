<p align="center"><b>Русский</b> · <a href="README.en.md">English</a></p>
<p align="center"><img src="media/1.0/app.png" width="92" alt="substrack"></p>

# substrack

В одном календаре видно, что уже оплачено, сколько осталось до конца месяца и какие подписки скоро продлятся. Добавляйте связь, аренду серверов, стриминги и другие регулярные расходы. Карта и доступ к банковскому счёту не нужны.

**[Скачать APK для Android 9+](https://github.com/svllvsxprod/substrack-releases/releases/download/v1.0.15/SubsTrack-1.0.15-sideload.apk)** · [Последний релиз](https://github.com/svllvsxprod/substrack-releases/releases/latest) · [Открыть веб-версию](https://substrack.top/) · [Поддержка](https://substrack.top/support)

| Сегодня | Подписки | Расходы |
|:---:|:---:|:---:|
| ![Оплаты за месяц](media/1.0/android-today.png) | ![Сервисы и аккаунты](media/1.0/android-subscriptions.png) | ![Расходы по стоимости](media/1.0/android-expenses.png) |

| Карточка платежа | Изменение подписки | Предоплата |
|:---:|:---:|:---:|
| ![Карточка платежа](media/1.0/android-detail.png) | ![Изменение подписки](media/1.0/android-editor.png) | ![Предоплата](media/1.0/android-prepayment.png) |

## Что умеет приложение

- Показывает оплаченные, просроченные и предстоящие платежи. У нескольких подписок на один сервис могут быть разные аккаунты.
- Показывает все подписки одним списком. Сортируйте их по дате или названию, группируйте по месяцам или категориям.
- Различает оплату в конкретное число месяца, каждые 30 дней, через другой интервал и раз в год.
- Учитывает предоплату по акции. Например, 1 990 ₽ за пять месяцев попадут в расходы один раз. Обычный тариф сохранится.
- Сохраняет исходные цены. Для пересчёта в основную валюту использует ваш курс с сайта, а для остальных пар — автоматические курсы.
- Напоминает об оплате в 10 утра по вашему времени, если включить уведомления.
- Синхронизирует список между устройствами. Войдите с Apple или Google. Второй способ можно привязать в настройках уже открытого аккаунта.
- Позволяет перенести список подписок файлом JSON. История оплат в файл не входит.

## Установка и обновления

Скачайте APK из [Releases](https://github.com/svllvsxprod/substrack-releases/releases/latest), откройте файл и подтвердите установку. Если на устройстве уже есть предыдущая версия, установите новую поверх неё. При переходе с 0.1.x потребуется вручную скачать APK и войти через Google или Apple. Вход через Telegram и GitHub больше не поддерживается.

С версии 1.0.4 substrack проверяет стабильные выпуски на GitHub при каждом холодном запуске. При возврате из фона проверка повторяется через шесть часов. «Позже» скрывает предложение для этой версии на сутки. Проверить вручную можно в меню или на экране входа. После загрузки substrack сверит контрольную сумму и подпись. Android запросит подтверждение установки. Если система попросит разрешить установку из этого источника, после выбора вернитесь в приложение и нажмите «Установить».

## В браузере

[Попробуйте пример без входа](https://substrack.top/). Веб-версию можно добавить на домашний экран.

![Платежи и календарь в браузере](media/1.0/web-desktop.png)

<details><summary>iPhone, мобильный браузер и iPad</summary>

| iPhone | Мобильный браузер |
|:---:|:---:|
| ![iPhone](media/1.0/ios.png) | ![Веб](media/1.0/web-mobile.png) |

![Календарь на iPad](media/1.0/ipad.png)

</details>

Снимки сделаны на демонстрационных данных. В этом репозитории публикуются сборки Android. Оформление оплаты в трекере не списывает деньги и не продлевает услугу у поставщика.

[Экран входа](media/1.0/android-signin.png) · [Что нового](RELEASE_NOTES.md) · [Конфиденциальность](https://substrack.top/privacy) · [Условия](https://substrack.top/terms) · [Сообщить о проблеме](https://github.com/svllvsxprod/substrack-releases/issues)

<table align="center">
  <tr>
    <td align="center" width="760">
      <h3>Поддержите разработку</h3>
      <p>Поддержка помогает оплачивать сервер и выпускать новые версии substrack.</p>
      <table align="center">
        <tr>
          <td align="center" width="350"><a href="https://t.me/tribute/app?startapp=dK9j"><img src="media/support/support-tribute.svg" width="340" alt="Поддержать через Tribute" /></a></td>
          <td align="center" width="350"><a href="https://nowpayments.io/donation/svllvsx"><img src="media/support/support-nowpayments.svg" width="340" alt="Поддержать через NOWPayments" /></a></td>
        </tr>
        <tr>
          <td align="center" colspan="2"><a href="https://t.me/svllvsxprod"><img src="media/support/telegram.svg" width="340" alt="Telegram-канал svllvsxprod" /></a></td>
        </tr>
      </table>
    </td>
  </tr>
</table>
