# КТ 4. Мониторинг и Ansible

Работай в ветке `KT4`. Команды запускай из корня репозитория при работающем Docker Desktop. [Условия задания](practicals/KT4.md)

## K4-01. Запуск и логи

```powershell
docker build -f docker/bootstrap.Dockerfile -t devops-course:base lab
docker compose -f compose.student.yaml up -d
docker compose -f compose.student.yaml ps
```

Открой [Мастерскую](http://localhost:8080), отправь заявку и запиши её номер и время. Посмотри логи `web` и `api` около этого времени. Сохрани две строки, связанные с заявкой.

```powershell
docker compose -f compose.student.yaml logs --tail=30 web api
```

Сравни `/health` и `/api/requests` на `localhost:8080`. Первый проверяет, что `web` отвечает. Второй проверяет и связь с `api`, и чтение заявок. Сохрани результаты в [K4-01](evidence/K4-01.md).

## K4-02. Prometheus и Grafana

```powershell
docker compose -f compose.student.yaml --profile monitoring up -d
```

1. Открой [Prometheus Targets](http://localhost:9090/targets). Проверь, что обе цели `UP`, и в Prometheus выполни `up{job="workshop"}`.
2. В [Grafana](http://localhost:3000) создай dashboard и добавь панель **Time series** с источником **Workshop Prometheus**. Запусти первый запрос, затем замени его вторым. Назови панель `Запросы web в секунду` и выбери единицу `requests/sec`.

   ```promql
   devops_http_requests_total{role="web",status="200"}
   rate(devops_http_requests_total{role="web",status="200"}[1m])
   ```

3. Несколько раз нажми «Обновить список» в Мастерской. Подожди 30–60 секунд, запиши изменение в [K4-02](evidence/K4-02.md) и экспортируй dashboard в `evidence/K4-02-dashboard.json`.

`up` показывает, удалось ли собрать метрики. Счётчик растёт с каждым подходящим ответом, а `rate` показывает скорость роста в секунду. Счётчик хранится в памяти процесса, заявки — в томе `requests`.

## K4-03. Ansible

В [ansible/banner.yml](ansible/banner.yml) подставь свой код студента вместо `student-code`. Запусти каждую команду `run` дважды.

```powershell
docker build -f docker/ansible.Dockerfile -t devops-course-ansible:base .
docker compose -f compose.student.yaml run --rm ansible demo.yml
docker compose -f compose.student.yaml run --rm ansible banner.yml
```

Во втором запуске каждого playbook найди `changed=0`. Открой [banner](http://localhost:8080/api/banner), затем измени `workshop_message`, запусти `banner.yml` ещё раз и обнови страницу. Запиши результаты в [K4-03](evidence/K4-03.md). Ansible работает с `localhost` внутри контейнера и пишет в общий том. Для удалённого сервера потребовались бы его адрес в inventory и SSH-доступ.

## K4-04. Остановка и восстановление API

1. Запиши номер старой заявки при включённом мониторинге. Выполни `docker compose -f compose.student.yaml stop api` и нажми «Обновить список». В браузере можно проверить код ответа на вкладке **Network**.
2. Через 10–15 секунд проверь `up{job="workshop",instance="api:8000"}` и `devops_http_requests_total{role="web",status="503"}`. Найди `upstream_unavailable` в выводе `docker compose -f compose.student.yaml logs --tail=30 web`.
3. Выполни `docker compose -f compose.student.yaml start api`. Дождись `UP`, найди старую заявку и создай новую. Запиши в [K4-04](evidence/K4-04.md), что сломалось, почему и как ты проверил восстановление. `start api` запускает тот же контейнер.

## K4-05. Что показать на защите

В разделе «Мой результат» в README добавь команды запуска, ссылки на отчёты и на реальный зелёный запуск Student CI. Покажи цепочку `коммит → тесты → образ → Compose → метрики и логи → восстановление API`. Объясни, что `web` обращается к `api:8000`, а база хранится в томе `requests`. Покажи изменение banner и запиши свой результат в [K4-05](evidence/K4-05.md). Перед выпуском можно прогнать создание заявки в тестовой среде на собранном образе.

Для сдачи открой PR из `KT4` в `main` своей копии и перечисли выполненные задания. [Правила сдачи](docs/SUBMISSION.md)
