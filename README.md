# stepik_auto_tests_course

Учебные автотесты с курса на Stepik по автоматизации тестирования на Python и Selenium.

Тут собраны задания, которые я делал по ходу курса: от первых скриптов на чистом Selenium до тестов на pytest с фикстурами, маркировками и выбором браузера.

## Что внутри

### `01_selenium_scripts/` — базовые скрипты на Selenium
- `lesson1_registration_xpath.py` — заполнение формы регистрации по XPath и проверка текста на странице
- `lesson2_get_attribute.py` — чтение атрибута элемента (`get_attribute`), чекбокс и радиокнопка
- `lesson3_dropdown_select.py` — выбор значения из выпадающего списка (`Select`)
- `lesson4_execute_script_scroll.py` — прокрутка страницы через `execute_script`
- `lesson5_file_upload.py` — загрузка файла (`file.txt`) в форму
- `lesson6_alert_confirm.py` — работа со всплывающим окном (`alert`)
- `lesson7_window_switch.py` — переключение на новую вкладку браузера
- `lesson8_explicit_waits.py` — явные ожидания (`WebDriverWait` и `expected_conditions`)

### `02_pytest_and_unittest/` — тесты на unittest и pytest
- `test_01_registration_unittest.py` — проверка формы регистрации через `unittest`
- `test_02_setup_teardown.py` — открытие и закрытие браузера через `setup_class` / `setup_method`
- `test_03_fixture_basic.py` — простая фикстура в `pytest`
- `test_04_fixture_yield_scope.py` — фикстура с `yield` и `scope="class"`
- `test_05_fixture_autouse.py` — порядок запуска фикстур и `autouse=True`
- `test_06_marks.py` — маркировки `@pytest.mark.smoke` и `@pytest.mark.regression`
- `test_07_xfail_skip.py` — пропуск тестов (`skip`) и ожидаемое падение (`xfail`)
- `test_08_marks_combined.py` — комбинирование маркировок в тестовых классах
- `test_09_conftest_browser.py` — тест, который берёт фикстуру `browser` из `conftest.py`
- `test_10_stepik_parametrize.py` — параметризация `@pytest.mark.parametrize` на примере авторизации и отправки ответа на Stepik (вместо реальных логина и пароля стоят заглушки)
- `test_11_rerun_example.py` — пара тестов (успешный и падающий) для проверки перезапуска через `--reruns`

### Конфиги в корне
- `conftest.py` — фикстура `browser` с опцией `--browser_name` (по умолчанию `chrome`, можно передать `firefox`)
- `pytest.ini` — список кастомных марок, чтобы pytest не выдавал предупреждения
- `requirements.txt` — нужные библиотеки

## Как запустить

Нужен Python 3 и установленный Chrome (или Firefox).

1. Склонировать репозиторий и перейти в папку:
   ```bash
   git clone https://github.com/quant0s/stepik_auto_tests_course.git
   cd stepik_auto_tests_course
   ```

2. Создать виртуальное окружение и поставить зависимости:
   ```bash
   python -m venv .venv
   .venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. Примеры запуска:
   - Обычный скрипт на Selenium:
     ```bash
     python 01_selenium_scripts/lesson1_registration_xpath.py
     ```
   - Тест через pytest (в Chrome по умолчанию):
     ```bash
     pytest 02_pytest_and_unittest/test_09_conftest_browser.py
     ```
   - То же самое в Firefox:
     ```bash
     pytest --browser_name=firefox 02_pytest_and_unittest/test_09_conftest_browser.py
     ```
   - Только тесты с меткой `smoke`:
     ```bash
     pytest -m smoke 02_pytest_and_unittest/test_06_marks.py
     ```
   - Перезапуск упавших тестов:
     ```bash
     pytest --reruns 1 02_pytest_and_unittest/test_11_rerun_example.py
     ```