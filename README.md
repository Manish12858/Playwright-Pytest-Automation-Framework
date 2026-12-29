# Playwright + Pytest Automation Framework

UI and API test automation in **Python** using **Playwright** and **Pytest**.
I built this while learning test automation, step by step from pytest basics to a small framework with Page Object Model, API + UI end-to-end tests, network mocking, data-driven tests and BDD.

Tests run against the public practice apps on [rahulshettyacademy.com](https://rahulshettyacademy.com) (e-commerce client app, login page practice and automation practice pages).

## Tech stack

- Python 3.12
- Playwright (sync API) with `pytest-playwright`
- Pytest: fixtures, markers, parametrize, custom command line options
- `pytest-bdd` for Gherkin feature files
- `pytest-xdist` for parallel runs, `pytest-html` for HTML reports

## What is covered

| Area | File |
|---|---|
| Pytest fixtures (`scope`, `yield` teardown), `conftest.py`, `smoke` / `skip` markers | `pytestDir/` |
| Browser, context and page, core locators (`get_by_label`, `get_by_role`, `get_by_text`), Chromium and Firefox | `test_playwrightBasics.py` |
| Dynamic cart validation, child window / popup handling | `test_UIValidations_1.py` |
| Hidden elements, alert dialogs, mouse hover, iframes, web table lookup | `test_MoreValidations.py` |
| Create order through API, then verify it in the UI | `test_web_api.py`, `utils/apiBase.py` |
| Network interception: mock API response, change request URL, login with token in local storage | `test_Network1.py`, `test_Network2.py` |
| Framework test: Page Object Model + API utils + JSON test data + parametrize | `test_framework_web_api.py`, `pageObjects/`, `utils/apiBaseFramework.py`, `data/credentials.json` |
| BDD scenario outline for the order flow | `features/orderTransaction.feature`, `test_pytest-bddTest.py` |

## Project structure

```
├── pytestDir/                    # pytest basics (fixtures, conftest, markers)
│   ├── conftest.py
│   ├── test_PyTestValidation.py
│   └── test_2PyTestValidation.py
├── playwright/
│   ├── conftest.py               # --browser_name / --url_name options, browserInstance fixture
│   ├── data/credentials.json     # test users for data-driven run
│   ├── features/                 # BDD feature files
│   ├── pageObjects/              # login, dashboard, orders history, order details pages
│   ├── utils/                    # API helpers (login token, create order)
│   └── test_*.py
├── pytest.ini
└── requirements.txt
```

## Setup

```bash
git clone https://github.com/Manish12858/Playwright-Pytest-Automation-Framework.git
cd Playwright-Pytest-Automation-Framework
pip install -r requirements.txt
playwright install
```

**Login details:** the email and password in the code (`testuser@example.com` / `Test@1234`) are dummy values. Register your own account on https://rahulshettyacademy.com/client and put it in `playwright/data/credentials.json`, `features/orderTransaction.feature`, `utils/apiBase.py` and the network / web api tests before running them.

## Running tests

Run the Playwright tests from inside the `playwright` folder (the JSON data file is read with a relative path):

```bash
cd playwright

# all tests in headed mode
pytest --headed

# only smoke tests, on chrome, 3 in parallel, with trace and HTML report
pytest --browser_name chrome -m smoke -n 3 --tracing on --html=report.html

# run on firefox
pytest test_framework_web_api.py --browser_name firefox

# BDD scenario
pytest test_pytest-bddTest.py
```

Pytest basics:

```bash
cd pytestDir
pytest -v -s
```

`report.html` and the trace files are generated on each run, so they are not committed.

## Running in Jenkins

I wanted the tests to run on their own instead of me running pytest by hand every time, so I added a Jenkinsfile. It's a simple declarative pipeline, nothing fancy.

What it does:

1. Checks out the repo
2. Creates a virtual env and installs everything from requirements.txt (and the Playwright browsers)
3. Runs the pytest basics in `pytestDir`
4. Runs the Playwright tests from the `playwright` folder on the browser and marker you pick
5. Saves `report.html` and the JUnit results after every build, even if a test fails

### How I run it locally

I run Jenkins in Docker on my Mac. The normal Jenkins image doesn't have Python, so I made a small Dockerfile on top of it:

```
FROM jenkins/jenkins:lts
USER root
RUN apt-get update && apt-get install -y python3 python3-venv python3-pip \
 && pip3 install --break-system-packages playwright \
 && playwright install-deps chromium firefox
USER jenkins
```

Build and start it:

```
docker build -t jenkins-py .
docker run -d -p 8080:8080 -v jenkins_home:/var/jenkins_home --name jenkins jenkins-py
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

Then:

- Open http://localhost:8080, paste the password from the last command and install the suggested plugins
- New Item -> Pipeline -> "Pipeline script from SCM" -> Git -> this repo URL, branch `*/main`, script path `Jenkinsfile`
- `data/credentials.json` in the repo only has dummy logins. Make a free account on rahulshettyacademy.com/client, put that login in a local copy of the json and add it in Jenkins as a **Secret file** credential with the id `rsa-credentials`. The pipeline copies it over the dummy one before the tests run
- Click **Build Now** once so Jenkins picks up the parameters, after that use **Build with Parameters**, choose the browser (chrome / firefox) and the marker. Default is `smoke`, leave it empty to run everything

There's no screen inside the container, so the pipeline passes `--headless`. When I run pytest on my laptop without it, the browser opens like before.

The report shows up under the build's artifacts and the test results on the build page.
