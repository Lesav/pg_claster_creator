# Отсоединённые подписи Tantor BE 18 в Astra Linux SE 1.8

Отсоединённые подписи хранятся отдельно от ELF. Для каждой версии пакета подписывайте точные байты устанавливаемых файлов. Подпись репозитория APT через `signed-by` проверяется отдельно.

## Как проверить, нужны ли подписи на машине

Проверьте версию Astra и ядра, а затем активный режим ЗПС. Файлы в `/sys/digsig/` показывают состояние работающего ядра. Значения из `digsig_initramfs.conf` применяются после пересборки initramfs и загрузки из этого образа.

```bash
cat /etc/astra_version
uname -r
sudo astra-digsig-control status
sudo cat /sys/digsig/elf_mode /sys/digsig/elf_verification_mode
sudo grep -E '^DIGSIG_ELF_(MODE|VERIFICATION_MODE)=' /etc/digsig/digsig_initramfs.conf
```

Первая строка вывода `cat` определяет, обязательна ли подпись для запуска ELF и загрузки библиотек.

| `elf_mode` | Что делает ядро |
| --- | --- |
| `0` | Проверка подписей ELF выключена. |
| `1` | Запуск без подписи, которую принимает ядро, блокируется. |
| `2` | Ядро проверяет подписи и пишет предупреждения в журнал без блокировки запуска. |

Вторая строка задаёт порядок проверки при активном DIGSIG. Значение `elf_verification_mode=0` требует встроенную подпись. Значение `2` позволяет проверить отсоединённую подпись, когда встроенной нет.

Чтобы установить причину отказа конкретного файла, запустите обе команды от имени `postgres` и посмотрите только свежие сообщения ядра. Команды с `--version` не создают кластер.

```bash
since=$(date '+%Y-%m-%d %H:%M:%S')
sudo -u postgres /usr/lib/postgresql/18/bin/initdb --version
sudo -u postgres /usr/lib/postgresql/18/bin/postgres --version
sudo journalctl -k -b --since "$since" --no-pager -g 'DIGSIG.*(initdb|postgres)'
```

При `elf_mode=1` запись `NOT_SIGNED` для нужного пути подтверждает, что ядро не нашло подпись, подходящую для текущей политики. `WAS_ALREADY_VERIFIED_AND_FAILED` означает, что повторный запуск получил ранее сохранённый результат отказа. Если обе команды выводят версию и отказы DIGSIG отсутствуют, ради запуска этих файлов менять политику подписи не требуется.

## Ключ и подписи

1. Создайте выделенный ключ на машине подписания с Astra GnuPG. В меню `gpg --full-generate-key` выберите «ГОСТ Р 34.10-2012 (только для подписи)». Запишите полный отпечаток ключа. Храните закрытый ключ и пароль в защищённом хранилище.
2. Распакуйте точную версию `tantor-be-server-18` командой `dpkg-deb -x`. Если подписываете уже установленную версию, сначала проверьте целостность её файлов командой `dpkg -V tantor-be-server-18`.
3. Подпишите обычные файлы ELF типов `EXEC` и `DYN`, включая `initdb`, `postgres`, утилиты и библиотеки. Для перечня используйте `readelf -h`. Символьные ссылки разрешаются к подписанным файлам. Если отдельные пакеты поставляют дополнительные модули Tantor, включите их ELF в проверку при развёртывании.

Пример для одного файла. Задайте `SIGNING_FPR` как полный отпечаток вашего ключа, а `elf` как путь к подписываемому файлу.

```bash
mkdir -p "$PWD/tantor-signatures"
gpg --export "$SIGNING_FPR" > tantor18-local.gpg

bsign --sign --detached --detached-path="$PWD/tantor-signatures" \
  --pgoptions="--local-user $SIGNING_FPR" "$elf"

bsign --verify --detached --detached-path="$PWD/tantor-signatures" "$elf"
```

Для пакетного запуска без терминала используйте `bsign -N` и передайте GnuPG через `--pgoptions` параметры `--batch --pinentry-mode loopback --passphrase-file /защищённый/путь`. Передавайте на целевой сервер только открытый ключ и файлы `.sign`.

