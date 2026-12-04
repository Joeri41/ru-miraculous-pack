# Ru Miraculous · Server Edition

**[Скачать Ru-Miraculous-Starter.zip](https://github.com/Joeri41/ru-miraculous-pack/raw/refs/heads/main/Ru-Miraculous-Starter.zip)**

Манифесты Packwiz для Minecraft 1.20.1 / Forge 47.4.28. Моды скачиваются с CurseForge и Modrinth; их файлы и данные сервера в репозитории не хранятся.

**Сервер:** `rumiraculous.millida.host`  
**Версия:** Minecraft **1.20.1**, Forge **47.4.28**, **Java 17**.

## Prism Launcher: обновление при запуске

1. Скачайте стартовый ZIP по ссылке выше.
2. В Prism Launcher выберите **Добавить сборку → Импорт** и укажите ZIP целиком, не распаковывая.
3. Запустите сборку с Java 17. Packwiz скачает моды и русификатор при первом запуске. Дальше он проверяет обновления сам.

## TLauncher: обновление перед запуском игры

Стартовый ZIP не нужно импортировать в TL MODS. Из архива понадобится только файл обновлятора.

1. Выберите **Forge 1.20.1 (47.4.28)** и отдельную папку игры для Ru Miraculous, чтобы не смешать моды с другими сборками. Откройте эту папку через **Open folder** в лаунчере.
2. Распакуйте стартовый ZIP. Скопируйте `packwiz-installer-bootstrap.jar` из папки `.minecraft` внутри архива в **корень выбранной папки игры**, не в `mods`.
3. Закройте Minecraft, откройте PowerShell в этой папке и выполните:

   ```powershell
   java -jar .\packwiz-installer-bootstrap.jar https://joeri41.github.io/ru-miraculous-pack/pack.toml
   ```

   Если команда `java` не находится или `java -version` показывает другую версию, используйте полный путь к `java.exe` из Java 17.
4. Дождитесь окончания обновления, затем запустите Forge из TLauncher и зайдите на `rumiraculous.millida.host`. Перед следующей игрой достаточно повторить команду из шага 3. Скачивать новый ZIP не нужно: Packwiz докачивает только изменившиеся файлы.

## Для администратора

Обновите нужные версии в Packwiz, проверьте совместимость на копии, выполните `packwiz refresh` и опубликуйте манифесты в `main`. При изменении общих модов обновляйте и сервер. Адрес `pack.toml` должен остаться прежним.

[Документация Packwiz](https://packwiz.infra.link/tutorials/installing/packwiz-installer/) · [Как найти папку игры в TLauncher](https://tlauncher.org/en/install-mods.html)
