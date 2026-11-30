<div align="center">

<img src="assets/banner.jpg" alt="PulseCut Banner" width="100%" />

<br/><br/>

<p><strong>Нативное Windows-приложение для AI-нарезки стримов и видео в Shorts / TikTok / Reels</strong><br/>
с субтитрами, аудиодорожкой, нарезкой на части по 5 минут и автообновлением в один клик.</p>

<p>
  <a href="https://github.com/Multik-lab/PulseCut/releases/latest">
    <img src="https://img.shields.io/github/v/release/Multik-lab/PulseCut?style=for-the-badge&color=AA0808&label=Версия" alt="Latest Release" />
  </a>
  <a href="https://github.com/Multik-lab/PulseCut/releases">
    <img src="https://img.shields.io/github/downloads/Multik-lab/PulseCut/total?style=for-the-badge&color=FF2A85&label=Скачиваний" alt="Downloads" />
  </a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 10/11" />
  <img src="https://img.shields.io/badge/Tauri%20v2-Rust%20%2B%20FFmpeg-FF6B35?style=for-the-badge&logo=rust&logoColor=white" alt="Tauri v2 + Rust" />
</p>

<br/>

<a href="https://github.com/Multik-lab/PulseCut/releases/latest/download/PulseCut_Setup.exe">
  <img src="https://img.shields.io/badge/%E2%AC%87%20%20Скачать%20PulseCut%20для%20Windows%20(.exe)-AA0808?style=for-the-badge" height="44" alt="Скачать PulseCut для Windows" />
</a>

<br/><br/>
<sub>Всё включено: <code>PulseCut.exe</code>, <code>FFmpeg</code> и <code>yt-dlp</code> уже внутри установщика. Без браузера, консоли и лишних зависимостей.</sub>

</div>

<br/>

## Возможности

| Модуль | Что умеет |
| :--- | :--- |
| **Студия (AI-поиск моментов)** | Скачивание видео с YouTube / Twitch / Rutube / TikTok / VK или загрузка с ПК, настройка длительности нарезки (`Авто` или от `1 с` до `10 мин`), поиск лучших моментов по смыслу через **Groq** (`gpt-oss-120b` / `qwen3.8-27b`), OpenRouter, Ollama или Gemini. |
| **Субтитры нового уровня** | Распознавание речи через **Deepgram Nova-3** или бесплатный **Whisper Large v3 Turbo**, 3 стиля (с тенью, заливка по слову, неон), эффекты появления, выбор количества слов (`1–5`), цвет и высота с точным вжиганием в MP4. |
| **Части (по 5 минут)** | Автоматическая нарезка длинных видео и стримов на равные части (3 / 5 / 10 мин) с редактируемой надписью `ЧАСТЬ N`, которую можно перетаскивать мышкой прямо по кадру, и пакетным экспортом всех частей. |
| **Редактор** | Своя аудиодорожка (музыка / озвучка) с отдельной громкостью и миксом в итоговый MP4, 6 стилей своего текста, удаление тишины в один клик (`Без пауз`), авто-кадр 60 FPS, форматы `9:16`, `16:9`, `4:5`, `1:1` и безопасные зоны соцсетей. |
| **Дизайн и темы** | Светлая и тёмная темы с живым анимированным фоном или своим фото, режим **«Прозрачные окна»** с регулировкой прозрачности, настройка блюра и RGB-палитра интерфейса. |
| **Автообновления** | Встроенная проверка новых версий из GitHub Releases — приложение само скачивает свежий `PulseCut.exe`, обновляется и перезапускается. |

<br/>

## Как начать за 1 минуту

1. Скачай и запусти **[PulseCut_Setup.exe](https://github.com/Multik-lab/PulseCut/releases/latest/download/PulseCut_Setup.exe)** — права администратора не требуются.
2. Открой **PulseCut** с рабочего стола и нажми на иконку шестерни (правый верхний угол).
3. Для AI-поиска моментов и субтитров нажми **«Создать ключ →»** рядом с **Groq** (бесплатно, без карты) и/или **Deepgram** ($200 стартовый баланс) и вставь ключи.
4. Загрузи видео или вставь ссылку во вкладке **«Студия»** — готово!

<br/>

<div align="center">
  <sub>Сделано на Rust + Tauri v2 + FFmpeg · <a href="https://github.com/Multik-lab/PulseCut/releases">Все релизы</a></sub>
</div>
