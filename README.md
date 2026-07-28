```markdown
<div align="center">

# 🦊 FoxOS Kernel

### Ядро на C + Assembly. С нуля. Без магии.

<br />

[![C](https://img.shields.io/badge/C11-kernel-555555?style=for-the-badge&logo=c&logoColor=white)](#)
[![ASM](https://img.shields.io/badge/x86-Assembly-007ACC?style=for-the-badge)](#)
[![License](https://img.shields.io/badge/MIT-license-22c55e?style=for-the-badge)](LICENSE)
[![Hardware](https://img.shields.io/badge/✓-real_hardware-orange?style=for-the-badge)](#)
[![QEMU](https://img.shields.io/badge/QEMU-tested-934dff?style=for-the-badge)](#)

<br />

![demo](assets/demo.gif)

<sub><i>Загрузка ядра в QEMU → вывод в VGA → ожидание ввода</i></sub>

</div>

---

## Зачем

Большинство ОС-туториалов заканчиваются на `Hello World`.

**FoxOS** — попытка пройти весь путь: от первого такта процессора
до собственного шелла. Без копипаста. Без «просто вставь этот код».

> *«Понять компьютер — значит понять каждый слой между железом и программой.»*

---

## Архитектура

```
┌─────────────────────────────────────────────┐
│                  Shell                       │
├─────────────────────────────────────────────┤
│         Memory Manager (PMM / VMM)          │
├──────────────┬──────────────────────────────┤
│     IDT      │         Keyboard (PS/2)      │
├──────────────┴──────────────────────────────┤
│                  GDT                         │
├─────────────────────────────────────────────┤
│              VGA Text Mode                   │
├─────────────────────────────────────────────┤
│          Bootloader (GRUB / custom)          │
└─────────────────────────────────────────────┘
```

---

## Статус

| Модуль | Статус | Описание |
|:---|:---:|:---|
| `boot/` | ✅ | Загрузка ядра, переход в protected mode |
| `vga/` | ✅ | Вывод текста напрямую в `0xB8000` |
| `keyboard/` | 🚧 | PS/2 scancode → ASCII, буфер ввода |
| `gdt/` | 🚧 | Сегментная модель, TSS |
| `idt/` | ⬜ | 256 векторов, ISRs, PIC remap |
| `memory/` | ⬜ | PMM (bitmap), VMM (paging) |
| `shell/` | ⬜ | Парсер команд, встроенные утилиты |

> ✅ готово · 🚧 в работе · ⬜ запланировано

---

## Структура проекта

```
FoxOS/
├── boot/           # bootloader, linker script, entry point
├── src/
│   ├── vga.c       # драйвер текстового режима
│   ├── keyboard.c  # обработчик IRQ1
│   ├── gdt.c       # инициализация GDT
│   ├── idt.c       # таблица прерываний
│   └── shell.c     # интерактивная оболочка
├── include/        # заголовки
├── asm/            # .asm / .S файлы (stub, isr, switch)
├── assets/         # скриншоты, gif
├── Makefile
└── LICENSE
```

---

## Запуск

### Зависимости

| Инструмент | Версия | Зачем |
|:---|:---:|:---|
| `gcc` / `clang` | ≥ 12 | Кросс-компиляция (`i686-elf`) |
| `nasm` | ≥ 2.15 | Ассемблер |
| `qemu-system-i386` | ≥ 7.0 | Эмуляция |
| `make` | ≥ 4.0 | Сборка |
| `grub-mkrescue` + `xorriso` | — | ISO-образ (опционально) |

### Сборка и запуск

```bash
git clone https://github.com/ТВОЙ_НИК/FoxOS.git
cd FoxOS

make            # собрать ядро → build/foxos.bin
make run        # запустить в QEMU
make iso        # собрать загрузочный ISO
make clean      # убрать артефакты
```

### Запуск на реальном железе

```bash
make iso
# Записать build/foxos.iso на USB:
sudo dd if=build/foxos.iso of=/dev/sdX bs=4M status=progress
```

> ⚠️ `/dev/sdX` — замени на свою флешку. Проверь через `lsblk`.

---

## Roadmap

- [x] Protected mode, VGA text output
- [x] Scrolling, цвета, форматированный вывод (`kprintf`)
- [ ] PS/2 keyboard + input buffer
- [ ] GDT + TSS
- [ ] IDT + ISR stubs + PIC
- [ ] Physical memory manager (bitmap allocator)
- [ ] Virtual memory (paging, `kmalloc`)
- [ ] Shell: `help`, `meminfo`, `clear`, `reboot`
- [ ] ATA/IDE driver (чтение с диска)
- [ ] Простая FAT12/FAT16

---

## Лицензия

[MIT](LICENSE) — делай что хочешь, только не вини лису.

---

<div align="center">

<sub>Made with 🦊, caffeine, and `segfault`.</sub>

</div>