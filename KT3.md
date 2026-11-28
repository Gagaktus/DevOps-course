# КТ 3. CI/CD

Работай в ветке `KT3`. Для этой КТ достаточно GitHub Actions. [Условия задания](practicals/KT3.md)

## K3-01. Ветки

`KT3 → pull request → проверка → main`

После `push` или открытия PR запускается Student CI. Он прогоняет тесты, затем собирает образ. Continuous Delivery готовит версию к выпуску по решению человека. Continuous Deployment автоматически разворачивает готовую версию. Наш workflow заканчивается на сборке. Для одной учебной работы хватает короткой ветки. В Git-flow есть ещё `develop`, `release` и `hotfix`. Схема и ответ есть в [K3-01](evidence/K3-01.md).

## K3-02. Первый запуск

1. Открой **Actions → Student CI** и выбери зелёный запуск ветки `KT3`. Если GitHub предлагает включить Actions, включи их.
2. В запуске запиши событие, SHA коммита, runner `ubuntu-latest` и строку с версией Python. `checkout` скачивает файлы, `setup-python` готовит Python. Job — группа шагов, step — одно действие.
3. Сохрани ссылку и вывод в [K3-02](evidence/K3-02.md). `python --version` показывает версию. Приложение проверяет следующий шаг с `unittest`.

## K3-03 и K3-04. Тест и сборка

Workflow уже запускает эту команду и собирает образ после успешных тестов.

```text
python -m unittest discover -s tests -p test_app.py -v
```

Для каждого изменения можно использовать редактор GitHub и кнопку **Commit changes** в ветке `KT3`. Такой коммит сразу запускает проверку.

1. В [tests/test_app.py](tests/test_app.py) найди `test_create_request` и замени только `self.assertEqual(status, 201)` на `self.assertEqual(status, 200)`. Сделай commit и push в `KT3`.
2. В Student CI открой красный запуск. Найди `AssertionError: 201 != 200`. Проверь, что `test` упал, а `build` пропущен из-за `needs: test`.
3. Верни `201`, сделай новый commit и push. Проверь, что оба job зелёные. Тег `devops-student:<SHA>` привязывает образ к коммиту. Образ находится на временном runner и исчезнет вместе с ним.
4. Запиши SHA, ссылки на оба прогона и нужные строки лога в [K3-03](evidence/K3-03.md) и [K3-04](evidence/K3-04.md). Прогоны можно использовать в обоих отчётах.

## K3-05. Ошибка сборки

1. В [student-ci.yml](.github/workflows/student-ci.yml) в команде `docker build` замени `lab/Dockerfile` на `lab/MissingDockerfile`. Сделай commit и push.
2. Проверь, что `test` прошёл, а `build` упал. Скопируй первую строку ошибки про отсутствующий Dockerfile.
3. Верни `lab/Dockerfile`, сделай commit и push. Сохрани ссылку на ошибку и исправленный запуск в [K3-05](evidence/K3-05.md).

Для сдачи обнови отчёты фактическими результатами и открой PR из `KT3` в `main` своей копии. [Правила сдачи](docs/SUBMISSION.md)
