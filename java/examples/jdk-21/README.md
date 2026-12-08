# Java 21 и Maven через Docker Compose

Локальная среда разработки на Java 21: JDK и Maven работают в контейнере, исходники находятся на хосте, а зависимости Maven сохраняются в именованном томе.

## Перед началом

Нужны Docker с Compose в режиме Linux-контейнеров, подключение к интернету для загрузки образа и зависимостей, а также свободное место для них. Устанавливать JDK и Maven на хост не требуется. Команды ниже подходят для PowerShell и Bash.

Образ `maven:3.10.2-eclipse-temurin-21` содержит Eclipse Temurin JDK 21 и Maven 3.10.2. Тег получает обновления JDK в пределах Java 21. Эта версия Java относится к выпускам с длительной поддержкой (LTS).

Каталог [src](src/README.md) подключается к `/app` с правом записи. Контейнер работает от `root`, поэтому в Linux созданные файлы могут принадлежать `root`. Не используйте эту конфигурацию для production. Порты на хост не публикуются.

## Запуск

Перейдите из корня репозитория в каталог примера:

```bash
cd java/examples/jdk-21
```

Все последующие команды выполняйте из этого каталога. Проверьте конфигурацию, запустите сервис `java-21` и убедитесь, что JDK и Maven доступны:

```bash
docker compose config --quiet
docker compose up -d java-21
docker compose exec java-21 java -version
docker compose exec java-21 mvn -version
```

В выводе ожидаются Java `21.x`, Eclipse Temurin и Maven `3.10.2`. Команда `tail -f /dev/null` держит контейнер запущенным для выполнения команд через `exec`; приложение автоматически не запускается. Политика `restart: "no"` отключает автоматический перезапуск контейнера.

## Создание и запуск Maven-приложения

Если каталог `src/hello-world` ещё не существует, создайте консольное приложение для проверки окружения. При первом запуске Maven загрузит архетип и зависимости в именованный том:

```bash
docker compose exec java-21 mvn -B archetype:generate -DgroupId=com.example -DartifactId=hello-world -DarchetypeArtifactId=maven-archetype-quickstart -DarchetypeVersion=1.5 -DinteractiveMode=false
```

Файлы появятся на хосте в `src/hello-world`. Изменяйте их локальным редактором. Локальные проекты и результаты сборки исключены из Git через [правила каталога](src/.gitignore).

Запустите тесты и скомпилируйте проект с уровнем языка Java 21, затем запустите приложение:

```bash
docker compose exec java-21 mvn -B -f hello-world/pom.xml -Dmaven.compiler.release=21 test
docker compose exec java-21 java -cp hello-world/target/classes com.example.App
```

**Проверка результата:** Maven выводит `BUILD SUCCESS`, а приложение — `Hello World!`. Параметр `maven.compiler.release=21` задаёт версию Java для компиляции этого проекта; для постоянной настройки добавьте его в качестве свойства в `pom.xml`.

Для существующего проекта скопируйте его в `src` и замените `hello-world` в командах на имя его каталога. Проект должен поддерживать Java 21 и сборку в Linux-контейнере.

## Остановка

Остановите сервис и удалите контейнер. Исходники на хосте и кэш Maven в томе сохранятся:

```bash
docker compose down
```

Для повторного запуска используйте команды из раздела «Запуск».

## Удаление кэша

Следующая команда безвозвратно удалит именованный том с локальным репозиторием Maven этого примера. При следующей сборке зависимости потребуется скачать заново. Исходники в `src` останутся на хосте:

```bash
docker compose down --volumes
```

## Источники

- [Официальный образ Maven](https://hub.docker.com/_/maven) — доступные теги, назначение образа и сохранение локального репозитория Maven в томе.
- [Поддержка Eclipse Temurin](https://adoptium.net/support/) — сроки поддержки Java 21 и обновлений JDK.
- [Maven за пять минут](https://maven.apache.org/guides/getting-started/maven-in-five-minutes.html) — создание проекта из архетипа, запуск тестов и настройка `maven.compiler.release`.
