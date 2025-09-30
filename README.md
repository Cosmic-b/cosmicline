# "CosmicLine" Chord Progression Generator
Генератор последовательностей аккордов в MIDI файл для вставки в DAW.
Readme просрочен, появились функции bass, по умолчанию теперь всегда рандом тональность

### Обо мне
Всем привет, меня зовут Cosmic, я - hip-hop artist и музыкальный продюсер из России. Чтобы упростить себе workflow, я разработал этот инструмент, он позволяет быстро генерировать последовательности аккордов в терминале, и копирует выходной midi-файл прямо в буфер, так что остается только нажать "вставить" прямо в окне Ableton или другой DAW.

### Моя музыка
Ссылка на все платформы через BandLink - (https://band.link/cosmicmusic)

### Использование

Скрипт сам определяет мажорный или минорный аккорд по номеру ступени в заданой тональности


```bash
# Базовая прогрессия (C G Am F) я использую привычные арабские цифры вместо римских для указания ступеней в последовательности
cosmicline 1564

# С указанием тональности
cosmicline 1564 -k G

# Случайная прогрессия в тональности Am
cosmicline -r -k Am

# С другой длительностью аккордов 2 = 2 доли, 1 доля = 1/4 нота, по умолчанию длительность 4 доли (целая нота)
cosmicline 1451 -d 2
```

### Установка
```bash
pip install midiutil
sudo cp cosmicline /usr/local/bin/
sudo chmod +x /usr/local/bin/cosmicline
```

# "CosmicLine" Chord Progression Generator
MIDI chord progression generator for DAWs.

### About Me
Hello everyone, my name is Cosmic, I'm a hip-hop artist and music producer from Russia. To streamline my workflow, I developed this tool that allows me to quickly generate chord progressions in the terminal and copies the output MIDI file directly to the clipboard, so all I need to do is press "paste" right in the Ableton window or any other DAW.

### My Music
Link to all platforms via BandLink - (https://band.link/cosmicmusic)

### Usage

The script automatically determines whether a chord is major or minor based on the scale degree number in the specified key.

```bash
# Basic progression (C G Am F) - I use familiar Arabic numerals instead of Roman numerals to indicate scale degrees in the progression
cosmicline 1564

# With key specification
cosmicline 1564 -k G

# Random progression in Am key
cosmicline -r -k Am

# With different chord duration 2 = 2 beats, 1 beat = 1/4 note, default duration is 4 beats (whole note)
cosmicline 1451 -d 2
```

### Installation
```bash
pip install midiutil
sudo cp cosmicline /usr/local/bin/
sudo chmod +x /usr/local/bin/cosmicline
```