## Как настроить доверие к собственному ключу

При этой настройке остаются действительными подписи изготовителя, а отсоединённые подписи организации проверяются по ключу из `/etc/digsig/certs/`. Команды ниже предназначены для Astra Linux 1.8.5 с ядром `6.12.60-1-generic`. Выполняйте их из каталога, куда передали `tantor18-local.gpg` и `tantor-signatures/`.

Переподключитесь после изменения уровня целостности администратора. Команда `sudo pdp-id -i` должна вывести `63`. Проверьте параметры модуля и наличие уже заданной политики. Если `modprobe -c` показывает существующие `search_keysource` или `search_mode`, сначала согласуйте настройки с действующей политикой этой машины.

```bash
sudo pdp-id -i
modinfo -p digsig_verif
modprobe -c | awk '$1 == "options" && $2 == "digsig_verif"'
```

Сохраните действующую конфигурацию DIGSIG и initramfs загружаемого ядра. Запишите путь резервной копии для отката.

```bash
kernel=$(uname -r)
backup=$(sudo mktemp -d /var/backups/tantor18-digsig.XXXXXXXX)
sudo cp -a -- /etc/digsig/digsig_initramfs.conf "$backup/digsig_initramfs.conf.before"
sudo cp -a -- "/boot/initrd.img-$kernel" "$backup/initrd.img-$kernel.before"
printf 'Резервная копия: %s\n' "$backup"
```

Сверьте отпечаток открытого ключа с отпечатком на машине подписания и только после совпадения установите файлы.

```bash
gpg --show-keys --with-fingerprint tantor18-local.gpg
sudo install -m 0644 tantor18-local.gpg /etc/digsig/certs/nikiet-tantor18-local.gpg
sudo install -d -m 0755 /etc/digsig/external_sig/nikiet-tantor18
sudo install -m 0644 tantor-signatures/*.sign /etc/digsig/external_sig/nikiet-tantor18/
sudoedit /etc/digsig/digsig_initramfs.conf
```

В конфигурации задайте режим блокировки и порядок проверки подписей.

```ini
DIGSIG_ELF_MODE=1
DIGSIG_ELF_VERIFICATION_MODE=2
```

В режиме `2` ядро проверяет первую найденную подпись в порядке «встроенная, отсоединённая, xattr». Недействительная встроенная подпись блокирует файл даже при наличии действительной отсоединённой подписи.

На Astra Linux 1.8.5 с ядром `6.12.60-1-generic` загрузки ключа из `certs` недостаточно. Для отсоединённых подписей модуль `digsig_verif` по умолчанию использует только набор ключей изготовителя. Для машины, на которой это правило ещё не настроено, создайте файл параметров модуля.

```bash
printf '%s\n' 'options digsig_verif search_keysource=3 search_mode=1' |
  sudo tee /etc/modprobe.d/nikiet-tantor18-digsig.conf
modprobe -c | awk '$1 == "options" && $2 == "digsig_verif"'
```

Маска `3` включает ключи изготовителя (`1`) и ключи из `/etc/digsig/certs/` (`2`). При `search_mode=1` достаточно подписи от одного из этих наборов. Настройка действует на весь сервер, поэтому в `certs` следует размещать только одобренные открытые ключи. Для другого ядра проверьте параметры через `modinfo -p digsig_verif` и протестируйте его отдельно.

Пересоберите initramfs и проверьте наличие файла параметров модуля, ключа и всех файлов `.sign`. При загрузке другого ядра пересоберите и проверьте его образ отдельно.

```bash
kernel=$(uname -r)
sudo update-initramfs -u -k "$kernel"
sudo lsinitramfs "/boot/initrd.img-$kernel" | grep -E '^etc/(digsig/(certs|external_sig)/|modprobe.d/nikiet-tantor18-digsig.conf$)'
```

Перезагрузите сервер после успешной сборки и проверки образа.

