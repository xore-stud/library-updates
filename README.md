# Обновления Android-приложения

Официальный репозиторий выпусков: https://github.com/xore-stud/library-updates
Манифест: updates/stable.json. Пока published=false: ссылки на несуществующий APK нет.

## Когда будет готов официальный выпуск

1. Ответственный собирает APK с постоянным приватным release-ключом.
2. Создаёт Release с тегом версии и прикладывает подписанный APK как asset.
3. После публикации проверяет скачивание APK по его настоящему адресу.
4. Обновляет stable.json: schema_version=1, published=true, version_code, version_name,
   min_android_api, apk_url, size_bytes, sha256, notes.
5. version_code должен быть больше прежнего; все APK для обновления подписываются одним ключом.

Не загружайте ключ подписи, пароль, токены или APK в Git-историю. APK размещается в Releases.
Редакторам PDF не нужен доступ к этому репозиторию на запись.
Debug APK из разработки не является официальным production-выпуском.
