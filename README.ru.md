<div align="center">

<a href="https://github.com/oviron/morphe-google-photos"><img src="https://raw.githubusercontent.com/oviron/oviron/main/brand/banner-morphe-google-photos.jpg" alt="Morphe Google Photos: патчи Morphe для Google Фото" width="100%"></a>

[English](README.md) · **Русский**

<p>
  <a href="https://github.com/oviron/morphe-google-photos/releases/latest"><img src="https://img.shields.io/github/v/release/oviron/morphe-google-photos?style=flat-square&color=3DDC84" alt="Последний релиз"></a>
  <a href="https://github.com/oviron/morphe-google-photos/actions/workflows/build.yml"><img src="https://img.shields.io/github/actions/workflow/status/oviron/morphe-google-photos/build.yml?branch=main&style=flat-square&label=build" alt="Состояние сборки"></a>
  <img src="https://img.shields.io/badge/Google_Photos-8.3.0_%7C_8.4.0-162B3D?style=flat-square" alt="Google Фото 8.3.0 и 8.4.0">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0-2B6CB0?style=flat-square" alt="Лицензия GPL-3.0"></a>
</p>

</div>

# Morphe Google Photos (MGP)

Набор патчей Morphe для **Google Фото** (`com.google.android.apps.photos`) на основе [RookieEnough/De-Vanced](https://github.com/RookieEnough/De-Vanced). Патчи работают без root через MicroG, выдают телефон за Pixel ради безлимитной загрузки в облако, возвращают выбор папок для автозагрузки, добавляют инструменты для массовой работы с медиатекой, чёрную тему и экран настроек Morphe внутри приложения.

**Статус:** продолжение заброшенного проекта. Автор перевёл [Akash-Sriram/morphe-google-photos](https://github.com/Akash-Sriram/morphe-google-photos) в архив на версии `v1.20.0`, этот репозиторий продолжает разработку с неё. Проект не связан с Google и командой Morphe. Автор оригинала советует также [kasimeka/morphe-patches](https://github.com/kasimeka/morphe-patches) и [k4z3x0r/kazexor-patches](https://github.com/k4z3x0r/kazexor-patches).

Что изменилось после `v1.20.0` (подробнее - в [CHANGELOG.md](CHANGELOG.md), на английском):

- работа с Morphe MicroG 8 (`app.morphe.android.gms`);
- исправления Toolkit для Google Фото 8.4.0: перенос в корзину и запуск загрузки;
- Safe Offload отправляет оригинал в корзину только после загрузки полной копии, если она всё ещё на месте, и останавливается, если нажать паузу или отмену;
- восстановление, снятие защиты и удаление из альбома затрагивают только выбранные фото.

## Установка

1. Поставьте на телефон [Morphe Manager](https://github.com/MorpheApp/morphe-manager) и [Morphe MicroG 8](https://github.com/MorpheApp/MicroG-RE/releases/latest).
2. В Morphe Manager откройте **Sources**, нажмите **+** и на вкладке **Remote** добавьте адрес ниже или откройте на телефоне [ссылку для добавления](https://morphe.software/add-source?github=oviron/morphe-google-photos):
   ```
   github.com/oviron/morphe-google-photos
   ```
3. Не включайте для этого источника **Pre-release patches**: в ветке `dev` лежат старые сборки исходного проекта.
4. Пропатчите Google Фото `8.3.0.1032258758` (рекомендуемая версия) и установите результат. С именем пакета по умолчанию приложение ставится рядом с обычным как `app.morphe.android.apps.photos`.

Для `8.4.0.1038368332` (экспериментальная версия) скачайте `patches-<версия>.mpp` из [релизов](https://github.com/oviron/morphe-google-photos/releases/latest), добавьте файл как локальный источник и включите для него **Experimental app versions**.

## Обновление и удаление

Morphe Manager обновляет патчи из этого источника; чтобы получить их, пропатчите приложение заново. Чтобы всё убрать, удалите пропатченное приложение и источник в Morphe Manager. Фото, которые уже загружены, остаются в вашем аккаунте Google.

## Патчи

Всего их 16, каждый включается отдельно; по умолчанию выключены `Auto-download AI models` и `Custom branding`. Таблица патчей с настройками - в [README.md](README.md#-modular-patches-v1200), полный список - в [PATCHES.md](PATCHES.md).

## Ограничения

- Коллажи и ролики, которые собирает облако Google, занимают место в хранилище аккаунта. Патч `Restore Made for You & creation downloads` сохраняет их на телефон в `Pictures/Google Photos`.
- Video Boost обрабатывает только видео с настоящих Pixel. На время загрузки переключите профиль на **Original device (Disabled)** в **Morphe Settings**, потом верните обратно.
- Процент на экране «Освободить место» показывает память телефона, а не облако.

## Сборка

```bash
./gradlew :patches:buildAndroid generatePatchesList
```

Проверки и остальные команды - в [COMMANDS.md](COMMANDS.md).

## Лицензия и авторы

[GPL-3.0](LICENSE) с дополнительными условиями раздела 7, см. [NOTICE](NOTICE). Авторы использованных проектов перечислены в [README.md](README.md#-credits--acknowledgements).