```bash
sudo systemctl reboot
```

## Проверка после загрузки

```bash
sudo cat /sys/digsig/elf_mode /sys/digsig/elf_verification_mode
sudo -u postgres /usr/lib/postgresql/18/bin/initdb --version
sudo -u postgres /usr/lib/postgresql/18/bin/postgres --version
sudo journalctl -k -b -g 'DIGSIG'
sudo journalctl -k -b -g 'digsig\.search_(keysource|mode)|/sys/digsig/certs'
```

Успешная проверка показывает режимы `1` и `2` и версии обеих программ. В журнале ядра не должно быть новых отказов для этих запусков. При обновлении Tantor подготовьте подписи для новой версии, пересоберите initramfs и повторите проверку после загрузки.

На `172.21.8.5` эта схема проверена 8 декабря 2026 года для пакета `tantor-be-server-18 18.1.0`. После загрузки ядро приняло ключ из `certs` и загрузило 151 подпись. Обе команды с `--version` вернули код `0`. Дополнительно `initdb` создал временный кластер, а `postgres --single` выполнил запрос версии в нём. За время проверки новых отказов DIGSIG не было. Журналы и резервные копии сохранены в `/var/backups/tantor18-digsig.mRlKNLTA`.

## Как добавить или обновить подпись одного файла

Подписывайте ELF после установки или обновления файла. Используйте тот же ключ, чей открытый ключ уже загружен из `/etc/digsig/certs/`. В примере подписывается библиотека `pg_variables.so`. Для другого файла замените значение `elf`. Если подписание выполняется на отдельной машине, подпишите копию с теми же байтами и проверьте совпадение SHA-256 с файлом на сервере. Передайте на сервер только полученный файл `.sign`.

### Создание подписи

Задайте `SIGNING_FPR` как полный отпечаток ключа. Создавайте подпись во временном каталоге, чтобы старая подпись оставалась доступной до проверки новой.

```bash
elf=$(readlink -e -- /opt/tantor/db/18/lib/postgresql/pg_variables.so)
stage=$(mktemp -d)
sha256sum -- "$elf"

bsign --sign --detached --detached-path="$stage" \
  --pgoptions="--local-user $SIGNING_FPR" "$elf"
bsign --verify --detached --detached-path="$stage" "$elf"
```

Для запуска без терминала используйте параметры `bsign -N` и GnuPG из раздела «Ключ и подписи».

### Установка и загрузка в работающее ядро

Выполните на сервере после успешной проверки `bsign`. Задайте `sig` как путь к подготовленному файлу `.sign`. При подписании на самом сервере используйте файл из `$stage`.

```bash
elf=$(readlink -e -- /opt/tantor/db/18/lib/postgresql/pg_variables.so)
sha256sum -- "$elf"
name="$(printf '%s' "$elf" | tr / @).sign"
sig=${sig:-"${stage:?укажите каталог подписи или задайте sig}/$name"}
dst="/etc/digsig/external_sig/nikiet-tantor18/$name"

# При обновлении сохранить прежнюю подпись вне дерева external_sig.
if sudo test -f "$dst"; then
  backup=$(sudo mktemp -d /var/backups/digsig-signature.XXXXXXXX)
  sudo cp -a -- "$dst" "$backup/"
fi

sudo install -m 0644 -- "$sig" "$dst"
sudo sh -c 'cat "$1" > /sys/digsig/external_sig' sh "$dst"
```

Если ядро вернуло «Файл существует», запись с таким хешем уже загружена. Проверьте запуск или загрузку файла. При обновлении ELF старая запись в памяти ядра может сохраняться до перезагрузки. В новый initramfs должна попасть текущая подпись.

Для библиотеки PostgreSQL проверку можно выполнить отдельным сеансом `psql`. На `18/acmp` используется сокет `/tmp` и порт `5432`.

```bash
since=$(date '+%Y-%m-%d %H:%M:%S')
sudo -u postgres /usr/lib/postgresql/18/bin/psql -X --no-password \
  -h /tmp -p 5432 -d postgres -v ON_ERROR_STOP=1 -c "LOAD 'pg_variables';"
sudo journalctl -k -b --since "$since" --no-pager -g 'DIGSIG.*pg_variables'
```

