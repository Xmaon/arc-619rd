<div align="center">

<br /> fox core 

### ядро на C + Assembly. С нуля. Без магии.

<br />

[![c](https://img.shields.io/badge/C-kernel-blue?style=for-the-badge&logo=c)](#)
[![asm](https://img.shields.io/badge/Assembly-x86-red?style=for-the-badge)](#)
[![license](https://img.shields.io/badge/license-MIT-22c55e?style=for-the-badge)](LICENSE)
[![hardware](https://img.shields.io/badge/runs-on-real-hardware-black?style=for-the-badge)](#)

<br />

![demo](assets/demo.gif)

</div>

---

# Зачем

Большинство ОС-туториалов заканчиваются на `Hello World`.

**FoxOS Kernel** — это попытка пройти весь путь создания ядра:
от загрузки процессора до собственного шелла.

> *«Понять компьютер — значит понять каждый слой между железом и программой.»*

---

# Что уже есть

| Модуль | Статус | Описание |
|:---|:---:|:---|
| `boot` | ✅ | Загрузка ядра через bootloader |
| `vga` | ✅ | Вывод текста напрямую в видеопамять |
| `keyboard` | 🚧 | Работа с PS/2 клавиатурой |
| `gdt` | 🚧 | Таблица сегментов |
| `idt` | ⬜ | Прерывания CPU |
| `memory` | ⬜ | Управление памятью |
| `shell` | ⬜ | Своя командная строка |

---

# Запуск

## Сборка

```bash
git clone https://github.com/ТВОЙ_НИК/FoxOS
cd FoxOS

make