# Voice Wheel

**[Download for Windows x64 · ZIP · 3.30 MB](https://github.com/popka631-png/VoiceWheel/releases/download/v1.1.0/VoiceWheel-Windows-x64.zip)**  ·  [All releases](https://github.com/popka631-png/VoiceWheel/releases)  ·  [Русская версия](#русская-версия)

Play sound clips in Discord without leaving your game. Hold **2** to open the wheel, tap **Tab** to switch wheels, point to a clip and release **2** to play it. You can set separate volumes for your headphones and your friends.

![Voice Wheel demo showing three wheels and the selection of Thanks!](voicewheel-demo.gif)

*Silent demo using the Voice Wheel interface over a screenshot from theHunter: Call of the Wild. The key prompts are part of the demo. You can name wheels and clips in any language. The app and all 11 guide steps are available in English and Russian.*

## Set up your wheels

Create separate wheels for team calls, reactions or quick replies. Each wheel holds **2–12 clips**. Use the controls on the left to edit the wheel and change your shortcuts. The mixer on the right controls your microphone and both playback volumes.

![Voice Wheel settings with a six-slot wheel, audio devices and mixer](en-voicewheel.png)

## Getting started

**Updating from 1.0.0?** Exit Voice Wheel from the system tray and replace only `VoiceWheel.exe` in your existing folder to keep your wheels and settings.

1. Download **VoiceWheel-Windows-x64.zip** above. Right-click it and select **Extract All**.
2. Open the extracted folder and run **VoiceWheel.exe**. Keep the other files in the same folder. Click **English** or **Русский** next to the guide button to switch languages. Your choice is saved automatically.
3. Click an empty slot marked **+ Clip** and choose an MP3 or WAV file. No clips are bundled. Right-click an assigned slot to rename it, replace the file or clear it.
4. Click **How to use** for an offline walkthrough with screenshots and arrows. For games that hide the overlay, try borderless windowed mode.

## Controls

| Action | How to use it |
| --- | --- |
| Play a clip | Hold **2** on the number row, point to a clip, then release **2** |
| Next wheel | Tap **Tab** while holding the wheel key |
| Cancel | Press **Esc** or move the pointer back to the center |
| Change shortcuts | Click **Open wheel** for the wheel or **Switch wheel** for switching, then press a key |

## Discord setup

The VB-CABLE installer is included. If the driver is missing, click **Install bundled VB-CABLE** in Voice Wheel, choose **Install Driver** and restart Windows. Installation requires administrator access.

| Where | What to select |
| --- | --- |
| Voice Wheel | Choose your headphones, **CABLE Input** and your physical microphone. Enable **Send my voice** to send your voice alongside clips. |
| Discord → Voice & Video | Set **Input Device** to **CABLE Output** and **Output Device** to your headphones. Try the **Studio** input profile. |

RNNoise filters your microphone only. Before joining a call, use Discord’s mic test to compare a spoken sentence with a clip. Adjust **Clips in Discord** if clips sound louder or quieter than your voice.

**Microphone access:** While voice forwarding is enabled, apps listening to CABLE Output can receive your microphone audio. Closing the window keeps Voice Wheel running in the system tray. If you quit the app completely, switch Discord back to your physical microphone.

## Release files

This repository distributes ready-to-run Windows builds. Use the ZIP linked above. GitHub’s automatic **Source code** archives contain the README and demo images only.

Includes [NAudio](https://github.com/naudio/NAudio), [RNNoise](https://github.com/xiph/rnnoise) and the original [VB-CABLE package by VB-Audio](https://www.vb-cable.com/). VB-CABLE is donationware. Contributions are welcome.

---

# Русская версия

**[Скачать Voice Wheel для Windows x64 (ZIP, 3,30 МБ)](https://github.com/popka631-png/VoiceWheel/releases/download/v1.1.0/VoiceWheel-Windows-x64.zip)** · [Все версии](https://github.com/popka631-png/VoiceWheel/releases)

Круговое меню для звуковых фраз. Вы слышите фразу в наушниках, а друзья в Discord слышат её вместе с вашим голосом. Громкость фраз для себя и друзей можно настроить отдельно.

## Круговое меню в игре

[Посмотреть GIF с переключением кругов](voicewheel-demo.gif)

Зажмите **2**, наведите мышь на фразу и отпустите клавишу. Золотой сектор показывает, какая фраза прозвучит.

![Круговое меню Voice Wheel с выбранной фразой «Вижу цель»](in-game.png)

*Пример наложения меню Voice Wheel на скриншот из игры theHunter: Call of the Wild.*

## Главное окно Voice Wheel

Слева можно собрать несколько кругов по 2–12 фраз и назначить клавиши. Справа — выбрать микрофон и отдельно настроить громкость фраз в наушниках и Discord.

![Настройки кругов, горячих клавиш, микрофона и громкости в Voice Wheel](voicewheel.png)

*Подписи фраз показаны для примера. Добавьте свои файлы MP3 или WAV.*

## Первый запуск

**Обновляетесь с 1.0.0?** Выйдите из Voice Wheel через значок в трее и замените только `VoiceWheel.exe` в прежней папке. Ваши круги и настройки сохранятся.

1. Скачайте ZIP по ссылке выше. Нажмите на архив правой кнопкой мыши и выберите **Извлечь всё**.
2. Откройте распакованную папку и запустите **VoiceWheel.exe**. Оставьте остальные файлы рядом с программой.
3. Кнопка **English** или **Русский** рядом с гайдом меняет язык без перезапуска. Выбор сохраняется автоматически. Нажмите **Хау ту юз**. Встроенный гайд со скриншотами и стрелками работает без интернета.
4. Нажмите на свободный сектор и выберите свой MP3 или WAV. Аудиофайлы в комплект не входят. Щёлкните правой кнопкой по занятому сектору, чтобы переименовать фразу, заменить файл или очистить сектор.
5. Если в игре не видно меню, попробуйте оконный режим без рамки.

## Управление

| Действие | Как выполнить |
| --- | --- |
| Воспроизвести фразу | Зажмите **2** над буквами, наведите мышь на фразу и отпустите клавишу |
| Переключить круг | Нажмите **Tab**, удерживая клавишу вызова |
| Отменить выбор | Нажмите **Esc** или верните мышь в центр |
| Изменить клавиши | Нажмите кнопку под колесом, затем нужную клавишу |

## Как подключить Discord

Установщик VB-CABLE уже в архиве. Если драйвера ещё нет, нажмите **Установить VB-CABLE из архива** в программе. Для установки потребуются права администратора и перезагрузка Windows.

- В **Voice Wheel** выберите наушники, **CABLE Input** и свой физический микрофон. Включите **Передавать мой голос**.
- В **Discord → Голос и видео** выберите **CABLE Output** как микрофон и свои наушники как динамик. Для начала попробуйте профиль **Студия**. Шумоподавление RNNoise в Voice Wheel обрабатывает только микрофон.
- До входа в разговор запустите **Проверку микрофона** в Discord. Скажите пару слов и воспроизведите фразу. Если она тише или громче голоса, отрегулируйте ползунок «Фразы в Discord».

Когда передача голоса включена, приложения, слушающие CABLE Output, могут получать звук микрофона. Крестик скрывает Voice Wheel в трей. После полного выхода из программы верните свой обычный микрофон в Discord.

## О выпуске

Здесь доступны готовые сборки без исходного кода. Для установки используйте **VoiceWheel-Windows-x64.zip**. Автоматические архивы GitHub с пометкой Source code содержат описание, скриншоты и GIF.

В комплекте [NAudio](https://github.com/naudio/NAudio), [RNNoise](https://github.com/xiph/rnnoise) и оригинальный пакет [VB-CABLE от VB-Audio](https://www.vb-cable.com/). VB-CABLE распространяется как donationware. Поддержка разработчика приветствуется.