Если свежая попытка после регистрации подписи даёт `WAS_ALREADY_VERIFIED_AND_FAILED`, ядро помнит отказ для прежнего inode. Чтобы проверить файл повторно без перезагрузки, можно атомарно заменить его побайтно идентичной копией с теми же правами, владельцем и расширенными атрибутами. Пример рассчитан на обычный файл с одной жёсткой ссылкой. Перед заменой убедитесь, что пакетный менеджер или установщик одновременно его не обновляет.

```bash
sudo bash -s -- "$elf" <<'EOF'
set -euo pipefail
elf=$1
[[ -f "$elf" && ! -L "$elf" && $(stat -c '%h' "$elf") == 1 ]]
copy=$(mktemp "${elf}.XXXXXXXX")
trap 'rm -f -- "$copy"' EXIT
cp --preserve=all -- "$elf" "$copy"
cmp -- "$elf" "$copy"
[[ $(stat -c '%a:%u:%g:%Y' "$elf") == $(stat -c '%a:%u:%g:%Y' "$copy") ]]
diff -u <(getfattr -dm- --absolute-names "$elf" | sed '/^# file:/d') \
        <(getfattr -dm- --absolute-names "$copy" | sed '/^# file:/d')
mv -fT -- "$copy" "$elf"
EOF
```

Повторите `LOAD` или проверку запуска. Затем подготовьте подпись к следующей загрузке системы и убедитесь, что в образе есть именно этот файл.

```bash
kernel=$(uname -r)
sudo update-initramfs -u -k "$kernel"
sudo lsinitramfs "/boot/initrd.img-$kernel" | grep -Fx -- "${dst#/}"
```

## Как добавить или обновить подписи каталога с ПО

Пример для `/home/jcjs` на сервере, где собственный ключ уже загружен и действуют `elf_mode=1` и `elf_verification_mode=2`. Подписывайте содержимое доверенной поставки после завершения установки. Ведите отдельный каталог подписей для каждого приложения. В этом примере он называется `/etc/digsig/external_sig/nikiet-jcjs`.

### Составление списка ELF

Выполните команды в одном административном сеансе с уровнем целостности `63`. Обход ограничен файловой системой приложения и обычными файлами. В список попадут ELF типов `EXEC` и `DYN`, в том числе PIE и плагины.

```bash
set -euo pipefail
umask 077
export LC_ALL=C
app=/home/jcjs
app_user=jcjs
dest=/etc/digsig/external_sig/nikiet-jcjs
keydir=/var/backups/tantor18-digsig.mRlKNLTA
export GNUPGHOME="$keydir/gnupg"
fpr=$(cat "$keydir/key-fingerprint")
work=$(mktemp -d /var/backups/jcjs-digsig.XXXXXXXX)
mkdir -- "$work/signatures" "$work/staging"

test "$(readlink -e -- "$app")" = "$app"
find "$app" -xdev -type f -print0 | sort -z |
  while IFS= read -r -d '' elf; do
    if readelf -h -- "$elf" 2>/dev/null |
       awk '$1 == "Type:" && ($2 == "EXEC" || $2 == "DYN") { found=1 } END { exit !found }'; then
      [[ "$elf" != *$'\n'* && "$elf" != *@* ]]
      printf '%s\n' "$elf"
    fi
  done > "$work/elf-files"
test -s "$work/elf-files"
cat "$work/elf-files"
```

### Подписание и проверка комплекта

Просмотрите список перед подписанием. Право чтения исходного файла в примере проверяется от имени пользователя приложения `jcjs`, а временная копия находится в каталоге, доступном только `root`. Для другой машины задайте расположение своего хранилища ключа и файла с паролем.

