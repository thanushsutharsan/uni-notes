# UniNotes - Academic Resource Marketplace

![All devices resposnive testing](static/images/testing/responsiveness/all-device-repsonsiveness.png)

## Introduction

UniNotes is a full-stack Django web application designed for university students who want a simple and organised way to access revision resources and manage their own study notes.

The application combines a study-note marketplace with a personal revision area. Students can register for an account, browse available study notes, search for resources, filter notes by subject, view individual note details and purchase resources through Stripe Checkout. Once a payment has been successfully confirmed, the purchased resource is added to the student's account and can be accessed through their personal purchase library.

Registered users can also create and manage their own private revision notes. These notes can be created, viewed, edited and deleted by their owner, providing full CRUD functionality while ensuring that users cannot access or modify another student's private revision content.

UniNotes uses Django, Python, HTML, CSS and JavaScript together with a relational database, Django authentication and Stripe payment processing to provide a complete full-stack application.

[Open the live UniNotes app](https://uni-notes-09bbb519e883.herokuapp.com/)

## Contents

- [Documentation](#documentation)
- [Deployment notes](#deployment-notes)

## Documentation

| # | Document | What it covers |
| --- | --- | --- |
| 1 | [Project background](docs/project-background.md) | Description, purpose, rationale and technologies used |
| 2 | [Users and user stories](docs/user-stories.md) | UX goals, target users, user stories and acceptance criteria |
| 3 | [Research](docs/research.md) | User research, competitor research and findings |
| 4 | [Project planning](docs/planning.md) | Strategy, scope and structure |
| 5 | [UX and interface design](docs/design.md) | Wireframes, interface planning and visual design |
| 6 | [Architecture and data model](docs/architecture.md) | Django apps, MVT, URLs and database design |
| 7 | [Features and implementation](docs/features.md) | CRUD, forms, authentication, checkout and API integration |
| 8 | [Security and code quality](docs/code-quality.md) | Security, defensive programming and code organisation |
| 9 | [Testing and evidence](docs/testing.md) | Testing strategy and automated Django tests |
| 10 | [Bug fixes and deployment](docs/bug-fixes.md) | Development fixes and Heroku deployment troubleshooting |
| 11 | [Version control and development](docs/version-control.md) | Git commits, development history and test-driven development evidence |

## Deployment notes

UniNotes is deployed on Heroku. The production application uses PostgreSQL, while local development uses SQLite by default.

The following instructions explain how to download, configure, run and deploy an independent copy of UniNotes.

### Prerequisites

Before setting up the application, ensure that the following are installed or available:

- Python 3.13
- Git
- GitHub account
- Heroku account
- Heroku CLI
- Stripe account with test API keys
- A suitable code editor, such as Visual Studio Code

### Clone or Download the Repository

1. Navigate to the [UniNotes GitHub repository](https://github.com/thanushsutharsan/uni-notes).
2. Select the green `Code` button.
3. Copy the HTTPS repository URL.
4. Open a terminal on your local machine.
5. Navigate to the directory where you want to store the project.
6. Clone the repository using the following command:

   ```bash
   git clone https://github.com/thanushsutharsan/uni-notes.git
   ```

7. Navigate into the project directory:

   ```bash
   cd uni-notes
   ```

Alternatively, select `Download ZIP` from the GitHub repository and extract the files onto your local machine.

### Local Development Setup

1. Open the project using your preferred code editor.

2. Create a virtual environment to isolate the project dependencies:

   ```bash
   python3 -m venv .venv
   ```

3. Activate the virtual environment.

   For macOS and Linux:

   ```bash
   source .venv/bin/activate
   ```

   For Windows PowerShell:

   ```powershell
   .venv\Scripts\Activate.ps1
   ```

4. Install the required dependencies from the project's `requirements.txt` file:

   ```bash
   pip install -r requirements.txt
   ```

5. Create a local `.env` file using the provided `.env.example` file.

   For macOS and Linux:

   ```bash
   cp .env.example .env
   ```

   For Windows PowerShell:

   ```powershell
   Copy-Item .env.example .env
   ```

6. Generate a unique Django secret key:

   ```bash
   python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
   ```

7. Configure the environment variables within the `.env` file.

   | Environment variable | Purpose |
   | --- | --- |
   | `SECRET_KEY` | Unique Django secret key |
   | `ALLOWED_HOSTS` | Permitted application hostnames |
   | `CSRF_TRUSTED_ORIGINS` | Trusted application origins |
   | `STRIPE_PUBLIC_KEY` | Stripe test publishable key |
   | `STRIPE_SECRET_KEY` | Stripe test secret key |
   | `STRIPE_WEBHOOK_SECRET` | Stripe webhook secret, if required |

   For local development, set `ALLOWED_HOSTS` to `localhost,127.0.0.1`.

   Sensitive credentials must not be committed to GitHub. The `.env` file is excluded from version control through `.gitignore`.

8. For local development, temporarily set `DEBUG = True` within `uninotes/settings.py`.

   Before committing or deploying any changes, restore `DEBUG = False`.

9. Apply the database migrations:

   ```bash
   python manage.py migrate
   ```

10. For a fresh database, load the demo subjects and study notes:

    ```bash
    python manage.py loaddata subjects studynotes
    ```

11. Start the Django development server:

    ```bash
    python manage.py runserver
    ```

12. Open the application in your browser using:

    [http://127.0.0.1:8000/](http://127.0.0.1:8000/)

The application should now be accessible locally. Developers can make changes to the application using their preferred code editor.

### Creating a GitHub Repository

To deploy an independent copy of UniNotes, the project can be uploaded to a new GitHub repository.

1. Sign into [GitHub](https://github.com/).
2. Select the `+` icon and select `New repository`.
3. Enter a repository name and description.
4. Select the preferred repository visibility.
5. Leave the README, licence and `.gitignore` initialisation options unselected, as these files may already be included within the project.
6. Select `Create repository`.
7. Copy the HTTPS URL of the newly created repository.

Alternatively, the original UniNotes repository can be forked directly through GitHub.

### Push the Project to GitHub

If the project was cloned from the original repository, update the remote repository URL:

```bash
git remote set-url origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
```

If the project was downloaded as a ZIP file, initialise Git and connect the new repository:

```bash
git init
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
```

Replace `YOUR-USERNAME` and `YOUR-REPOSITORY` with the appropriate GitHub username and repository name.

Before committing any changes, ensure that `DEBUG` is set to `False` and that sensitive credentials are excluded from version control.

Check the current repository status:

```bash
git status
```

Stage the project files:

```bash
git add .
```


Commit the changes using a descriptive commit message:

```bash
git commit -m "chore: prepare application for deployment"
```

Push the project to GitHub:

```bash
git push origin main
```

The project is now available through the new GitHub repository and can be connected to Heroku for deployment.

### Create a Heroku Application

1. Navigate to the [Heroku Dashboard](https://dashboard.heroku.com/).
2. Sign into your Heroku account.
3. Select `New` and then `Create new app`.
4. Enter a unique application name.
5. Select the preferred region.
6. Select `Create app`.

### Deploy to Heroku

1. Connect the UniNotes GitHub repository to your Heroku app and select the branch you want to deploy.
2. Attach a Heroku PostgreSQL database and confirm that `DATABASE_URL` is available in the app's Config Vars.
3. Ensure that `DEBUG = False` is set within `uninotes/settings.py`, add the Heroku hostname to `ALLOWED_HOSTS`, and configure `CSRF_TRUSTED_ORIGINS`, `SECRET_KEY` and the Stripe test keys in Config Vars.
4. Deploy the selected branch. The project's `Procfile` starts Django with Gunicorn.
5. Apply the database migrations from your terminal. Replace `YOUR_HEROKU_APP_NAME` with the app name shown in your Heroku dashboard.

   ```bash
   heroku run python manage.py migrate --app YOUR_HEROKU_APP_NAME
   ```

6. For a fresh database, load the demo subjects and study notes.

   ```bash
   heroku run python manage.py loaddata subjects studynotes --app YOUR_HEROKU_APP_NAME
   ```

7. Open the deployed app and check the homepage, browsing, registration, login, revision notes, and Stripe Checkout in test mode. Record the results and compare them with the same checks on your local version.

See [Heroku troubleshooting](docs/bug-fixes.md#jump-bugs-during-deployment) for the database, migration, and checkout issues encountered during deployment.

### Production Security Verification

To ensure that UniNotes was securely configured on Heroku, I carried out production configuration checks directly within the deployed environment rather than relying on my local development settings.

The verification carried out on 10 November 2026 confirmed that:

- `DEBUG` was set to `False`.
- The application successfully connected to PostgreSQL.
- Django had a configured `SECRET_KEY`.
- Sensitive configuration is designed to be loaded through environment variables.
- The local `.env` file and database files are excluded from version control through `.gitignore`.

Disabling DEBUG in production prevents users from viewing detailed Django error pages containing technical information about the application.

The production verification results and supporting screenshots can be found in [Configuration Evidence](docs/testing.md#configuration-evidence).

Further details about environment variables, secret key protection and security settings are available in [Security and Code Quality](docs/code-quality.md).

The configuration checks will be repeated following the final deployment to confirm that the submitted version uses the expected production settings.

### Testing

The latest recorded full Django test run passed all 16 automated tests with zero failures and zero errors, following the implementation of Stripe exception handling.

See [Testing and evidence](docs/testing.md) for the automated testing results, manual testing procedures and supporting evidence.

From the project root, with the virtual environment activated, run:

```bash
python manage.py check
python manage.py test
```

For manual testing, use two test accounts and a signed-out browser window.

1. Check the homepage, navigation, search and subject filtering.
2. Register, sign out and sign back in.
3. Create, view, edit and delete a revision note.
4. Upload an attachment and download it as the owner.
5. Open the attachment URL using another account and confirm access is denied.
6. Complete a Stripe test payment and download the purchased resource.
7. Cancel a separate checkout and confirm that no purchase is added.
8. Repeat these checks locally and on Heroku to compare their behaviour.

Full test results, screenshots and deployment checks are documented in
[Testing and evidence](docs/testing.md).

## Project Structure

```text
uni-notes-main/
│
├── assets/
│   └── wireframes/
│       ├── desktop-wireframes.png
│       ├── tablet-wireframes.png
│       └── mobile-wireframes.png
│
├── checkout/
│   ├── __init__.py
│   ├── apps.py
│   ├── models.py
│   ├── tests.py
│   ├── urls.py
│   ├── views.py
│   └── migrations/
│
├── docs/
│   ├── architecture.md
│   ├── bug-fixes.md
│   ├── code-quality.md
│   ├── design.md
│   ├── features.md
│   ├── planning.md
│   ├── project-background.md
│   ├── research.md
│   ├── testing.md
│   ├── user-stories.md
│   └── version-control.md
│
├── media/
│   └── study_notes/
│       ├── business_finance.pdf
│       ├── calculus_fundamentals.pdf
│       ├── cognitive_psychology.pdf
│       ├── contract_law.pdf
│       ├── data_structures.pdf
│       ├── database_systems.pdf
│       ├── marketing_principles.pdf
│       └── microeconomics.pdf
│
├── notes/
│   ├── __init__.py
│   ├── apps.py
│   ├── decorators.py
│   ├── forms.py
│   ├── models.py
│   ├── tests.py
│   ├── urls.py
│   ├── views.py
│   ├── fixtures/
│   │   ├── studynotes.json
│   │   └── subjects.json
│   ├── management/
│   │   └── commands/
│   │       └── seed_demo.py
│   └── migrations/
│
├── static/
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   └── nav.js
│   └── images/
│       ├── subjects/
│       ├── testing/
│       ├── in-dev-bugs/
│       ├── in-dep-bugs/
│       ├── uninotes-home-hero.png
│       └── uninotes-logo-pdf.png
│
├── templates/
│   ├── base.html
│   ├── checkout/
│   │   ├── cancel.html
│   │   └── success.html
│   ├── notes/
│   │   ├── browse.html
│   │   ├── detail.html
│   │   ├── home.html
│   │   ├── my_purchases.html
│   │   ├── partials_note_card.html
│   │   ├── revision_confirm_delete.html
│   │   ├── revision_detail.html
│   │   ├── revision_form.html
│   │   └── revision_list.html
│   └── registration/
│       ├── login.html
│       └── register.html
│
├── uninotes/
│   ├── __init__.py
│   ├── asgi.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
│
├── .env.example
├── .gitignore
├── LICENCE.md
├── manage.py
├── Procfile
├── README.md
├── requirements.txt
└── runtime.txt

## Credits and Attribution

External libraries, frameworks, services, research sources and learning resources used during the development of UniNotes are credited below.

### Libraries and Frameworks

#### Django

[Django](https://www.djangoproject.com/) is the main Python web framework used to build UniNotes.

It provides:

- URL routing;
- views;
- templates;
- forms;
- models;
- database queries;
- authentication;
- sessions;
- security middleware;
- file handling; and
- automated testing tools.

The project currently uses Django 5.2.17.

Django's Model-Template-View architecture was used to separate the application logic, database structure and user interface.

#### Stripe Python Library

The [Stripe Python library](https://github.com/stripe/stripe-python) is used to communicate with the Stripe payment processing service.

It provides functionality for:

- creating Checkout Sessions;
- retrieving payment session information;
- verifying payment status;
- accessing transaction metadata; and
- handling Stripe API exceptions.

The project currently uses Stripe Python Library 12.5.1.

#### Gunicorn

[Gunicorn](https://gunicorn.org/) is used as the production WSGI server for the Heroku deployment.

The project's Procfile contains:

```text
web: gunicorn uninotes.wsgi
```

Gunicorn allows the Django application to run within the production hosting environment.

The project currently uses Gunicorn 23.0.0.

#### WhiteNoise

[WhiteNoise](https://whitenoise.readthedocs.io/) is used to support serving static files in the deployed Django application.

This includes:

- CSS files;
- JavaScript files;
- branding assets; and
- subject images.

The project currently uses WhiteNoise 6.9.0.

#### dj-database-url

[dj-database-url](https://pypi.org/project/dj-database-url/) is used to configure the production database through the DATABASE_URL environment variable.

This allows UniNotes to use SQLite during local development and PostgreSQL when deployed to Heroku.

The project currently uses dj-database-url 2.3.0.

#### Psycopg

[Psycopg](https://www.psycopg.org/) provides PostgreSQL database connectivity for the Django application.

The project's requirements file includes Psycopg, psycopg-binary and psycopg2-binary packages to support PostgreSQL connectivity.

#### python-dotenv

[python-dotenv](https://pypi.org/project/python-dotenv/) is used to load environment variables from the local .env file during development.

This supports the separation of sensitive configuration values from the main application source code.

The project currently uses python-dotenv 1.1.1.

### Libraries and Frameworks Summary

| Technology | Use in UniNotes |
| --- | --- |
| Python | Backend programming language |
| Django | Full-stack web framework |
| Django ORM | Relational database queries and management |
| HTML | Website structure and templates |
| CSS | Custom styling and responsive design |
| JavaScript | Responsive navigation and accessibility attributes |
| Stripe Python Library | Payment processing integration |
| Gunicorn | Production WSGI server |
| WhiteNoise | Production static-file handling |
| dj-database-url | Environment-based database configuration |
| Psycopg | PostgreSQL database connectivity |
| python-dotenv | Local environment variable management |

The complete list of installed Python dependencies and their versions can be found in the [requirements.txt](requirements.txt) file.

---

### APIs and External Services

#### Stripe Checkout

[Stripe Checkout](https://stripe.com/payments/checkout) is used to provide the hosted payment interface for purchasing study notes.

UniNotes communicates with Stripe to create a Checkout Session and retrieve the payment information after the transaction.

The application verifies:

- payment completion;
- the authenticated user's identity;
- the associated study note;
- the payment amount; and
- the payment currency.

A purchase record is created after the required payment checks have been completed successfully.

Stripe test mode was used during the development and assessment of UniNotes.

UniNotes does not directly collect or store users' payment card details within its own database.

#### Stripe API

The [Stripe API](https://docs.stripe.com/api) is used to communicate between the Django backend and Stripe's payment processing service.

The application includes exception handling to respond to Stripe API errors and provide appropriate feedback to users.

Stripe credentials are managed through environment variables rather than exposing the production credentials within the application source code.

#### Heroku

[Heroku](https://www.heroku.com/) is used to host and deploy the UniNotes application.

Heroku provides:

- application hosting;
- environment configuration;
- deployment management;
- release history;
- application logs; and
- access to the production database service.

The deployed application is available at:

[UniNotes Live Application](https://uni-notes-09bbb519e883.herokuapp.com/)

### APIs and External Services Summary

| Service | Purpose |
| --- | --- |
| Stripe Checkout | Hosted payment interface |
| Stripe API | Payment session creation and verification |
| Heroku | Production application hosting |
| Heroku PostgreSQL | Production relational database hosting |
| GitHub | Remote source code repository and version control |

---

### Databases and Data Sources

#### SQLite

[SQLite](https://www.sqlite.org/) is used as the default database during local development.

This allows the application to be developed and tested without requiring a separate database server.

#### PostgreSQL

[PostgreSQL](https://www.postgresql.org/) is used as the relational database for the deployed UniNotes application.

The production database stores information relating to:

- registered users;
- subjects;
- available study notes;
- purchases; and
- personal revision notes.

#### Django ORM

The Django Object-Relational Mapper is used to query, create, update and delete database records through Python.

This allows the application to interact with relational data using Django models.

#### Project Fixtures

UniNotes includes JSON fixture files to populate the application with initial subject and study-note records.

These are located in:

```text
notes/fixtures/subjects.json
notes/fixtures/studynotes.json
```

The project also includes a custom Django management command for creating demonstration data.

```text
notes/management/commands/seed_demo.py
```

The demonstration data supports application testing and allows the main features to be evaluated without requiring users to populate the entire study-note library manually.

### Database and Data Source Summary

| Source | Purpose |
| --- | --- |
| SQLite | Local development database |
| PostgreSQL | Production relational database |
| Django ORM | Database interaction |
| JSON fixtures | Initial subject and study-note records |
| Seed management command | Demonstration data |
| User-generated content | Personal revision notes and account activity |
| Stripe payment information | Payment verification and purchase records |

---

### Research and Design Inspiration

Research was carried out before the development of UniNotes to understand how existing educational platforms provide revision resources and support personal study organisation.

The following platforms were reviewed during the competitor research stage.

#### Studocu

[Studocu](https://www.studocu.com/) was researched because it provides students with access to a large collection of educational resources.

Features considered during the research included:

- lecture notes;
- academic summaries;
- practice resources;
- subject organisation; and
- searchable educational content.

Studocu influenced the decision to organise UniNotes around a central study-note library with keyword searching and subject-based filtering.

**Research source:**

- [Studocu Official Website](https://www.studocu.com/)

#### StudySmarter

[StudySmarter](https://www.studysmarter.co.uk/) was researched because it combines educational resources with personal study organisation tools.

Features considered included:

- personal study notes;
- study sets;
- organised learning material; and
- access to multiple study resources within one platform.

StudySmarter influenced the decision to introduce a private Revision area where registered UniNotes users can create, view, update and delete their own revision notes.

**Research sources:**

- [StudySmarter Official Website](https://www.studysmarter.co.uk/)
- [StudySmarter Notes](https://www.studysmarter.co.uk/features/notes/)
- [StudySmarter Study Sets](https://www.studysmarter.co.uk/features/study-sets/)

#### Quizlet

[Quizlet](https://quizlet.com/) was researched because it allows students to create personal study materials and discover existing educational resources.

Features considered included:

- user-created study content;
- flashcards;
- study guides;
- practice activities; and
- different study modes.

Quizlet reinforced the decision to make UniNotes more than a marketplace for purchasing study resources by introducing functionality that allows users to maintain their own revision material.

**Research sources:**

- [Quizlet Official Website](https://quizlet.com/)
- [Quizlet Flashcards](https://quizlet.com/features/flashcards)
- [Quizlet Study Modes](https://quizlet.com/gb/features/study-modes)

### Research Summary

| Platform | Influence on UniNotes |
| --- | --- |
| Studocu | Searchable study-note library and subject organisation |
| StudySmarter | Personal revision notes and study organisation |
| Quizlet | User-created study material and personalised learning content |

These platforms were used for research and inspiration rather than as sources of copied application code.

The final UniNotes implementation was developed around its own target audience, user stories, database structure, design requirements and functionality.

Further information about the research process can be found in the [Research documentation](docs/research.md).

---

### Images and Media

UniNotes includes locally stored images and downloadable educational resources.

Locally stored media includes:

- UniNotes branding;
- the homepage hero illustration;
- subject category illustrations;
- fallback images;
- demonstration study-note PDFs;
- desktop wireframes;
- tablet wireframes;
- mobile wireframes;
- testing screenshots;
- bug-fix screenshots; and
- deployment verification screenshots.

The subject images are stored within:

```text
static/images/subjects/
```

The project wireframes are stored within:

```text
assets/wireframes/
```

Demonstration study-note PDF files are stored within:

```text
media/study_notes/
```

These PDF files are included as demonstration resources to support the study-note browsing, payment and download functionality.

Testing screenshots included throughout the project documentation were produced during the development, testing and deployment of UniNotes.

#### Image Optimisation

[Image Compressor](https://imagecompressor.com/) was used during development to reduce the file size of selected image assets.

This was carried out following Lighthouse performance testing to reduce unnecessary image loading costs, particularly on mobile devices.

The application was subsequently retested to evaluate the effect of image optimisation.

Further information can be found in the [Testing documentation](docs/testing.md).

---

### Code and Learning Resources

The following documentation and technical resources are credited for supporting the development and testing of UniNotes.

| Resource | Purpose |
| --- | --- |
| [Django Documentation](https://docs.djangoproject.com/) | Models, forms, views, templates, authentication and security |
| [Python Documentation](https://docs.python.org/3/) | Python language behaviour and programming concepts |
| [MDN Web Docs](https://developer.mozilla.org/) | HTML, CSS, JavaScript and accessibility reference |
| [Stripe Documentation](https://docs.stripe.com/) | Stripe Checkout and payment integration |
| [Stripe API Reference](https://docs.stripe.com/api) | Payment sessions and API functionality |
| [Heroku Dev Center](https://devcenter.heroku.com/) | Django deployment and production configuration |
| [PostgreSQL Documentation](https://www.postgresql.org/docs/) | Relational database reference |
| [SQLite Documentation](https://www.sqlite.org/docs.html) | Local database reference |
| [WhiteNoise Documentation](https://whitenoise.readthedocs.io/) | Production static-file configuration |
| [Git Documentation](https://git-scm.com/doc) | Version control and commit management |
| [GitHub Documentation](https://docs.github.com/) | Repository management and remote version control |

External documentation and learning resources supported the development process rather than replacing the project-specific design and implementation.

The final implementation was adapted around UniNotes' own functionality, database relationships, user requirements and development objectives.

---

### Testing and Validation Resources

The following tools and resources were used to test and validate UniNotes during development.

| Resource | Purpose |
| --- | --- |
| [W3C HTML Validator](https://validator.w3.org/nu/) | HTML validation |
| [W3C CSS Validator](https://jigsaw.w3.org/css-validator/) | CSS validation |
| [JSLint](https://www.jslint.com/) | JavaScript validation |
| [PEP 8](https://peps.python.org/pep-0008/) | Python coding conventions |
| [pycodestyle](https://pycodestyle.pycqa.org/) | Python code style validation |
| [Google Lighthouse](https://developer.chrome.com/docs/lighthouse/) | Performance, accessibility, best practices and SEO testing |
| [WCAG Guidelines](https://www.w3.org/WAI/standards-guidelines/wcag/) | Web accessibility guidance |
| [Django Testing Tools](https://docs.djangoproject.com/en/5.2/topics/testing/) | Automated application testing |
| [Stripe Testing Documentation](https://docs.stripe.com/testing) | Test payments and payment validation |
| [Image Compressor](https://imagecompressor.com/) | Image optimisation |

The application was tested using a combination of:

- manual functional testing;
- automated Django testing;
- test-driven development;
- regression testing;
- CRUD testing;
- authentication testing;
- authorisation testing;
- form validation;
- defensive programming tests;
- payment testing;
- API testing;
- HTML validation;
- CSS validation;
- JavaScript validation;
- Python PEP8 validation;
- Lighthouse testing;
- accessibility testing;
- responsiveness testing;
- browser compatibility testing; and
- deployed application testing.

The testing procedures, results, identified issues and supporting screenshots are documented in:

- [Testing and Evidence](docs/testing.md)
- [Bugs and Fixes](docs/bug-fixes.md)
- [Code Quality](docs/code-quality.md)
- [Version Control and Development](docs/version-control.md)

---

### AI Assistance

AI tools, including Co-Pilot, were used as development support during parts of the UniNotes project.

They were used for tasks including:


- helping interpret error messages;
- suggesting possible debugging approaches;
- suggesting improvements to sections of code;
- supporting Django configuration troubleshooting;

AI-generated suggestions were not treated as automatic evidence that the application worked.

Where assistance was used, suggested solutions were reviewed, adapted to the UniNotes project and tested before being retained within the final application.

I also used manual testing, automated testing and independent validation tools to assess the application rather than relying on an AI response as confirmation that the application worked correctly.

The use of AI is therefore acknowledged transparently as development assistance.

---

### Licence

The project licence can be found in the [LICENCE.md](LICENCE.md) file.

Third-party libraries, frameworks and external services remain subject to their respective licences and terms of use.

---

### Acknowledgements

UniNotes was developed as part of the Level 5 Diploma in Web Application Development, Milestone Project 4 – Full Stack Frameworks with Django.

The project demonstrates the planning, design, development, testing, documentation and deployment of a full-stack Django application incorporating relational databases, authentication, CRUD functionality and online payment processing.

**Developed by Thanush Sutharsan.**

- [GitHub Repository](https://github.com/thanushsutharsan/uni-notes)
- [Live Application](https://uni-notes-09bbb519e883.herokuapp.com/)