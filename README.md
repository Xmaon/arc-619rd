<div align="center">

<br />

```
  ███████╗ ██████╗ ██╗  ██╗
  ██╔════╝██╔═══██╗╚██╗██╔╝
  █████╗  ██║   ██║ ╚███╔╝
  ██╔══╝  ██║   ██║ ██╔██╗
  ██║     ╚██████╔╝██╔╝ ██╗
  ╚═╝      ╚═════╝ ╚═╝  ╚═╝
```

### Операционная система на Zig. С нуля. Без магии.

<br />

[![zig](https://img.shields.io/badge/zig-0.13-f7a41d?style=for-the-badge&logo=zig&logoColor=white)](https://ziglang.org)
[![license](https://img.shields.io/badge/license-MIT-22c55e?style=for-the-badge)](LICENSE)
[![qemu](https://img.shields.io/badge/qemu-tested-31a8ff?style=for-the-badge)](https://qemu.org)
[![discord](https://img.shields.io/badge/discord-join-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/ТВОЯ_ССЫЛКА)

<br />

![demo](assets/demo.gif)

</div>

---

## Зачем

Большинство ОС-туториалов показывают «Hello World» и исчезают.  
**FoxOS** — попытка пройти весь путь открыто: от первого пикселя до своего шелла.

> *«Если ты не понимаешь, как работает твоя ОС — ты не владеешь своим компьютером.»*

---

## Что уже есть

| Модуль | Статус | Описание |
|:---|:---:|:---|
| `vga` | ✅ | Текстовый режим 80×25, цвета, скролл |
| `keyboard` | ✅ | PS/2, скан-коды, раскладка |
| `idt` | 🚧 | Таблица прерываний, обработчики |
| `pmm` | ⬜ | Физическая память, bitmap-аллокатор |
| `shell` | ⬜ | Интерактивная командная строка |

---

## Запуск за 30 секунд

```bash
git clone https://github.com/ТВОЙ_НИК/FoxOS
cd FoxOS
make run
```

Откроется QEMU. Нажми `Esc` для выхода.

<details>
<summary><b>Ручная сборка ISO</b></summary>

```bash
zig build -Drelease-safe
make iso
qemu-system-x86_64 -cdrom foxos.iso -serial stdio
```

</details>

---

## Архитектура

```mermaid
graph TD
    A[Limine Bootloader] --> B[Kernel Entry]
    B --> C[VGA Driver]
    B --> D[IDT / IRQ]
    D --> E[Keyboard]
    D --> F[Timer]
    B --> G[Memory Manager]
    G --> H[Shell]
    H --> I[Userland]
```

---

## Roadmap

```
v0.1  ──  экран + ввод          ✅  готово
v0.2  ──  прерывания + таймер   🚧  сейчас
v0.3  ──  память + аллокатор    ⬜  дальше
v0.4  ──  shell + команды       ⬜
v1.0  ──  процессы + ФС         ⬜  когда-нибудь
```

---

## Участие

Проект живой. Ошибки, идеи, код — всё сюда:

- 🐛 **Баг** → [Issues](../../issues)
- 💡 **Идея** → [Discussions](../../discussions)
- 💬 **Чат** → [Discord](https://discord.gg/ТВОЯ_ССЫЛКА)
- 🔧 **Код** → форк → ветка → PR

Перед PR: `zig fmt .` и проверь, что `make run` не падает.

---

<div align="center">

<br />

**FoxOS** · сделано на Zig, QEMU и упрямстве

[⬆ наверх](#)

</div>
