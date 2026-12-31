# Pixel RU · EmulationStation

Русская версия темы [Pixel от Jetup13](https://github.com/Jetup13/es-theme-pixel) для небольших экранов. В оригинале русские названия игр отображались запасным шрифтом. Теперь русский и английский текст в элементах темы с собственным шрифтом выдержан в одном пиксельном стиле.

![Pixel RU v5 — образец шрифта и русский алфавит](art/Pixel-RU-v5.png)

## Установка на ArkOS4Clone

1. [Скачайте ZIP](https://github.com/trubacevvladislav-boop/es-theme-pixel-ru/archive/refs/heads/master.zip) и распакуйте на компьютере.
2. Выключите приставку. Скопируйте распакованную папку в `EASYROMS/themes/` и назовите её `es-theme-pixel-ru`. Проверьте путь `EASYROMS/themes/es-theme-pixel-ru/pixel.xml`.
3. Безопасно извлеките карту. Включите консоль и выберите тему в настройках интерфейса. Чтобы вернуться, выберите прежнюю тему.

**Если Pixel уже установлена**, сохраните копию старого `art/font.ttf` на компьютере. В папке своей темы замените `art/font.ttf` и добавьте `art/OFL-Pixelify.txt` и `art/font-info.txt` из архива. Перезапустите EmulationStation. Именно так шрифт проверен на R36S V20 с ArkOS4Clone. Обновление из исходного репозитория может вернуть старый шрифт.

## Changes and credits

Based on [Jetup13/es-theme-pixel](https://github.com/Jetup13/es-theme-pixel/tree/707dfe06243296454bc1c1bf48f36bd2d861f9ff). Pixel RU v5 replaces SF Pixelate with a modified [Pixelify Sans](https://github.com/google/fonts/tree/main/ofl/pixelifysans) Medium. All 33 Russian letters have upper- and lowercase forms. Layouts and artwork are unchanged. The upstream update script is omitted because it would overwrite the Cyrillic font.

The theme retains the original attribution and non-commercial terms below. The font has its own [SIL OFL 1.1 license](art/OFL-Pixelify.txt) and [change notes](art/font-info.txt).

---
# Fork Notes
Added more systems, compatible on OGA clones and RG351V, combined Dark and Light

![](https://i.imgur.com/GWTZURK.png)

# Original
Theme 'pixel' v1.4 by Rookervik edited by bebeidon for GPi handheld and other small 4:3 displays (320x240).

Thanks to ChoccyHobNob for providing the art for Custom collections with his cygnus theme.

Thanks to muriani for the super-sexy Sega CD logo!

Thanks to Omnija for helping me fix some code errors.


# License
ALLOWED:
- Share and duplicate as it is
- Edit, alter, change it

REQUIREMENTS:
- Attribution, give credit to the creator
- Indicate changes to it
- Publish the changes under the same license

PROHIBITED:
- Commercial distribution

LOGO NOTICE:
- The used logos and trademarks are copyright of their respective owners.
