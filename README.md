# Jekk Glass 4.0

Стеклянный виджет часов и погоды для Windows 11 x64 / Glass flip clock and weather widget for Windows 11 x64.

**Автор / Author:** jekkvak · независимый проект / independent project.

![Sun / Солнце](Jekk-Glass-4.0-Sun-EN.png)
![Moon / Луна](Jekk-Glass-4.0-Moon-EN.png)
![Clouds / Облака](Jekk-Glass-4.0-Clouds-EN.png)
![Thunderstorm / Гроза](Jekk-Glass-4.0-Storm-EN.png)
![Settings / Настройки](Jekk-Glass-4.0-Settings-EN.png)

*Скриншоты демонстрируют тестовые погодные сценарии / Screenshots show demo weather scenarios.*

## Скачать / Download

[Последний выпуск / Latest release](https://github.com/jekkvak-cyber/Jekk-Glass/releases/latest) · [Windows x64 Setup 4.0](https://github.com/jekkvak-cyber/Jekk-Glass/releases/download/v4.0.0/Jekk-Glass-4.0-Setup-x64.exe)

## Возможности

- Перекидные часы, дата, 31 фаза Луны из фотографической 4K-карты NASA/LRO.
- Текущая и ощущаемая температура, прогноз на 5 дней, анимированные погодные эффекты: солнце, облака, дождь, снег, гроза, ветер, туман.
- Обновление погоды сразу при запуске или смене города, далее каждый час.
- Автоматический выбор города по геолокации Windows и ручной поиск по базе 64 811 городов.
- Русский, английский, упрощённый китайский (简体中文); переключатель языка с сохранением выбора, международные названия городов.
- Масштаб 300–1425 px, шесть оттенков стекла, включая Rose; прозрачность от цветного стекла до полностью прозрачных цветовых заливок с уменьшенным размытием.
- Перетаскивание, сохранение положения, режим поверх окон, опциональный запуск с Windows.

## Features

- Animated flip clock, date, 31 lunar phases rendered from a photographic 4K NASA/LRO map.
- Current and feels-like temperature, five-day forecast, animated sun, clouds, rain, snow, thunderstorm, wind and fog.
- Weather refresh on launch or city change, then hourly.
- Windows geolocation and manual search across 64,811 cities.
- Russian, English and Simplified Chinese, persistent language selection and international city names.
- Scale 300–1425 px, six glass colors including Rose, adjustable tint and backdrop blur.
- Drag, save position, always-on-top and optional Windows startup.

## Установка / Installation

Windows 11 x64, Microsoft Edge WebView2 Runtime. Закрой предыдущий виджет перед обновлением. Установщик на трёх языках; удаление через «Установленные приложения». Windows может определять другой город при VPN — выбери вручную. Установщик не подписан сертификатом издателя.

Close the previous widget before upgrading. Three-language installer; uninstall through Windows Installed apps. VPN may affect Windows location: choose a city manually. Unsigned installer.

## История обновлений / Release history

- [4.0](https://github.com/jekkvak-cyber/Jekk-Glass/releases/tag/v4.0.0): три языка, Rose, улучшенная прозрачность и масштабирование / three languages, Rose theme, transparency and resizing improvements.
- [3.0.3](https://github.com/jekkvak-cyber/Jekk-Glass/releases/tag/v3.0.3): 4K-карта NASA, 31 фаза, часовая погода / 4K NASA map, 31 phases, hourly weather.

## Данные и конфиденциальность / Data & privacy

Open-Meteo получает координаты выбранного города по HTTPS. Автопоиск ближайшего города выполняется локально. Программа не требует учётной записи или платного ключа. Разрешение на геолокацию управляется Windows.

Open-Meteo receives the chosen city's coordinates over HTTPS. Nearest-city selection is local. No account or paid API key is required. Windows controls location permission.

- [GeoNames](https://www.geonames.org/) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)): сокращены поля и округлены координаты / reduced fields and rounded coordinates.
- [Open-Meteo](https://open-meteo.com/): personal non-commercial use.
- [NASA SVS CGI Moon Kit](https://science.nasa.gov/svs/cgi-moon-kit/), LRO/LROC, Arizona State University.
- Лицензии компонентов Microsoft включены / Microsoft component licenses are included.


## Полная прозрачность / Full transparency

- В настройках 4.0 добавлен отдельный переключатель «Полная прозрачность»: рабочий стол и значки видны сквозь свободную часть виджета при любом размере. Часы, погода, надписи и анимация сохраняются. Обычный бегунок и тема возвращаются при выключении режима.
- Jekk Glass 4.0 includes a dedicated Full transparency switch: desktop icons remain visible through the clear areas at any widget size, while the clock, weather, text and animations stay visible. The original slider and theme are restored when the mode is turned off.
