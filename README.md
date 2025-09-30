# Cosmic Line Chord Progression Generator
MIDI chord progression generator for DAWs.
# Cosmic Line 🎹

## Русская версия

### Обо мне
Всем привет, меня зовут Cosmic, я - hip-hop artist и музыкальный продюсер из России. Чтобы упростить себе workflow, я разработал этот инструмент, он позволяет быстро генерировать последовательности аккордов в терминале, и копирует выходной midi-файл прямо в буфер, так что остается только нажать "вставить" прямо в окне Ableton или другой DAW.

### Моя музыка
Ссылка на все платформы через BandLink - (https://band.link/cosmicmusic)

### Использование
```bash
# Базовая прогрессия (C G Am F)
cosmicline 1564

# С указанием тональности
cosmicline 1564 -k G

# Случайная прогрессия
cosmicline -r -k Am

# С другой длительностью аккордов
cosmicline 1451 -d 2
```

### Установка
```bash
pip install midiutil
sudo cp cosmicline /usr/local/bin/
sudo chmod +x /usr/local/bin/cosmicline
```

---


### About Me
Hi everyone, I'm Cosmic, a hip-hop artist and music producer from Russia. To simplify my workflow, I developed this tool that allows quick chord progression generation in the terminal and copies the output MIDI file directly to clipboard, so you just need to press "paste" right in Ableton or any other DAW.

### My Music
All platforms via BandLink - (https://band.link/cosmicmusic)

### Usage
```bash
# Basic progression (C G Am F)
cosmicline 1564

# With specific key
cosmicline 1564 -k G

# Random progression
cosmicline -r -k Am

# With different chord duration
cosmicline 1451 -d 2
```

### Installation
```bash
pip install midiutil
sudo cp cosmicline /usr/local/bin/
sudo chmod +x /usr/local/bin/cosmicline
```


