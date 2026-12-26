# Relay for macOS

**Send each app to its own stereo output.** Play Spotify on your studio monitors, keep Discord in your headphones and send a browser to a separate recording feed. Relay lives in the menu bar and remembers your assignments for each audio interface.

[Download the latest DMG](https://github.com/uzurpator011/Relay/releases/latest) · [Homebrew](#homebrew) · [По-русски](#relay-на-русском)

**macOS 14.2 or later · Apple Silicon and Intel · Up to 128 output channels**

Relay routes stereo apps to pairs on one Core Audio device. Independent destinations require at least four output channels exposed by the driver. A headphone jack that mirrors the speakers may need a separate assignment in the manufacturer's mixer.

## Does Relay change the sound?

Relay copies left and right Float32 samples to the selected channels. It applies no EQ, gain, normalization, lossy codec or sample-rate conversion. A normalized 24-bit PCM sample fits exactly in Float32. Some 32-bit integer values do not.

**What we measured.** We compared the output of the RelayBus 0.2.1 plug-in and its software bridge against a direct digital reference in an offline test host. The tests used 24-bit PCM, 44.1, 48, 88.2 and 96 kHz, and eight buffer sizes from 32 to 4,096 frames.

| RelayBus | Test cases | Samples compared | Changed | Leaks to other channels | Gaps |
|---|---:|---:|---:|---:|---:|
| 16 channels | 256 | 134,217,728 | 0 | 0 | 0 |
| 128 channels | 256 | 134,217,728 | 0 | 0 | 0 |

**What that means for listening.** The tested samples matched exactly. These tests did not include a live app, the macOS mixer, a hardware driver or a DAC. Mixing multiple apps on one pair, changing volume, applying DSP or converting sample rates can change samples. For a transparent path use one source per pair, match sample rates and keep digital gain at unity. Start with a low hardware monitoring level. A digital loopback comparison on your own interface is the way to verify the complete path.

**Latency is separate from fidelity.** Software routing adds buffering. In an earlier Core Audio process-tap test on an Audient iD14 at 96 kHz, the scheduled output timestamps differed by about 38–41 ms. That result applies to that setup only. It does not measure RelayBus or analog round-trip latency. For live microphones and instruments, use hardware direct monitoring. If playback crackles, increase the buffer one step.

## Get started

1. Open the DMG, drag Relay into Applications and launch the installed copy. Choose your language and theme. The guide shows the interface detected by macOS.
2. Select your interface. This changes the Mac’s system output. Start playback in an app and select a pair beside its name. For example, assign Spotify to 1+2 and Discord to 3+4.
3. In the interface mixer, connect those playback pairs to the desired physical outputs. Apps that select their own device can bypass the system output.
4. Close the window to keep routing in the background. Use the menu bar icon to reopen Relay or quit.

The driver determines the available sample rates, buffer sizes and physical formats. Changing them can interrupt playback across the Mac. The app and its optional installer packages are locally signed and have no Apple notarization. macOS may block them. This release was tested on macOS 15.8.3. macOS 26 and 27 have not been tested directly.

## Homebrew

The same universal DMG works on Apple Silicon and Intel. Review the [cask](https://github.com/uzurpator011/homebrew-relay/blob/main/Casks/relay-audio.rb) before trusting it. On older Homebrew versions without the trust command, skip the second line.

```sh
brew tap uzurpator011/relay
brew trust --cask uzurpator011/relay/relay-audio
brew install --cask uzurpator011/relay/relay-audio
```

Quit Relay before updating. Run `brew update`, then `brew upgrade --cask uzurpator011/relay/relay-audio`. Use one installation method to avoid duplicate copies.

## Routing modes and privacy

- **Core Audio process taps** route individual apps without installing a driver. macOS may request system audio recording permission. Relay processes audio in memory.
- **RelayBus** is an optional experimental virtual driver. Its installer is in the Relay menu. Choose 16 channels for most desktop interfaces or 128 for larger setups. Installation and removal restart Core Audio and interrupt sound. RelayBus becomes the system output and Relay reads its virtual input, which requires microphone permission. **Other apps with recording permission can also capture this input.** Avoid this mode for confidential calls. Disable RelayBus and remove the driver through the menu before uninstalling Relay. If the app stops unexpectedly, select your physical interface in System Settings → Sound.
- **Update notices** use GitHub’s public Releases API. Relay checks at startup and approximately daily after a successful check. You can also select Check for Updates in the menu bar. From 0.9.12, click the small animated arrow at the bottom to download, verify and install the update. Relay restarts and audio briefly pauses. Sparkle verifies Ed25519 signatures on the feed and DMG. This is separate from Apple notarization. Older versions need a one-time manual upgrade. Relay does not send audio, app lists or device settings. GitHub receives ordinary connection data such as your IP address.

## Relay на русском

Relay направляет звук разных приложений на отдельные стереопары одного аудиоинтерфейса. Например, Spotify можно вывести на мониторы через 1+2, а Discord на наушники через 3+4. Для этого драйвер должен предоставить минимум четыре выходных канала. В микшере карты назначьте пары физическим разъёмам.

**Качество звука.** Relay копирует отсчёты левого и правого каналов без эквалайзера, изменения громкости и сжатия с потерями. Внутренний формат Float32 точно представляет нормализованный 24-битный PCM. Для 32-битного целочисленного PCM все младшие биты сохранить удаётся не всегда.

В 512 автономных тестах RelayBus сравнили 268 435 456 отсчётов с цифровым эталоном. Изменений, утечек на другие каналы и пропусков не обнаружили. Тест охватывает драйвер RelayBus и программную передачу данных. Микшер macOS, физическая карта и ЦАП в него не входили. Для максимальной точности согласуйте частоты, отключите DSP и не смешивайте несколько источников на одной паре. Программная маршрутизация добавляет задержку. Для мониторинга микрофона или инструмента лучше использовать прямой мониторинг карты.

**Установка.** [Скачайте DMG](https://github.com/uzurpator011/Relay/releases/latest), перенесите Relay в «Программы» и выберите язык и тему. Для установки через Homebrew используйте команды выше. Сборка подписана локально и не прошла нотариальное заверение Apple. macOS может ограничить запуск.

**Доступ к звуку.** В обычном режиме macOS запрашивает разрешение на захват системного аудио. Дополнительный драйвер RelayBus устанавливается из меню Relay и требует доступа к виртуальному входу через разрешение на микрофон. Этот вход доступен другим программам с правом записи. Установка и удаление драйвера кратковременно прерывают звук на всём Mac.

**Обновления.** Relay проверяет стабильные релизы на GitHub и показывает кнопку, когда доступна новая версия. В меню есть ручная проверка. С версии 0.9.12 нажмите на маленькую стрелку внизу окна, чтобы обновиться без браузера. Sparkle проверит подписи Ed25519 у списка обновлений и DMG. После установки Relay перезапустится, звук ненадолго прервётся. Для более ранних версий один раз установите свежую сборку вручную. Звук, список приложений и настройки карты не отправляются. Если Relay установлен через Homebrew, завершите его, выполните `brew update` и затем `brew upgrade --cask uzurpator011/relay/relay-audio`.
