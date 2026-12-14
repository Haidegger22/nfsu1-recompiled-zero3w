# Сборка и запуск на Orange Pi Zero 3W

Это форк порта NFSU1 под R36S ([mpjsilva/nfsu1-recompiled-r36s](https://github.com/mpjsilva/nfsu1-recompiled-r36s)),
адаптированный под Orange Pi Zero 3W (8× Cortex-A55, Debian 13). Отличия от апстрима — ниже;
подробное описание всех граблей и пошаговая сборка — в репозитории
[Haidegger22/opi-zero3w-nfsu1-port](https://github.com/Haidegger22/opi-zero3w-nfsu1-port).

## Что добавлено в этом форке

| Файл | Что сделано |
|---|---|
| `ports/r36s/main.cpp` | Слой ремапа клавиш (`NFSU1_KEYMAP`, `~/.config/nfsu1/keymap.ini`), применяется только в режиме вождения; поддержка цифрового блока (`SDLK_KP_*`, которых не было вовсе); подавление физического Shift в гонке (иначе CardKB не мог нажать `L`). |
| `ports/r36s/d3d9_gles/` | **Вылет при смене настроек графики**: после `Reset` игра освобождает текстуры, а draw-путь обращался к их D3D-указателям. Исправлено кэшем привязки (`cacheBoundTexture`), реестром живых объектов (`d3d9ObjectAlive`) и обнулением мёртвых слотов в `boundTexture()`. **Чёрный мир при нитро**: проходы размытия приходят с `SRCBLEND=ZERO`/`DESTBLEND=BLENDFACTOR` и не могут записать пиксель — такие проходы выполняются как копирование, но только для offscreen-целей меньше кадра. Плюс диагностика кадра (`/tmp/nfsu_trace`, `[PROBE]`). |
| `scripts/patch_u1_table_loops.py` | Границы таблицы `0x71B7B0` (`0x1E2EE`) в поднятом коде — без этого SIGSEGV за концом образа. Запускать после каждого лифта. |
| `android/app/src/main/cpp/guest_kernel.inc` | Зеркало гостевого реестра в `~/.config/nfsu1/registry.ini`. |
| `android/app/src/main/cpp/guest_files.inc` | Регистронезависимый поиск файлов, как в Windows: игра пишет `TROYAN32.cfg`, а читает `Troyan32.cfg`. |

## Сборка коротко

```bash
git clone https://github.com/Haidegger22/nfsu1-recompiled-zero3w.git
git clone https://github.com/sp00nznet/pcrecomp.git
cd pcrecomp && git checkout 35548b8
for p in ../nfsu1-recompiled-zero3w/patches/pcrecomp/*.patch; do git am "$(realpath "$p")"; done
cd ../nfsu1-recompiled-zero3w

PCRECOMP=$PWD/../pcrecomp python3 nfsu1/scripts/run_lift.py catalog \
  ~/games/nfsu1-iso/Speed.exe nfsu1/seeds.json /tmp/nfsu1-catalog.json
PCRECOMP=$PWD/../pcrecomp python3 nfsu1/scripts/run_lift.py lift \
  ~/games/nfsu1-iso/Speed.exe /tmp/nfsu1-catalog.json src/recomp/gen3 --split 400
python3 scripts/patch_u1_table_loops.py src/recomp/gen3

GEN=$PWD/src/recomp/gen3 OUT=$PWD/build/nfsu1c CROSS= JOBS=4 \
GUEST_CFLAGS="-O2 -mcpu=cortex-a55 -fno-pie -DNFS_FIXED_GUEST_BASE=0x1000000000ULL -DRECOMP_TLS=__thread \
-DRECOMP_TLS_STRUCT -ftls-model=local-exec -fno-math-errno -fno-stack-clash-protection \
-fno-stack-protector -DNFS_X87_LOCAL" \
bash ports/r36s/build_nfsu1.sh
```

Нужен `Speed.exe` **1.4.0** (MD5 `22c731fe0c0c41fe14ce80b728b6cbe0`) и данные с оригинальных CD.

Запуск:

```bash
export NFSU2_SHOW_FPS=1
export LD_LIBRARY_PATH=/usr/lib/aarch64-linux-gnu
./build/nfsu1c/nfsu1.aarch64 --cap30 --lang="English UK"
```

## Лицензия

Код наследует лицензию апстрима. Игровые данные не входят.
