# AngelVisuals — Fabric 1.21.11, Java 21

Клиентский мод: HUD, бинды, ангелы-компаньоны.
Нужны: Fabric Loader 0.18.1+, Fabric API, GeckoLib 5.4+ (для 1.21.11).

## Сборка через GitHub Actions (проще всего)
1. Создайте репозиторий и загрузите в него СОДЕРЖИМОЕ папки AngelVisuals,
   включая скрытую папку `.github` (удобно через github.dev или Codespaces).
2. Вкладка Actions → build → дождитесь зелёной галочки.
3. Скачайте артефакт AngelVisuals.

## Сборка в Google Colab
Загрузите AngelVisuals.zip в Colab и выполните:

    !apt-get -qq install openjdk-21-jdk-headless > /dev/null
    !unzip -oq AngelVisuals.zip
    %cd AngelVisuals
    !JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64 bash gradlew build --no-daemon
    from google.colab import files
    files.download('build/libs/angelvisuals-1.0.0.jar')

Локально: `./gradlew build` (Windows: `gradlew.bat build`).

## Установка
В `.minecraft/mods/` положите `angelvisuals-1.0.0.jar` из `build/libs/`,
а также Fabric API и GeckoLib.

## Управление
- Правый Shift — меню.
- `/angel summon | dismiss | follow | stay | attack | menu`

## Свои скины
Положите обычный скин Minecraft (PNG 64×64, старый 64×32 или HD) в
`.minecraft/angelvisuals/skins/` и выберите его на вкладке Angels (ЛКМ / ПКМ листают).
Мод уменьшит его до размера ангела. Второй слой и тонкие руки (Alex) поддерживаются.

## Нимб
На вкладке Angels отдельно настраиваются форма (или «Нет»), цвет и размер.

## Ограничения
- Ангел виден только вам.
- Урон он наносит только в одиночной игре и в открытом вами LAN-мире.
  На сервере атака лишь визуальная: настоящий урон без серверного мода означал бы чит.
- Нейтральных мобов (эндермены, зомбифицированные пиглины и т. п.) ангел не трогает.
- Броня только косметическая. Без меча урон вдвое меньше.

## Слабый ПК
Отключите график FPS и ауру, поставьте FPS анимации 10 и одного ангела.