```bash
sig_name() { printf '%s' "$1" | tr / @; }
snapshot="$work/staging/elf"
while IFS= read -r elf; do
  test "$(readlink -e -- "$elf")" = "$elf"
  runuser -u "$app_user" -- cat -- "$elf" > "$snapshot"
  cmp -- "$snapshot" "$elf"
  bsign -N --sign --detached --detached-path="$work/staging" \
    --pgoptions="--batch --pinentry-mode loopback --passphrase-file $keydir/key-passphrase --local-user $fpr" \
    "$snapshot"
  mv -T -- "$work/staging/$(sig_name "$snapshot").sign" \
    "$work/signatures/$(sig_name "$elf").sign"
  bsign -N --verify --detached --detached-path="$work/signatures" "$elf"
done < "$work/elf-files"
rm -- "$snapshot"
```

### Обновление подписей на сервере

Сохраните прежний комплект вне дерева `external_sig`, даже если меняется только часть файлов. После установки нового комплекта уберите из выделенного каталога приложения устаревшие `.sign`. Это нужно, если бинарник удалили или переместили. При обновлении файла по тому же пути новая подпись заменит старую.

```bash
if [[ -e "$dest" || -L "$dest" ]]; then
  [[ -d "$dest" && ! -L "$dest" && $(readlink -e -- "$dest") == "$dest" ]]
  cp -a -- "$dest" "$work/previous-signatures"
fi

install -d -m 0755 -- "$dest"
install -m 0644 -- "$work/signatures/"*.sign "$dest/"
for old in "$dest/"*.sign; do
  [[ -e "$work/signatures/${old##*/}" ]] || rm -- "$old"
done

for sig in "$dest/"*.sign; do
  if ! { cat "$sig" > /sys/digsig/external_sig; } 2>"$work/digsig-error"; then
    grep -Fq 'File exists' "$work/digsig-error" || { cat "$work/digsig-error" >&2; exit 1; }
  fi
done
```

Сообщение `File exists` означает, что запись уже есть в ядре. При обновлении или удалении файлов прежние хеши могут оставаться в памяти до перезагрузки. Такой бэкап подписей служит для отката только вместе с файлами ПО той же версии.

### Проверка работающего ядра и initramfs

Проверьте каждый путь без запуска приложения. Если ядро возвращает `WAS_ALREADY_VERIFIED_AND_FAILED`, примените процедуру из раздела про один файл или перезагрузитесь после проверки нового initramfs. При замене inode обязательно сохраняйте расширенные атрибуты, включая `security.capability` у `jCjSService`.

```bash
while IFS= read -r elf; do
  if printf '%s' "$elf" > /sys/digsig/verify_path_sign; then
    printf 'OK\t%s\n' "$elf"
  else
    printf 'FAIL\t%s\n' "$elf"
  fi
done < "$work/elf-files" | tee "$work/kernel-verification.tsv"

kernel=$(uname -r)
update-initramfs -u -k "$kernel"
lsinitramfs "/boot/initrd.img-$kernel" > "$work/initramfs-files"
while IFS= read -r elf; do
  grep -Fx -- "${dest#/}/$(sig_name "$elf").sign" "$work/initramfs-files"
done < "$work/elf-files"
```

На `172.21.8.5` ядро приняло все 29 подписей jCjS, включая 6 программ и 23 плагина. Все 29 файлов `.sign` проверены в initramfs. Рабочий журнал находится в `/var/backups/jcjs-digsig.zqcmZuCm/kernel-verification.tsv`.

## Откат

Восстановите резервную копию `/etc/digsig/digsig_initramfs.conf`, уберите добавленные открытый ключ, каталог подписей Tantor и файл `/etc/modprobe.d/nikiet-tantor18-digsig.conf`. Пересоберите initramfs для нужного ядра и перезагрузитесь. Если система не загружается, используйте консоль восстановления и сохранённый до изменений образ initramfs.

[Документация Astra по ЗПС](https://docs.astralinux.ru/latest/szi/szi/cse/) · [Описание режимов проверки ELF](https://wiki.astralinux.ru/download/attachments/371790129/3.8_nocert_Ruk_KSZ_1.pdf#page=172)
