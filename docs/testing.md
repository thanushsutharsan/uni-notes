# Testing and evidence

[Back to UniNotes README](../README.md#documentation)

## Contents

- [Testing Strategy](#testing-strategy)
  - [Automated Testing](#automated-testing)
  - [Manual Testing](#manual-testing)
    - [Test-Driven Development (TDD)](#test-driven-development-tdd)
    - [Identification of the Stripe Checkout Limitation](#identification-of-the-stripe-checkout-limitation)
    - [RED Stage](#red-stage---writing-the-failing-test)
    - [GREEN Stage](#green-stage---implementing-the-correction)
    - [REFACTOR Stage](#refactor-stage---code-quality-review)
    - [Regression Testing](#regression-testing)
    - [TDD Version Control Evidence](#tdd-version-control-evidence)
    - [Test-Driven Development Evaluation](#test-driven-development-evaluation)
- [Automated Django Tests](#jump-automated-django-tests)
  - [Automated Testing Overview](#automated-testing-overview)
  - [Django Test Environment](#django-test-environment)
  - [Model Tests](#model-tests)
  - [Form Validation Tests](#form-validation-tests)
  - [Authentication and Access Tests](#authentication-and-access-tests)
  - [Revision Note CRUD Tests](#revision-note-crud-tests)
  - [Stripe Checkout Tests](#stripe-checkout-tests)
  - [Previously Identified Automated Test Problems](#previously-identified-automated-test-problems)
  - [Automated Test Results](#automated-test-results)
  - [Automated Testing Limitations](#automated-testing-limitations)
  - [Automated Testing Evaluation](#automated-testing-evaluation)
- [Manual Testing Results](#manual-testing-results)
- [Deployment Verification](#deployment-verification)
- [HTML Validation](#html-validation)
  - [HTML Validation Results](#html-validation-results)
  - [Issues and Retests](#issues-and-re-tests)
  - [HTML Validation Summary](#html-validation-summary)
- [CSS Validation](#css-validation)
  - [CSS Validation Results](#css-validation-results)
- [JavaScript Validation](#javascript-validation)
- [PEP8 Validation](#python-pep8-validation)
- [Resposniveness Testing](#responsive-design-testing)
- [Browser Compatability Testing](#browser-compatibility-testing)
- [Accessibility Testing](#accessibility-testing)
- [Lighthouse Testing](#lighthouse-testing)
- [Known Issues and Limitations](#known-issues-and-limitations)
  - [Overview of Known Issues and Limitations](#overview-of-known-issues-and-limitations)
  - [Known Issues](#known-issues)
    - [Mobile Performance Optimisation](#mobile-performance-optimisation)
  - [Resolved Issues](#resolved-issues)
  - [Testing Limitations](#testing-limitations)
    - [Browser Compatibility Limitations](#browser-compatibility-limitations)
    - [Responsive Design Testing Limitations](#responsive-design-testing-limitations)
    - [Accessibility Testing Limitations](#accessibility-testing-limitations)
    - [Automated Testing Limitations](#automated-testing-limitations)
    - [Performance Testing Coverage Limitations](#performance-testing-coverage-limitations)
    - [Scalability and Load Testing Limitations](#scalability-and-load-testing-limitations)
  - [Prioritisation of Remaining Limitations](#prioritisation-of-remaining-limitations)
  - [Known Issues and Limitations Evaluation](#known-issues-and-limitations-evaluation)
  - [Final Deployment and Verification](#final-deployment-and-verification)
---

### Testing Strategy

Testing was an important part of developing UniNotes because I needed to make sure the application worked correctly and that users could access its features without unexpected errors.

UniNotes contains several important features, including user authentication, personal revision notes, file uploads, study resources and Stripe payment integration.

These features involve user information, database records and payments, so it was important to test them throughout development.

I used a combination of automated and manual testing to check the functionality of the application.

The main areas I considered during testing were:

- Database models and relationships.
- Form validation.
- User registration and authentication.
- Authorisation and ownership permissions.
- Revision note CRUD functionality.
- Protected study resource downloads.
- Stripe Checkout integration.
- Error handling.
- Page navigation.
- Responsive design.
- Browser compatibility.
- Accessibility.
- HTML, CSS, JavaScript and Python validation.

Automated Django testing is documented in this section, while manual testing, browser compatibility and validation are documented separately.

#### ▸ Automated Testing

Automated testing involves writing code that checks whether specific parts of an application behave as expected.

I used Django's built-in testing framework, which is based on Python's `unittest` framework.

This allowed me to write tests for database models, forms, authentication, permissions, CRUD operations and Stripe Checkout functionality.

Automated tests are useful because they can be executed repeatedly after changes are made to the application.

This helps identify regressions, where previously working functionality stops behaving as expected after a code change.

I organised the tests into separate classes to make them easier to understand and maintain.

#### ▸ Manual Testing

Manual testing involves interacting with the application through a browser to check whether features work correctly.

For example, I manually tested actions such as registering an account, logging in, creating revision notes and navigating between pages.

Manual testing is also important for checking the appearance and usability of the website.

Unlike automated tests, manual testing allows me to observe the application from the perspective of an actual user.

The detailed manual testing results are documented separately in the Manual Testing section.


#### ▸ Test-Driven Development (TDD)

Test-Driven Development is a software development approach where automated tests are written before implementing the functionality they are intended to assess.

The process consists of three main stages:

1. **Red:** Write an automated test that fails because the required functionality has not yet been implemented.
2. **Green:** Implement the functionality required to make the test pass.
3. **Refactor:** Review and improve the implementation whilst ensuring that the tests continue to pass.

Although I did not consistently follow a strict test-first approach throughout the initial development of UniNotes, I applied a structured TDD approach when improving the defensive programming of the Stripe Checkout integration.

This allowed me to define the expected behaviour before implementing the correction.

##### ▸ Identification of the Stripe Checkout Limitation

During the review of the Stripe API integration, I identified that the `create_checkout_session()` function did not contain exception handling around the Stripe Checkout session creation request.

If Stripe became unavailable or returned an API error, the exception could result in an internal server error instead of providing the user with helpful feedback.

I decided to address this limitation using a test-driven development approach.

The expected behaviour was that:

- Stripe API errors should be handled gracefully.
- The user should receive a helpful error message.
- The user should be redirected to the relevant study note page.
- An unsuccessful checkout session should not create a purchase record.

##### ▸ RED Stage - Writing the Failing Test

Before modifying the checkout view, I created a new automated test within:

`checkout/tests.py`

The test was added to the existing `CheckoutTests` class.

The following test was implemented:

```python
@override_settings(STRIPE_SECRET_KEY="sk_test_example")
@patch("checkout.views.stripe.checkout.Session.create")
def test_checkout_handles_stripe_api_error(self, mock_create):
    mock_create.side_effect = stripe.error.APIConnectionError(
        "Stripe connection failed."
    )

    response = self.client.post(
        reverse("checkout:buy", args=[self.note.pk])
    )

    self.assertRedirects(
        response,
        self.note.get_absolute_url(),
    )

    feedback = [
        str(message)
        for message in get_messages(response.wsgi_request)
    ]

    self.assertIn(
        "Unable to connect to Stripe. Please try again later.",
        feedback,
    )

    self.assertFalse(
        Purchase.objects.filter(
            user=self.user,
            note=self.note,
        ).exists()
    )
```

I used Python's mocking functionality to simulate a Stripe API connection failure without communicating with the external Stripe API.

The `side_effect` attribute was used to raise a Stripe exception when the checkout session creation method was called.

This allowed me to reproduce the failure in a controlled testing environment without processing a real payment.

I executed the test using:

```bash
python3 manage.py test checkout.tests.CheckoutTests.test_checkout_handles_stripe_api_error
```

The initial test produced an error because the checkout view did not handle the Stripe exception.

This was the expected outcome of the RED stage.

![Stripe TDD RED stage](../static/images/testing/tdd-testing/stripe-tdd-red.png)

*Figure: Initial automated test demonstrating the unhandled Stripe API connection error.*

I committed the failing test separately before implementing the correction.

This provided version control evidence that the test was written before the functionality required to make it pass.

##### ▸ GREEN Stage - Implementing the Correction

Following the unsuccessful test, I modified the `create_checkout_session()` function within:

`checkout/views.py`

I introduced a `try` and `except` statement around the Stripe Checkout session creation request.

The `try` statement attempts to create the Stripe Checkout session, whilst the `except` statement handles exceptions belonging to Stripe's `StripeError` exception class.

The exception handling implementation provides the user with the following message:

```python
except stripe.error.StripeError:
    messages.error(
        request,
        "Unable to connect to Stripe. Please try again later.",
    )
    return redirect(note.get_absolute_url())
```

Rather than allowing the exception to propagate and potentially generate an internal server error, the application redirects the user to the relevant study note page.

The user is also provided with feedback explaining that the checkout process could not be completed.

Following the implementation, I executed the same automated test again.

The test passed, demonstrating that the application handled the simulated Stripe API failure according to the expected behaviour defined during the RED stage.

![Stripe TDD GREEN stage](../static/images/testing/tdd-testing/stripe-tdd-green.png)

*Figure: Successful automated test following the implementation of Stripe exception handling.*

I committed the correction separately from the original failing test.

##### ▸ REFACTOR Stage - Code Quality Review

Following the successful GREEN stage, I reviewed the implementation to assess its readability, maintainability and consistency with the existing codebase.

I considered:

- Python naming conventions.
- Code indentation and formatting.
- Unnecessary duplication.
- Exception handling.
- Consistency with Django's existing messaging functionality.
- Consistency with the existing checkout process.

I also reviewed the use of Stripe's exception classes to ensure that the application handled Stripe-related errors without unnecessarily suppressing unrelated programming errors.

The implementation was kept relatively simple because the required behaviour could be achieved without introducing additional functions or unnecessary dependencies.

I used Flake8 to assess the Python code:

```bash
python3 -m flake8 checkout/views.py checkout/tests.py
```

No additional refactoring was considered necessary because the implementation was readable and followed the existing structure of the checkout view.

##### ▸ Regression Testing

Following the implementation of Stripe exception handling, I executed the complete Django automated test suite using:

```bash
python3 manage.py test
```

The purpose of regression testing was to ensure that the correction did not negatively affect existing application functionality.

This was particularly important because the modification was made within the checkout view, which is responsible for initiating payments.

| Testing Area | Result |
|---|---|
| Existing automated tests | 15 passed |
| New Stripe error handling test | 1 passed |
| Total automated tests | 16 |
| Failed tests | 0 |
| Errors | 0 |
| Overall result | PASS |

![Stripe TDD regression testing](../static/images/testing/tdd-testing/stripe-tdd-regression.png)

*Figure: Successful execution of the complete Django automated test suite following the implementation of Stripe exception handling.*

The successful regression testing demonstrated that the new exception handling functionality worked without negatively affecting the existing functionality covered by the automated test suite.

##### ▸ TDD Version Control Evidence

To demonstrate that the automated test was written before the correction was implemented, I created separate Git commits for the RED and GREEN stages.

| Stage | Commit Purpose | Outcome |
|---|---|---|
| RED | Introduced an automated test for Stripe API error handling | Expected failure |
| GREEN | Implemented Stripe exception handling and user feedback | Test passed |
| REFACTOR | Reviewed code quality and executed regression testing | Existing and new tests passed |

![Stripe TDD Git commit evidence](../static/images/testing/tdd-testing/stripe-tdd-commits.png)

*Figure: Git commit history demonstrating the sequence of test-driven development.*

Further information regarding the individual commits is available within the [Version Control and Development](version-control.md#test-driven-development-commit-evidence) documentation.

The original issue and technical correction are documented within [Stripe Checkout API Error Handling](bug-fixes.md#stripe-checkout-api-error-handling).

##### ▸ Test-Driven Development Evaluation

Applying test-driven development to the Stripe Checkout error handling functionality allowed me to define the expected behaviour before modifying the existing application code.

This was beneficial because the automated test provided a clear requirement that the correction needed to satisfy.

Using Python mocking also allowed me to simulate an external API failure without relying on Stripe becoming unavailable or processing a real payment.

The RED stage demonstrated that the required defensive functionality was missing.

The GREEN stage demonstrated that the implementation satisfied the expected behaviour.

The subsequent code review and regression testing helped establish that the correction remained consistent with the existing application and did not introduce regressions within the tested functionality.

One limitation of this approach is that the automated test simulates a Stripe API failure rather than reproducing every possible error that could occur when communicating with the real Stripe API.

Additional tests could be introduced to cover other scenarios, including invalid payment session information, authentication failures and unsuccessful session retrieval requests.

Although I did not apply a strict test-first approach to every feature during the initial development of UniNotes, this improvement demonstrates a complete test-first development cycle supported by automated testing and separate Git commits.

In future projects, I would apply this approach earlier in the development lifecycle and use it more consistently when implementing new functionality.

Overall, applying TDD improved my understanding of automated testing, defensive programming, external API error handling and regression testing.

---

<a name="jump-automated-django-tests"></a>

### Automated Django Tests

#### ▸ Automated Testing Overview

I used Django's `TestCase` class to test important parts of UniNotes.

The automated tests are stored in two files:

```text
notes/tests.py
checkout/tests.py
```

The current test suite contains 16 test methods divided between the two Django applications.

The tests are organised into the following classes:

| Test Class | Application | Number of Tests |
|---|---|---:|
| `StudyNoteModelTests` | notes | 2 |
| `RevisionNoteFormTests` | notes | 1 |
| `AuthenticationAndAccessTests` | notes | 5 |
| `RevisionCrudTests` | notes | 5 |
| `CheckoutTests` | checkout | 3 |
| **Total** | | **16** |

Organising tests into separate classes helped me keep related functionality together.

For example, the `RevisionCrudTests` class focuses on creating, reading, updating and deleting personal revision notes.

The `CheckoutTests` class focuses on the Stripe payment workflow.

#### ▸ Django Test Environment

Django provides a separate test environment so that automated tests do not permanently change the application's normal development database.

When tests are executed, Django creates a temporary test database and applies the required database migrations.

This allows tests to create temporary users, subjects, study resources and purchase records.

The test database is removed after the tests finish.

Django also provides a test client that can simulate HTTP requests.

For example:

```python
response = self.client.get(
    reverse("notes:revision_list")
)
```

This sends a request to the revision notes list view.

The response can then be checked using an assertion.

```python
self.assertEqual(response.status_code, 302)
```

This checks whether the view returns an HTTP 302 redirect.

If the returned status code does not match the expected value, the test fails.

#### Model Tests

The model tests are stored in:

```text
notes/tests.py
```

The `StudyNoteModelTests` class contains two tests.

##### ▸ Study Note String Representation

The first test checks whether converting a study resource into a string returns its title.

```python
def test_note_string_returns_title(self):
    self.assertEqual(
        str(self.note),
        self.note.title
    )
```

This is useful because Django uses string representations in areas such as the administration interface.

##### ▸ Study Note Absolute URL

The second test checks whether the study resource generates the correct detail page URL.

```python
def test_note_absolute_url(self):
    self.assertEqual(
        self.note.get_absolute_url(),
        reverse(
            "notes:detail",
            args=[self.note.pk]
        ),
    )
```

This verifies that the model's `get_absolute_url()` method returns the expected named URL.

These tests check two important behaviours of the `StudyNote` model.

#### ▸ Form Validation Tests

The `RevisionNoteFormTests` class contains a test that checks whether valid revision note information is accepted.

```python
def test_form_accepts_revision_content(self):
    form = RevisionNoteForm(
        data={
            "title": "Python Functions",
            "subject": "Computer Science",
            "content": (
                "Functions group reusable instructions."
            ),
        }
    )

    self.assertTrue(form.is_valid())
```

This test supplies valid information and checks whether the form passes validation.

The test is important because creating personal revision notes is one of the main features of UniNotes.

Additional automated tests could be introduced for missing fields, invalid attachments and file size restrictions.

#### ▸ Authentication and Access Tests

The `AuthenticationAndAccessTests` class contains five tests.

These check whether users are redirected correctly and whether protected features require appropriate access.

##### ▸ Purchase History Requires Login

The first test checks that anonymous users cannot directly access purchase history.

```python
def test_purchase_page_requires_login(self):
    response = self.client.get(
        reverse("notes:purchases")
    )

    self.assertEqual(response.status_code, 302)
```

The expected response is HTTP 302 because anonymous users should be redirected to the login page.

##### ▸ Revision Notes Require Login

The second test checks that anonymous users are redirected when trying to access the personal revision notes list.

```python
def test_revision_page_requires_login(self):
    response = self.client.get(
        reverse("notes:revision_list")
    )

    self.assertEqual(response.status_code, 302)
```

This helps verify that personal revision notes are protected by authentication.

##### ▸ Registration Redirects Logged-In Users

The third test checks that a user who is already authenticated is redirected away from the registration page.

```python
def test_register_page_redirects_logged_in_user(self):
    self.client.login(
        username="student",
        password="TestPass123!",
    )

    response = self.client.get(
        reverse("register")
    )

    self.assertRedirects(
        response,
        reverse("notes:home")
    )
```

This tests the behaviour implemented using the custom `anonymous_required` decorator.

##### ▸ Login Redirects Logged-In Users

The fourth test checks that users who are already logged in are redirected away from the login page.

```python
def test_login_page_redirects_logged_in_user(self):
    self.client.login(
        username="student",
        password="TestPass123!",
    )

    response = self.client.get(
        reverse("login")
    )

    self.assertRedirects(
        response,
        reverse("notes:home")
    )
```

This verifies the expected navigation behaviour for authenticated users.

##### ▸ Download Requires a Purchase

The fifth test checks that a logged-in user cannot download a paid study resource without a matching purchase record.

```python
def test_download_requires_purchase(self):
    self.client.login(
        username="student",
        password="TestPass123!",
    )

    response = self.client.get(
        reverse(
            "notes:download",
            args=[self.note.pk]
        )
    )

    self.assertEqual(
        response.status_code,
        404
    )
```

The expected response is HTTP 404 because the user does not have a matching purchase record.

This tests an important access restriction within the application.

#### ▸ Revision Note CRUD Tests

The `RevisionCrudTests` class contains five tests.

These check the main CRUD operations and ownership protection for personal revision notes.

##### ▸Create Revision Note

The creation test sends a POST request containing revision note information.

It then checks that a record has been created, the response is a redirect and the new note belongs to the authenticated user.

```python
self.assertEqual(
    RevisionNote.objects.count(),
    1
)

self.assertEqual(
    response.status_code,
    302
)

self.assertEqual(
    RevisionNote.objects.first().owner,
    self.user
)
```

This helps verify that the view saves the revision note and assigns ownership correctly.

##### ▸ Read Revision Note

The read test creates a revision note belonging to the authenticated user.

It then requests the note detail page.

```python
response = self.client.get(
    reverse(
        "notes:revision_detail",
        args=[note.pk]
    )
)

self.assertEqual(
    response.status_code,
    200
)
```

This checks that the user can access their own revision note.

##### ▸ Update Revision Note

The update test creates a revision note and submits new information through the edit view.

The test refreshes the object from the database and checks whether the changes were saved.

```python
note.refresh_from_db()

self.assertEqual(
    note.title,
    "Updated title"
)
```

This confirms that the submitted title was updated in the database.

##### ▸ Delete Revision Note

The deletion test creates a revision note and sends a POST request to the deletion view.

It then checks that the record no longer exists.

```python
self.assertFalse(
    RevisionNote.objects.filter(
        pk=note.pk
    ).exists()
)
```

This verifies that the deletion operation removes the expected record.

##### ▸ Ownership Protection

The final CRUD test checks that one user cannot access another user's revision note.

The test creates a revision note belonging to a second user.

It then attempts to access that note while authenticated as the first user.

```python
response = self.client.get(
    reverse(
        "notes:revision_detail",
        args=[note.pk]
    )
)

self.assertEqual(
    response.status_code,
    404
)
```

The expected response is HTTP 404 because the note does not belong to the authenticated user.

This tests the ownership protection implemented in the revision note views.

#### ▸ Stripe Checkout Tests

The checkout tests are stored in:

```text
checkout/tests.py
```

The `CheckoutTests` class contains two tests.

These use Python's `unittest.mock` functionality to simulate Stripe API responses.

This allows the application to be tested without making real payments.

##### ▸ Checkout Session Redirect Test

The first test is:

```text
test_checkout_session_redirects_to_stripe
```

This test checks whether the application redirects the user to the expected Stripe Checkout URL.

The Stripe session creation method is mocked, allowing the test to control the URL returned.

The test expects HTTP 303 and the mocked checkout URL.

The important assertions are:

```python
self.assertEqual(
    response.status_code,
    303
)

self.assertEqual(
    response.url,
    "https://checkout.stripe.com/test"
)
```

This checks that the checkout view returns the correct redirect response.

##### ▸ Successful Payment Creates Purchase

The second test is:

```text
test_success_creates_purchase
```

This test simulates a Stripe Checkout session with a paid payment status.

The mocked session contains information such as:

- Stripe session identifier.
- Payment status.
- Total payment amount.
- User ID.
- Study resource ID.

The test checks whether a matching Purchase record is created.

```python
self.assertTrue(
    Purchase.objects.filter(
        user=self.user,
        note=self.note
    ).exists()
)
```

This tests the purchase creation process using mocked Stripe information.

It does not represent a real Stripe transaction.


##### ▸ Stripe Checkout API Error Handling Test

The third checkout test is:

```text
test_checkout_handles_stripe_api_error
```

This test assesses whether the application handles an unsuccessful Stripe Checkout session creation request gracefully.

Python's mocking functionality is used to simulate a Stripe API connection error.

The test verifies that:

- The user is redirected to the relevant study note page.
- A helpful error message is generated.
- An unsuccessful checkout request does not create a purchase record.

The test was developed using a test-driven development approach, where the failing test was created and committed before the exception handling functionality was implemented.

**Result:** PASS

Further details and supporting evidence are available within the [Test-Driven Development](#test-driven-development-tdd) section.

#### ▸ Previously Identified Automated Test Problems

During development, automated testing helped me identify unexpected behaviour and configuration problems.

Some problems were related to the application code, while others involved the test environment.

I investigated the errors by reading the terminal output and reviewing the affected Python files.

##### ▸ Bug 1: Missing Static File Manifest During Notes Testing

When I ran the notes application tests, I encountered three errors.

The command I used was:

```bash
python manage.py test notes -v 2
```

Django discovered 13 tests and successfully created a temporary test database.

The system check identified no issues.

However, the results showed that 10 tests passed and three encountered errors.

The affected tests were:

- `test_login_page_redirects_logged_in_user`
- `test_register_page_redirects_logged_in_user`
- `test_user_can_view_own_revision_note`

All three errors were caused by the same problem:

```text
ValueError: Missing staticfiles manifest entry for 'css/style.css'
```

The original test result was:

```text
Ran 13 tests in 4.895s

FAILED (errors=3)
```

###### ▸ Original Error Screenshot

![Original Notes Test Errors](../static/images/testing/automated-testing/notes-tests-staticfiles-error.png)

*Picture 46: The original automated notes test run reported three errors caused by a missing static file manifest entry for css/style.css. The remaining 10 tests passed.*

###### ▸ Why the Error Occurred

After reviewing the traceback, I identified that the errors were related to the static file storage configuration.

UniNotes uses WhiteNoise with Django's manifest-based static file storage.

This configuration uses a generated manifest to locate static assets such as CSS and JavaScript files.

However, the automated tests were running without the required static file manifest.

As a result, Django could not resolve the stylesheet reference when certain HTML templates were rendered.

The registration and login redirect tests encountered this error because `assertRedirects()` follows the redirect destination by default.

The tests redirected authenticated users to the home page.

When Django attempted to render the home page, it encountered the missing static file manifest entry.

The revision note detail test encountered the same error because it attempted to render an HTML template using the static file configuration.

This showed that the three errors were related to the test environment rather than failed permission assertions.

###### ▸ How I Fixed the Error

To resolve the problem, I updated:

```text
notes/tests.py
```

I used Django's `override_settings()` decorator to change the storage configuration temporarily during automated testing.

**Step 1: Updating the Import**

Firstly, I changed the existing Django test import.

Before:

```python
from django.test import TestCase
```

After:

```python
from django.test import TestCase, override_settings
```

This allowed me to override Django settings for selected test classes.

**Step 2: Creating TEST_STORAGES**

Next, I created a `TEST_STORAGES` dictionary near the beginning of the file.

```python
# use standard file storage during automated tests
TEST_STORAGES = {
    "default": {
        "BACKEND": "django.core.files.storage.FileSystemStorage",
    },
    "staticfiles": {
        "BACKEND": (
            "django.contrib.staticfiles.storage.StaticFilesStorage"
        ),
    },
}
```

This configuration defines two storage backends.

The default backend uses Django's standard filesystem storage.

The staticfiles backend uses Django's standard static file storage instead of the production manifest-based storage.

This prevents the affected tests from requiring a generated static file manifest when rendering templates.

**Step 3: Updating AuthenticationAndAccessTests**

I then added the decorator above the authentication test class.

```python
@override_settings(STORAGES=TEST_STORAGES)
class AuthenticationAndAccessTests(TestCase):
```

This applies the test storage configuration while the authentication and access tests are executed.

It addresses the manifest errors associated with the registration and login redirect tests.

**Step 4: Updating RevisionCrudTests**

I also added the decorator above the revision note CRUD test class.

```python
@override_settings(STORAGES=TEST_STORAGES)
class RevisionCrudTests(TestCase):
```

This applies the same configuration while testing revision note CRUD functionality.

It addresses the manifest error encountered when rendering the revision note detail page.

I did not change the existing test methods because their intended functionality remained the same.

###### ▸ Why I Chose This Solution

I chose `override_settings()` because I wanted to solve the testing problem without changing how UniNotes serves static files in production.

The original WhiteNoise configuration is used for the deployed application.

Removing WhiteNoise or changing the production settings to make the tests run would not have been a suitable approach.

Instead, `override_settings()` temporarily changes the storage configuration while the decorated tests execute.

Once the tests finish, Django restores the original settings.

This means the fix is limited to the test environment.

It also avoids unnecessary changes to the application's views, models and templates.

###### ▸ Retesting the Notes Application

After updating `notes/tests.py`, the relevant command for retesting is:

```bash
python manage.py test notes -v 2
```

The purpose of retesting is to confirm that the new configuration resolves the three static file manifest errors.

The changes have been made to the test code.

The final retest result must be recorded using the actual output from the new test run.

###### ▸ Notes Automated Tests After Fix

![Notes Automated Tests After Fix](../static/images/testing/automated-testing/notes-tests.png)

*Picture 47: The notes application automated tests were rerun after updating the storage configuration. The terminal output provides evidence of the actual retest results.*

###### ▸ What I Learned

This bug helped me understand the difference between production settings and automated testing settings.

Initially, the errors appeared in authentication and revision note tests.

However, after reviewing the traceback, I realised that the same static file storage problem was affecting all three tests.

This demonstrated the importance of reading the full error message rather than assuming the test method itself contained the problem.

I also learned how Django's `override_settings()` decorator can be used to create a suitable test environment without changing the production configuration.

##### ▸ Bug 2: Stripe Checkout Redirect Status

During an earlier checkout test run, the following test failed:

```text
test_checkout_session_redirects_to_stripe
```

The test expected HTTP 303, but the application returned HTTP 302.

The reported error was:

```text
AssertionError: 302 != 303
```

The checkout view was intended to redirect the user to Stripe Checkout using HTTP 303.

However, the previous redirect implementation did not return the expected status code.

To address this, the checkout view was updated to use an explicit redirect response.

```python
return HttpResponseRedirect(
    session.url,
    status=303
)
```

This change was intended to return the correct HTTP 303 response.

The test checks both the redirect status and the destination URL.

A successful retest is required to verify that the updated implementation behaves as expected.

##### ▸ Bug 3: Static File Manifest During Checkout Tests

The earlier checkout tests also encountered a missing static file manifest error.

The error occurred while rendering an HTML template during payment success testing.

The problem was similar to the issue identified in the notes application tests.

To address it, the checkout test class was configured to use Django's standard storage backends during automated testing.

This was achieved using `override_settings()`.

The test-specific configuration prevents manifest-based static file storage from interfering with the checkout tests.

The production WhiteNoise configuration remains separate.

#### ▸ Automated Test Results

##### ▸ Confirmed full-suite result

I ran `python manage.py test -v 2` after correcting the checkout redirect and test static-file configuration.

| Tests run | Passed | Failures | Errors | Overall result |
| --- | --- | --- | --- | --- |
| 15 | 15 | 0 | 0 | PASS |

The terminal output is shown in Picture 49 under Full Django Test Suite.

Following the implementation of Stripe API exception handling, I executed the complete Django automated test suite again to ensure that the new functionality did not negatively affect existing features.

The latest recorded results are:

| Tests run | Passed | Failures | Errors | Overall result |
| --- | --- | --- | --- | --- |
| 16 | 16 | 0 | 0 | PASS |

The updated terminal output and supporting evidence can be found in the [Regression Testing](#regression-testing) section.

##### ▸ Notes Application Test Results

The initial notes application test run produced the following confirmed results:

| Result | Number |
|---|---:|
| Tests discovered | 13 |
| Passed | 10 |
| Failed assertions | 0 |
| Errors | 3 |
| Overall result | FAILED |

The execution time was 4.895 seconds.

The three errors were caused by the missing static file manifest entry.

The test configuration was subsequently updated using `override_settings()`.

Following the corrections to the test configuration, I executed the complete automated test suite again.

All 13 notes application tests passed successfully without any failures or errors. This confirmed that the previously identified static file configuration errors had been resolved.

##### ▸ Checkout Application Test Results

The earlier checkout test run identified:

- One failed redirect assertion.
- One static file manifest error.

Changes were made to address these issues.

Following the corrections to the checkout redirect and static file configuration, the checkout application tests passed successfully as part of the complete automated test suite.

I later introduced an additional automated test using a Test-Driven Development approach to test how the application handles Stripe API errors.

The latest regression testing confirmed that all three checkout application tests passed without any failures or errors.

###### ▸ Checkout Automated Testing Screenshot

![Checkout Automated Tests](../static/images/testing/automated-testing/checkout-tests.png)

*Picture 48: The checkout application automated tests were executed to evaluate Stripe Checkout redirection and purchase creation. The terminal output shows the recorded test outcomes.*

##### ▸ Full Django Test Suite

The complete test suite can be executed using:

```bash
python manage.py test -v 2
```

This command runs the Django tests discovered across the project.

The current repository contains 16 defined automated test methods, consisting of 13 notes application tests and 3 checkout application tests.

The command is useful for checking whether changes to one part of the application have affected other functionality.

The initial successful full test run contained 15 automated tests. Following the implementation of Stripe API exception handling, I executed the complete test suite again.

The latest regression testing carried out on 15 December 2026 confirmed that all 16 automated tests passed with zero failures and zero errors.

The supporting evidence for the latest test run can be found in the [Regression Testing](#regression-testing) section.

The complete automated test suite was executed again on 15 December 2026 to ensure that the latest changes had not introduced any regressions.

###### ▸ Full Automated Test Suite Screenshot

![Complete Django Test Suite](../static/images/testing/automated-testing/full-test-suite.png)

*Picture 49: The full Django automated test suite was executed to check the application's test cases together. The terminal output provides evidence of the overall results.*

#### ▸ Automated Testing Limitations

Although UniNotes contains tests for important features, the automated test suite does not cover every possible situation.

Additional tests could be introduced for:

- Duplicate email registration.
- Invalid registration information.
- Missing required form fields.
- Oversized file attachments.
- Unsupported file extensions.
- Search and filtering functionality.
- Unauthorised revision note editing.
- Unauthorised revision note deletion.
- Duplicate purchases.
- Invalid Stripe session identifiers.
- Unpaid Stripe sessions.
- Incorrect session metadata.
- Incorrect payment amounts and currencies.
- Missing purchased resource files.

These tests would improve coverage and help identify more problems during development.

#### ▸ Automated Testing Evaluation

Overall, automated testing helped me evaluate important functionality within UniNotes.

The model tests check basic study resource behaviour.

The form tests check whether valid revision note information is accepted.

Authentication and access tests check redirects and restricted functionality.

The CRUD tests check the main operations for managing personal revision notes.

The ownership protection test checks that users cannot access another person's revision notes.

The Stripe tests check checkout redirection and purchase creation using mocked API responses.

Automated testing also helped me identify configuration problems that affected several tests.

The missing static file manifest error demonstrated how a problem in the testing environment can cause multiple tests to encounter errors even when the affected application logic is not necessarily incorrect.

Investigating and updating the test storage configuration improved my understanding of Django testing and WhiteNoise.

However, the tests have limitations.

The suite does not cover every possible input or failure condition, and mocked Stripe tests do not replace real integration testing.

I would like to improve the automated test coverage in future development.

Overall, the current automated tests provide a useful foundation for checking UniNotes functionality and identifying regressions when changes are made.

## Manual Testing Results

I manually tested UniNotes against its [user stories and acceptance criteria](user-stories.md#jump-user-story-acceptance-criteria). The tests covered browsing, account registration, revision notes, file uploads, Stripe Checkout, and access to purchased resources. I also checked form validation, keyboard navigation, mobile layout, and error handling.

### Test Setup

I used a private browser window for guest checks and two test accounts for signed-in checks. Account A owned the revision notes and purchased study resource. I used Account B to check whether a different user could access the same notes or download the purchased file. All payment checks used Stripe test mode.

### How I Captured the Screenshots

I took the screenshots on my Mac using **Command + Shift + 4**. After completing a test, I dragged around the part of the screen that showed the result, such as a saved note, a checkout message, or an access-denied page. For the mobile layout check, I used Chrome Developer Tools to set the viewport width and included the width in the screenshot.

I saved each image as a PNG with the test ID in its filename. The images are stored in `static/images/testing/manual-testing/` and linked from the corresponding rows below.

### Why I Included Screenshots for Selected Tests

I included screenshots for seven tests where an image helps show a specific result: search results (MT03), a purchase in My Purchases (MT07), a saved revision note (MT09), denied access to a private note (MT12), an opened download (MT18), checkout cancellation feedback (MT21), and the mobile layout (MT24).

A dash in the **Screenshot** column means I recorded the outcome in the **Actual result** column. I used written evidence for these checks:

- **MT01 – Browse Study Notes:** The result covers both the Browse list and the detail page reached by selecting a note.
- **MT02 – Explore Before Registering:** The result records which pages I could access while signed out.
- **MT04 – Filter by Subject:** The result describes how the note list changed when I switched subjects.
- **MT05 – View Study Note Information:** The result lists the four fields I checked: title, subject, description, and price.
- **MT06 – Clear Navigation:** The result covers opening and closing the mobile menu and following links. MT24 shows the mobile layout separately.
- **MT08 – Register for an Account:** The result records the rejected submission, successful registration, and sign-in in order.
- **MT10 – Access Personalised Features:** The result compares access to two pages while signed in and signed out.
- **MT11 – Upload a Supporting File:** The result compares two saved notes and identifies which note held the attachment.
- **MT13 – View Previous Purchases:** MT07 shows the purchase in My Purchases. The written result records what happened after signing back in and switching accounts.
- **MT14 – Return and Continue Browsing:** The result records a fresh guest session. MT03 already shows the search interface.
- **MT15 – Edit a Revision Note:** The result records that the changes persisted after I saved and reopened the note.
- **MT16 – Delete a Revision Note:** The result records what happened after cancelling deletion and after confirming it.
- **MT17 – Consistent Experience for Returning Visitors:** The result compares navigation across pages and screen sizes. MT24 provides a mobile layout example.
- **MT19 – Duplicate Email Validation:** The result records the rejection while keeping the test email address out of the evidence.
- **MT20 – Revision Note Validation:** The result covers two separate checks, one for missing information and one for an unsupported attachment.
- **MT22 – Declined Payment:** The result records the decline in Stripe and the absence of a purchase in UniNotes.
- **MT23 – Keyboard Navigation:** The result records focus moving between controls and the controls responding to key presses.
- **MT25 – Missing Resource:** The result records the 404 page and how I returned to a working page.
- **MT26 – Browser Back and Forward:** The result records which page opened after each browser action.

### User Story Acceptance Testing

| Test | User story | Steps taken | Expected result | Actual result | Status | Screenshot |
| --- | --- | --- | --- | --- | --- | --- |
| MT01 | US1 – Browse Study Notes | Opened Browse, reviewed the available notes, and selected one. | The notes are easy to identify and can be opened individually. | The notes appeared in Browse, and selecting one opened its detail page. | Pass | — |
| MT02 | US2 – Explore Before Registering | As a guest, opened the homepage, browsed subjects, and viewed a note. | Guests can explore the catalogue without registering. | The homepage, subjects, and note details were accessible while signed out. | Pass | — |
| MT03 | US3 – Search for Study Notes | Searched for a known note, then entered a term with no matches. | A matching search returns relevant notes. A search with no matches shows an empty-state message. | The matching note appeared, and the second search displayed an empty-state message. | Pass | ![MT03 search results](../static/images/testing/manual-testing/mt03-search.png) |
| MT04 | US4 – Filter by Subject | Selected one subject in Browse, checked the results, and switched to another subject. | Only notes from the selected subject are shown. | The results updated when I switched subjects and matched the selected subject. | Pass | — |
| MT05 | US5 – View Study Note Information | Opened a study note from Browse and checked its details before checkout. | The title, subject, description, and price are visible. | All four details were displayed on the note page. | Pass | — |
| MT06 | US6 – Clear Navigation | Followed the main navigation links on desktop and repeated the checks using the mobile menu. | The links go to the pages they describe, and the menu works at both widths. | The links opened the expected pages, and the mobile menu opened and closed correctly. | Pass | — |
| MT07 | US7 – Purchase a Study Note | Tried starting a purchase as a guest. Signed in as Account A, checked the price, completed Stripe test checkout, and opened My Purchases. | A guest must sign in. A signed-in user can pay the displayed price in test mode and access the purchase from their account. | Guest checkout required sign-in. Account A completed the test payment at the displayed price, saw success feedback, and found the note in My Purchases. | Pass | ![MT07 purchased note in My Purchases](../static/images/testing/manual-testing/mt07-purchase.png) |
| MT08 | US8 – Register for an Account | Submitted invalid registration details, then registered with valid details and signed in. | Invalid details are rejected with feedback. Valid details create an account that can sign in. | Invalid details triggered validation feedback. Registration and sign-in succeeded with valid details. | Pass | — |
| MT09 | US9 – Create a Revision Note | Tried the creation page as a guest. Signed in as Account A and saved a note with a title, subject, and content. | Guests must sign in. A signed-in user can save and view their own note. | The guest was asked to sign in. Account A saved the note and found it in the revision list. | Pass | ![MT09 saved revision note](../static/images/testing/manual-testing/mt09-create-note.png) |
| MT10 | US10 – Access Personalised Features | Opened Revision and My Purchases while signed in. Signed out and tried both URLs again. | Both areas are clearly labelled and require authentication. | Both pages opened while signed in. Opening either URL as a guest required sign-in. | Pass | — |
| MT11 | US11 – Upload a Supporting File | Created one note with a valid attachment and another without one. Opened both notes. | Both notes save, and the attachment belongs only to the first note. | Both notes saved, and the attachment was linked to the correct note. | Pass | — |
| MT12 | US12 – Protect Private Revision Notes | As Account B, opened the detail, edit, and delete URLs for Account A's note. Checked the original note as Account A. | Account B cannot view, edit, or delete the note. Account A retains access. | Account B was denied access on all three routes. Account A could still open the unchanged note. | Pass | ![MT12 denied access to another user's note](../static/images/testing/manual-testing/mt12-access-denied.png) |
| MT13 | US13 – View Previous Purchases | Signed out after the test purchase, signed back in as Account A, and opened My Purchases. Repeated the check as Account B. | The purchase persists for Account A and is private to that account. | The purchase was still visible to Account A after signing back in. Account B could not see it. | Pass | — |
| MT14 | US14 – Return and Continue Browsing | Started a fresh guest session, searched, filtered by subject, and opened a note. | A returning guest can use the catalogue without signing in or buying a note. | Searching, filtering, and viewing the note worked while signed out. | Pass | — |
| MT15 | US15 – Edit a Revision Note | Opened a note as Account A, changed its title and content, saved it, and reopened it. | The edit form shows existing details and saves valid changes. | The form displayed the existing details. The updated title and content were still present after reopening the note. | Pass | — |
| MT16 | US16 – Delete a Revision Note | Opened the delete confirmation for a test note. Cancelled once, then repeated the action and confirmed deletion. | Cancelling keeps the note. Confirming removes it and provides feedback. | The note remained after cancellation. After confirmation, it disappeared from the revision list and deletion feedback appeared. | Pass | — |
| MT17 | US17 – Consistent Experience for Returning Visitors | Compared the homepage, Browse, and note detail pages at desktop and mobile widths. Returned to Browse from each page. | Navigation is consistent and Browse is easy to reach on both layouts. | The main labels stayed consistent, and Browse was accessible from each page at both widths. | Pass | — |
| MT18 | US18 – Access a Previously Purchased Resource | Downloaded the purchased resource as Account A, then tried the same download URL as Account B. | Account A can download the file without buying it again. Account B is denied access. | Account A downloaded and opened the file without paying again. Account B could not download it. | Pass | ![MT18 purchased resource opened after download](../static/images/testing/manual-testing/mt18-download.png) |

### Additional Validation, Accessibility, and Error Tests

| Test | Area | Steps taken | Expected result | Actual result | Status | Screenshot |
| --- | --- | --- | --- | --- | --- | --- |
| MT19 | Duplicate email validation | Tried registering with an email address already used by Account A. | The form rejects the duplicate email with helpful feedback. | The form displayed a validation message and did not create a duplicate account. | Pass | — |
| MT20 | Revision note validation | Submitted a note with a required field missing, then tried an unsupported attachment type. | The form identifies invalid input and prevents it from being saved. | Both submissions were rejected with validation feedback. | Pass | — |
| MT21 | Cancelled checkout | Started Stripe test checkout for an unpurchased note, cancelled, and checked My Purchases. | The app provides cancellation feedback and records no purchase. | The cancellation message appeared, and the note did not appear in My Purchases. | Pass | ![MT21 checkout cancellation message](../static/images/testing/manual-testing/mt21-checkout-cancelled.png) |
| MT22 | Declined payment | Used a Stripe test payment method configured to decline, then checked My Purchases. | Checkout reports the decline and records no purchase. | Stripe displayed a decline message, and no purchase appeared in My Purchases. | Pass | — |
| MT23 | Keyboard navigation | Used Tab and Shift+Tab to move through links and form controls. Activated controls with Enter or Space where appropriate. | Focus is visible and the main controls can be operated without a mouse. | Focus was visible, and the controls I checked could be reached and operated with the keyboard. | Pass | — |
| MT24 | Small-screen layout | Checked the homepage, Browse, note details, and revision form at the mobile width recorded above. | Text and controls remain readable and usable without horizontal scrolling. | The tested pages stayed readable and usable at the mobile width without horizontal scrolling. | Pass | ![MT24 Browse page at the tested mobile width](../static/images/testing/manual-testing/mt24-mobile-layout.png) |
| MT25 | Missing resource | Opened a study-note URL using an ID that did not exist. | The app shows a 404 page with a way back to a working page. | A 404 page appeared, and I could return to a working page. | Pass | — |
| MT26 | Browser back and forward | Opened a note from Browse, then used the browser Back and Forward buttons. | Both pages remain usable and load without an application error. | Back returned to Browse, and Forward reopened the note detail page without an error. | Pass | — |

### Manual Testing Summary

All 18 user story acceptance tests and all 8 additional manual checks passed. The two-account checks confirmed that each user could access their own revision notes and purchased resources. The Stripe checks covered a successful test purchase, a cancellation, and a declined payment.

| Result | Count |
| --- | ---: |
| Passed | 26 |
| Failed | 0 |
| Blocked | 0 |
| Pending | 0 |
| Total | 26 |

## Deployment Verification

I first verified UniNotes on Heroku on 9 November 2026 and recorded
further checks on 10 November 2026 after fixing the revision attachment
download. The checks covered production configuration and the main user
journeys. Full test cases are recorded in
[Manual Testing Results](#manual-testing-results).

### Release and Configuration

| Item | Recorded value |
| --- | --- |
| Live application | [UniNotes on Heroku](https://uni-notes-09bbb519e883.herokuapp.com/) |
| Deployment date | 10 November 2026 |
| Heroku release | `v72` |
| Deployed Git commit | `6c34cd94` |

Heroku Activity confirmed that commit `6c34cd94` was successfully
deployed in release `v72`.

![Heroku Activity showing commit 6c34cd94 deployed in release v72](../static/images/testing/heroku-release-v72.png)

*The screenshot records the deployed commit and its Heroku release number.*

### Post-Deployment Verification

On 10 November 2026, I checked the live application following deployment
of release `v72`, commit `6c34cd94`.

Signing in, creating, editing, reopening and deleting a revision note
worked successfully. A freshly uploaded PDF downloaded correctly for
its owner. A second account received a 404 when opening the same
attachment URL.

All five checks passed.

### Live Application Checks

| Check | Actual result | Status |
| --- | --- | --- |
| Homepage and styling | The homepage loaded with its styling and images, and Browse opened the catalogue. | Pass |
| Search and subject filtering | Searching returned the expected note, and filtering showed notes from the selected subject. | Pass |
| Registration and sign-in | A new test account could register, sign out, and sign back in. | Pass |
| Create, edit, and delete a revision note | The note saved, the edited title persisted after reopening, and the note disappeared from the revision list after deletion. | Pass |
| Private revision note access | A second test account was denied access when opening the first account's private revision note URL. | Pass |
| Stripe Checkout | A successful Stripe test payment added the study note to My Purchases. | Pass |
| Purchased resource download | The purchaser downloaded the correct file from My Purchases and opened it successfully. | Pass |

### Local and Heroku Comparison

I repeated the main user journeys locally and on Heroku to check that
both versions behaved consistently.

| Check | Local result | Heroku result | Status |
| --- | --- | --- | --- |
| Homepage and navigation | Pages loaded and navigation links worked. | Pages loaded and navigation links worked. | Pass |
| Search and subject filtering | Results matched the search term or selected subject. | Results matched the search term or selected subject. | Pass |
| Authentication | Signing in and signing out worked. | Signing in and signing out worked. | Pass |
| Revision note CRUD | I could create, view, edit and delete my revision notes. | I could create, view, edit and delete my revision notes. | Pass |
| Attachment download | I could upload and download an attachment as its owner. | I could upload and download an attachment as its owner. | Pass |
| Attachment ownership | A different account was denied access to the attachment URL. | A different account was denied access to the attachment URL. | Pass |
| Successful Stripe test payment | The purchase appeared in My Purchases and the PDF downloaded. | The purchase appeared in My Purchases and the PDF downloaded. | Pass |
| Cancelled Stripe checkout | Cancellation feedback appeared and no new purchase was added. | Cancellation feedback appeared and no new purchase was added. | Pass |

### Local Terminal Issue and Resolution

#### ▸ Problem

When preparing to run the local Django checks, I entered:

```bash
python manage.py check
python manage.py test
```

The terminal returned:

```text
zsh: command not found: python
```

I repeated the commands several times, but the same error appeared.

#### ▸ Cause

The project's virtual environment was not active. The terminal could
not find the `python` command in the current shell environment.

#### ▸ Fix

I opened the project folder and activated its virtual environment:

```bash
cd /Users/admin/vscode/uni-notes
source venv/bin/activate
```

The `(venv)` prefix appeared in the terminal, confirming that the
environment was active.

I could then run the Django commands from the project folder:

```bash
python manage.py check
python manage.py test
```

To start the local application, I used:

```bash
python manage.py runserver
```

#### ▸ Result

Activating the virtual environment resolved the
`zsh: command not found: python` error. The commands could run, and
I could start the local application.

For future local sessions, I activate the project's virtual environment
before running Django commands.


### Configuration Evidence

I captured the VS Code terminal output after running the Django verification command on Heroku release `v51`. The output showed `DEBUG: False` and `Database connected: postgresql`.

![Heroku terminal output confirming that DEBUG is false and PostgreSQL is connected](../static/images/testing/heroku-deployment-verification.png)


![Heroku verification showing DEBUG=False, PostgreSQL connected and SECRET_KEY configured](../static/images/testing/final-heroku-verification.png)

The second image is the final verification after fixing bugs on the 10/11/2026 at 4.10 PM.

#### ▸ Final Production Security Verification

Following the production security review, I verified that the Django SECRET_KEY was loaded directly from a protected environment variable on Heroku.

The results confirmed that DEBUG was disabled, PostgreSQL was connected, the secret keys were configured and secure cookies were enabled.

![Final Production Security Verification](../static/images/testing/production-security-final.png)

#### ▸ Production Configuration Testing Results

The purpose of this test was to make sure that UniNotes was correctly and securely configured in the production environment. I ran the Django verification command directly on Heroku rather than testing against my local development environment.

| Configuration tested | Expected result | Actual result | Status |
| --- | --- | --- | --- |
| DEBUG mode | False | False | Pass |
| PostgreSQL database connection | Successfully connected | Successfully connected | Pass |
| SECRET_KEY configured | True | True | Pass |

####▸  Explanation of Results

- **DEBUG mode:** The terminal output confirmed that `DEBUG` was set to `False` in the deployed application. This is important because enabling DEBUG in production could expose detailed error messages and sensitive information about the application to users.
- **Database connection:** The output confirmed that UniNotes successfully connected to the PostgreSQL database on Heroku rather than using the local SQLite database.
- **Secret key:** The output confirmed that Django had a configured secret key. I used a Boolean check to verify that the key existed without displaying its actual value in the terminal or exposing it in my documentation.

#### ▸ Security Configuration

Sensitive configuration values are designed to be managed through environment variables in `settings.py`. The local `.env` file is excluded from version control through `.gitignore`.

Further information about the security measures implemented throughout the application can be found in my [Code Quality and Security documentation](code-quality.md).

#### ▸ Conclusion

Both screenshots provide evidence that the tested Heroku deployment was running with DEBUG disabled and PostgreSQL successfully connected. The second screenshot also confirms that a Django secret key was configured.

These checks were repeated on 15 December 2026 to ensure that the submitted version continued to use the correct production configuration.

## HTML Validation

To validate my HTML, I opened the deployed UniNotes website on Heroku. For each page I checked, I right-clicked and selected **View Page Source**. I copied the HTML into the **Text Input** field of the [W3C Nu HTML Checker](https://validator.w3.org/nu/) and clicked **Check**. This let me validate the final HTML that Django generated for the browser.

### Validation Setup

| Item | Details |
| --- | --- |
| Application | [UniNotes on Heroku](https://uni-notes-09bbb519e883.herokuapp.com/) |
| Validator | W3C Nu HTML Checker |


### HTML Validation Results

| ID | Django template | Page checked | Result or action taken | Screenshot |
| --- | --- | --- | --- | --- |
| HTML01 | `base.html` | Deployed homepage | Pass. The results page reported no HTML errors or warnings. | ![Base template HTML validation result](../static/images/testing/html-validation/base-html-validation.png) |
| HTML02 | `browse.html` and `partials_note_card.html` | Deployed Browse page | Pass on retest. I restored the Browse page's `h1` and added an `h2` above the note cards, so their `h3` headings follow the correct order. | **Before:** ![Browse HTML validation showing the skipped heading level](../static/images/testing/html-validation/browse-html-validation-before.png) **After:** ![Browse HTML validation showing zero errors after the fix](../static/images/testing/html-validation/browse-html-validation.png) |
| HTML03 | `browse.html` | Deployed Browse page with a subject selected | Pass. The results page reported no HTML errors or warnings. | ![HTML validation result for Browse with a subject selected](../static/images/testing/html-validation/subject-filter-html-validation.png) |
| HTML04 | `detail.html` | Deployed study note detail page | Pass. The results page reported no HTML errors or warnings. | ![HTML validation result for the study note detail page](../static/images/testing/html-validation/note-detail-html-validation.png) |
| HTML05 | `register.html` | Deployed registration page | Pass. The results page reported no HTML errors or warnings. | ![HTML validation result for the registration page](../static/images/testing/html-validation/registration-html-validation.png) |
| HTML06 | `login.html` | Deployed sign-in page | Pass. The results page reported no HTML errors or warnings. | ![HTML validation result for the sign-in page](../static/images/testing/html-validation/sign-in-html-validation.png) |
| HTML07 | `revision_list.html` | Deployed My revision notes page | Pass. The results page reported no HTML errors or warnings. | ![HTML validation result for My revision notes](../static/images/testing/html-validation/revision-list-html-validation.png) |
| HTML08 | `revision_form.html` | Deployed create revision note page | Pass. The results page reported no HTML errors or warnings. | ![HTML validation result for the create revision note page](../static/images/testing/html-validation/revision-create-html-validation.png) |
| HTML09 | `revision_detail.html` | Deployed revision note detail page | Pass on retest. The initial check reported two heading warnings, which cleared after the fix. | ![Revision detail HTML validation after the fix](../static/images/testing/html-validation/revision-detail-html-validation.png) |
| HTML10 | `revision_form.html` | Deployed edit revision note page | Pass. The results page reported no HTML errors or warnings. | ![HTML validation result for the edit revision note page](../static/images/testing/html-validation/revision-edit-html-validation.png) |
| HTML11 | `revision_confirm_delete.html` | Deployed delete revision note confirmation page | Pass. The results page reported no HTML errors or warnings. | ![HTML validation result for the delete revision note confirmation page](../static/images/testing/html-validation/revision-delete-html-validation.png) |
| HTML12 | `my_purchases.html` | Deployed My Purchases page | Pass. The results page reported no HTML errors or warnings. | ![HTML validation result for My Purchases](../static/images/testing/html-validation/my-purchases-html-validation.png) |
| HTML13 | Django 404 response | Deployed Page Not Found page | Pass. The results page reported no HTML errors or warnings. | ![HTML validation result for the 404 page](../static/images/testing/html-validation/404-html-validation.png) |
### Issues and Re-Tests

#### HTML02 – Browse Heading Hierarchy

The W3C Nu HTML Checker reported that the Browse page skipped a heading level. The page title was an `h1`, and the note titles rendered by `partials_note_card.html` were `h3` headings. There was no `h2` between them.

I first changed the Browse title to an `h2`. The next check warned that the page had no level-one heading, so I restored `Browse notes` to an `h1` in `browse.html`. I then added an `h2` labelled `Study note results` immediately above the note grid. I used the project's existing `sr-only` class so the heading is available to screen readers without changing the visible layout.

The note titles stayed as `h3` headings because the shared card template is also used on the homepage, where the cards already sit under the `Latest study notes` heading. The Browse page now follows the order `h1` (Browse notes), `h2` (Study note results), then `h3` (individual note titles).

After deploying the fix, I copied the live Browse page source again and reran the checker. The heading error cleared and the final check reported **0 HTML errors**.

#### ▸ HTML09 – Revision Detail Heading Warnings

I forgot to take a screenshot of the initial check, so I recorded the two warnings in writing:

- The checker advised using `h1` as a top-level heading because the note title was inside nested `section` and `article` elements.
- The checker reported that the outer `section` lacked a heading.

I replaced both layout wrappers with `div` elements in `revision_detail.html`, keeping their CSS classes and the note title as the page's `h1`.

After deploying the fix, I copied the live page source again and reran the checker. It reported **0 errors and 0 warnings**. The screenshot in the HTML09 row shows the retest result.

### HTML Validation Summary

I completed 13 HTML validation checks on the deployed UniNotes site using the W3C Nu HTML Checker. All 13 checks finished with no HTML errors.

The initial checks identified heading issues on the Browse and revision note detail pages. I corrected the heading structure on both pages, deployed the changes, and validated their page source again. Both retests returned zero errors and zero warnings.

The results table links to the screenshots for each check. I recorded the two initial revision detail warnings in writing because I only captured a screenshot of the retest.

## CSS Validation

I opened the main UniNotes stylesheet, `static/css/style.css`, in VS Code and copied the CSS directly into the **Direct Input** tab of the [W3C CSS Validation Service](https://jigsaw.w3.org/css-validator/). I clicked **Check** to validate the stylesheet. The validator reported no CSS errors.

### CSS Validation Results

| ID | File checked | Result | Screenshot |
| --- | --- | --- | --- |
| CSS01 | `static/css/style.css` | Pass. The results page reported no CSS errors. | ![W3C CSS validation result showing no errors](../static/images/testing/css-validation/style-css-validation.png) |


### JavaScript Validation

I used JSLint to validate the JavaScript code developed for UniNotes to identify potential coding issues, improve readability and maintain a consistent coding standard throughout the application.

The JavaScript code was validated using the following online validation tool:

[JSLint JavaScript Validator](https://www.jslint.com/)

The JavaScript code within UniNotes is responsible for controlling the responsive navigation menu on tablet and mobile devices.

The main responsibilities of the JavaScript code include:

- Opening and closing the responsive navigation menu.
- Updating the accessibility attributes of the navigation button.
- Closing the navigation menu when a navigation link is selected.
- Closing the navigation menu when the user clicks outside the navigation area.
- Allowing the user to close the navigation menu using the Escape key.
- Closing the responsive navigation menu when the browser width exceeds 860 pixels.

The purpose of carrying out JavaScript validation was to identify potential coding issues and improve the overall quality, readability and maintainability of the JavaScript code.

#### ▸ Initial JavaScript Validation

During the initial validation, JSLint identified a total of 15 warnings within the JavaScript code.

The warnings were related to the following areas:

| Warning | Number of Warnings |
|---|---:|
| Undeclared `document` object | 5 |
| Undeclared `window` object | 2 |
| Arrow function complexity | 7 |
| Line exceeding 80 characters | 1 |
| **Total** | **15** |

Although these warnings did not necessarily indicate that the JavaScript was unable to function, they identified several areas where the configuration, formatting and structure of the code could be improved.

![Initial JSLint validation showing 15 warnings](../static/images/testing/js-validation/jslint-warnings.png)

*Figure: Initial JavaScript validation results showing 15 warnings identified by JSLint.*

#### ▸ Correction 1 - Undeclared Document and Window Objects

One of the main issues identified during JavaScript validation was that JSLint reported the `document` and `window` objects as undeclared.

For example, the following JavaScript statement was identified by the validator:

```javascript
document.addEventListener("DOMContentLoaded", () => {
```

The `document` object is part of the Document Object Model (DOM), which allows JavaScript to access and interact with elements within an HTML document.

Within UniNotes, I used the `document` object to select HTML elements, register event listeners and control the behaviour of the responsive navigation menu.

The `window` object represents the browser window and provides access to browser-related functionality.

Within UniNotes, I used the `window` object to detect changes to the browser width and close the responsive navigation menu when the width exceeded 860 pixels.

For example:

```javascript
window.addEventListener("resize", function () {
    if (window.innerWidth > 860) {
        closeMenu();
    }
});
```

The reason these objects were identified as undeclared was because JSLint needed to recognise that the JavaScript was intended to execute within a browser environment.

Both `document` and `window` are provided by the browser and therefore do not need to be manually declared as JavaScript variables.

To resolve these warnings, I added the following configuration comments at the beginning of the JavaScript file:

```javascript
/*jslint browser*/
/*global document, window*/
```

The browser configuration informs JSLint that the JavaScript is intended to execute within a browser environment.

The global declaration explicitly identifies `document` and `window` as global objects that are available to the JavaScript code.

I made this change because declaring these objects as new JavaScript variables would have been unnecessary and could have interfered with the existing browser functionality.

Instead, configuring JSLint allowed the validator to recognise the intended execution environment without changing the functionality of the application.

This helped me understand the importance of configuring validation tools according to the environment in which the code is intended to execute.

#### ▸ Correction 2 - Arrow Function Complexity

Another issue identified during JavaScript validation was the use of arrow functions within several event listeners and supporting functions.

The original JavaScript code used arrow functions, as shown below:

```javascript
document.addEventListener("DOMContentLoaded", () => {
```

JSLint recommended using traditional function expressions when arrow functions became more complex.

To address this warning, I replaced the arrow function with a traditional function expression:

```javascript
document.addEventListener("DOMContentLoaded", function () {
```

I also made similar changes to the other event listeners responsible for handling navigation clicks, keyboard events and browser resizing.

The original `closeMenu()` function was written using an arrow function:

```javascript
const closeMenu = () => {
    toggle.setAttribute("aria-expanded", "false");
    toggle.setAttribute("aria-label", "Open navigation menu");
    menu.classList.remove("is-open");
};
```

I replaced this with a traditional function declaration:

```javascript
function closeMenu() {
    toggle.setAttribute("aria-expanded", "false");
    toggle.setAttribute("aria-label", "Open navigation menu");
    menu.classList.remove("is-open");
}
```

Arrow functions are a valid feature of modern JavaScript, and their use did not mean that the original JavaScript contained a syntax error.

However, I decided to follow the recommendations provided by JSLint to maintain a more consistent coding structure throughout the JavaScript file.

Traditional function expressions and declarations provide a clear structure when reading functions that contain multiple statements and conditional operations.

Although arrow functions and traditional functions have differences in how they handle certain JavaScript features, such as the `this` keyword, the functions within this JavaScript file did not depend on the lexical behaviour of `this`.

Therefore, replacing the arrow functions with traditional functions did not intentionally change the existing functionality of the responsive navigation menu.

This change can be considered a form of code refactoring because I improved the structure and readability of the existing code without introducing additional functionality.

#### ▸ Correction 3 - Line Length

JSLint also identified a conditional statement that exceeded the recommended maximum line length of 80 characters.

The original conditional statement was written as follows:

```javascript
if (!event.target.closest(".nav") && menu.classList.contains("is-open")) {
    closeMenu();
}
```

This conditional statement checks whether the user has clicked outside the navigation area and whether the responsive navigation menu is currently open.

If both conditions are satisfied, the `closeMenu()` function is executed.

Although the original conditional statement was valid JavaScript, writing multiple conditions on a single long line reduced the readability of the code.

To address this issue, I separated the conditions across multiple lines:

```javascript
if (
    !event.target.closest(".nav") &&
    menu.classList.contains("is-open")
) {
    closeMenu();
}
```

I made this change to improve the readability of the conditional statement and make it easier to identify the individual conditions being evaluated.

The logical AND operator (`&&`) was retained, meaning that both conditions must still be satisfied before the navigation menu is closed.

Therefore, this change only affected the formatting of the code rather than its logical behaviour.

This also improves maintainability because individual conditions can be reviewed and modified more easily during future development.

#### ▸ Correction 4 - Ternary Operator Formatting

After making the initial corrections, I carried out further JavaScript validation to identify whether the original warnings had been resolved.

During this process, JSLint identified two additional formatting warnings relating to the ternary operator used to update the accessibility label of the navigation button.

The original statement was written as follows:

```javascript
toggle.setAttribute(
    "aria-label",
    isOpen ? "Open navigation menu" : "Close navigation menu"
);
```

The ternary operator provides a shorter alternative to an `if/else` statement by returning a value depending on whether a condition evaluates to true or false.

Within this JavaScript code, the `isOpen` variable represents whether the responsive navigation menu is currently open.

If the navigation menu is currently open, selecting the navigation button will close the menu. Therefore, the accessibility label is updated to `"Open navigation menu"` to describe the next available action.

If the navigation menu is currently closed, selecting the navigation button will open the menu. Therefore, the accessibility label is updated to `"Close navigation menu"`.

This is particularly important for accessibility because the `aria-label` attribute provides an accessible name for the navigation button, which can be communicated to users through assistive technologies such as screen readers.

JSLint identified that the question mark (`?`) and colon (`:`) operators did not follow its expected formatting convention.

To address these warnings, I separated the ternary operator across multiple lines and aligned the operators correctly:

```javascript
        toggle.setAttribute(
            "aria-label",
            isOpen
            ? "Open navigation menu"
            : "Close navigation menu"
        );
```

I made this change because separating the condition and its possible outcomes makes the statement easier to read and follows the formatting requirements identified by JSLint.

The condition and both possible outcomes remained unchanged.

Therefore, this correction did not intentionally change how the navigation menu operated or how its accessibility label was updated.

#### ▸ JavaScript Retesting

After making the corrections, I submitted the updated JavaScript code to JSLint again to check whether the identified warnings had been resolved.

The validation process was carried out in multiple stages because additional formatting warnings were identified after the initial corrections had been made.

| Validation Stage | Number of Warnings | Outcome |
|---|---:|---|
| Initial Validation | 15 | Browser globals, arrow function complexity and line length warnings identified. |
| First Retest | 7 | Arrow function complexity and line length warnings resolved. |
| Second Retest | 2 | Undeclared browser object warnings resolved, with additional ternary operator formatting warnings identified. |
| Final Validation | 0 | All reported warnings resolved. |

The following screenshot shows the final JavaScript validation results after the corrections were implemented.

![Final JSLint validation results following JavaScript corrections](../static/images/testing/js-validation/jslint-fixed.png)

*Figure: Final JavaScript validation results following the correction of the warnings identified by JSLint.*

#### ▸ JavaScript Validation Summary

| Testing Criteria | Result |
|---|---|
| Validation Tool | JSLint |
| JavaScript Functionality | Responsive navigation menu |
| Initial Warnings | 15 |
| Final Warnings | 0 |
| Browser Global Warnings | Resolved |
| Arrow Function Warnings | Resolved |
| Line Length Warnings | Resolved |
| Ternary Operator Warnings | Resolved |
| Overall Validation Status | Passed |

#### ▸ JavaScript Validation Evaluation

Carrying out JavaScript validation helped me identify several areas where the quality, readability and consistency of my JavaScript code could be improved.

One of the main things I learned during this process was the importance of configuring a validation tool according to the environment in which the code is intended to execute.

For example, the warnings relating to the `document` and `window` objects were not caused by these objects being unavailable within the browser. Instead, the validation tool needed to recognise the browser environment and its available global objects.

I also developed a better understanding of the difference between JavaScript syntax errors and coding standard warnings.

Although the original JavaScript code contained several validation warnings, features such as arrow functions and ternary operators are valid JavaScript features.

However, following a consistent coding standard can improve readability and make the code easier to understand and maintain.

The changes made during this validation process were primarily related to code refactoring, formatting and validator configuration rather than introducing new functionality.

The process of validating the code, identifying warnings, implementing corrections and retesting also demonstrated the importance of carrying out iterative testing during software development.

It is important to recognise that successfully passing JavaScript validation does not guarantee that the application is completely free from functional or logical errors.

JSLint performs static code analysis, meaning that it analyses the structure of the JavaScript code without testing the actual behaviour of the responsive navigation menu within the browser.

Therefore, JavaScript validation should be used alongside manual functional testing, responsive design testing, browser compatibility testing and accessibility testing.

Overall, carrying out JavaScript validation helped me improve the quality and maintainability of the JavaScript code used within UniNotes while developing my understanding of JavaScript coding standards, code refactoring and static code analysis.


### Python PEP8 Validation

I carried out Python validation to ensure that the Python source code developed for UniNotes followed consistent coding conventions and to identify potential programming issues that could affect the readability and maintainability of the application.

PEP8 is the official style guide for Python code and provides recommendations for writing consistent, readable and well-structured Python code.

These recommendations include:

- Consistent indentation.
- Appropriate use of whitespace.
- Line length.
- Import formatting.
- Blank lines between functions and classes.
- Consistent code organisation.
- General code readability.

As UniNotes was developed using the Django framework, Python is responsible for several important areas of the application, including authentication, database interactions, form processing, authorisation and payment processing.

Therefore, maintaining consistent Python coding standards was important throughout the development of the application.

#### ▸ Validation Tool

I used Flake8 to carry out Python validation across the UniNotes project.


I selected Flake8 because it allowed me to validate multiple Python files simultaneously through the terminal rather than manually submitting each Python file to an online validator.

#### ▸ Validation Environment

Before carrying out the validation, I activated the virtual environment associated with the UniNotes project using the following command:

```bash
source venv/bin/activate
```

I then used the following command to install Flake8:

```bash
python3 -m pip install flake8
```

The terminal confirmed that Flake8 and its required dependencies were already installed within the virtual environment.

The following versions were identified during the validation process:

| Component | Version |
|---|---|
| Python | 3.13 |
| Flake8 | 7.5.0 |
| pycodestyle | 2.15.0 |
| Pyflakes | 4.1.0 |
| McCabe | 0.7.0 |

Using the project's virtual environment allowed me to carry out validation within an isolated Python environment without unnecessarily modifying the global Python environment.

#### ▸ Python Validation Process

I executed the following command from the root directory of the UniNotes project:

```bash
python3 -m flake8 . --exclude=.venv,venv,migrations,__pycache__,.git,staticfiles
```

The full stop (`.`) instructs Flake8 to recursively inspect applicable Python files within the current project directory.

I used the `--exclude` argument to exclude directories containing third-party dependencies, automatically generated files and internal version control files.

The following directories were excluded:

| Directory | Reason for Exclusion |
|---|---|
| `.venv` | Excludes an alternative virtual environment directory, if present. |
| `venv` | Excludes installed third-party Python packages. |
| `migrations` | Excludes Django database migration files, which are generally generated automatically. |
| `__pycache__` | Excludes automatically generated Python cache files. |
| `.git` | Excludes internal Git version control files. |
| `staticfiles` | Excludes collected static files generated for deployment. |

I excluded these directories because the purpose of the validation was to assess the Python source code developed for UniNotes rather than external dependencies or automatically generated files.

This helped ensure that the validation process remained focused on the relevant application code.

#### ▸ Python Validation Results

After executing the initial Flake8 validation command, no coding violations were displayed within the terminal.

To confirm the total number of reported violations, I executed the following command:

```bash
python3 -m flake8 . --exclude=.venv,venv,migrations,__pycache__,.git,staticfiles --statistics --count
```

The `--statistics` argument provides a summary of reported violations grouped by their respective error codes.

The `--count` argument displays the total number of reported violations identified during the validation process.

The terminal returned the following result:

```text
0
```

This confirmed that Flake8 did not identify any coding violations within the Python files included in the validation process under the active configuration.

Unlike the JavaScript validation process, no additional coding corrections were required following Python validation because no violations were reported.

#### ▸ Python Validation Evidence

The screenshot below demonstrates the activation of the Python virtual environment, confirmation of the installed Flake8 dependencies, execution of the validation commands and the final result of zero reported coding violations.

![Python PEP8 validation using Flake8](../static/images/testing/pep8-validation/pep8-validation.png)

*Figure: Python PEP8 validation using Flake8, demonstrating zero reported coding violations within the selected Python source files of the UniNotes project.*

#### ▸ Python Validation Summary

| Validation Criteria | Result |
|---|---|
| Validation Tool | Flake8 |
| Flake8 Version | 7.5.0 |
| Python Version | 3.13 |
| PEP8 Validation Tool | pycodestyle |
| Static Code Analysis Tool | Pyflakes |
| Validation Scope | Python source files, excluding specified directories |
| Total Reported Violations | 0 |
| Coding Corrections Required | None identified |
| Overall Validation Status | Passed |

#### ▸ Python Validation Evaluation

Carrying out Python validation allowed me to assess the quality, consistency and maintainability of the Python source code developed for UniNotes.

The validation process returned zero reported violations, providing evidence that the Python files included within the validation process followed the coding conventions enforced by the active Flake8 configuration.

One of the main advantages of using Flake8 was the ability to validate multiple Python files through a single terminal command.

This was particularly useful for UniNotes because the project contains multiple Django applications, with Python files responsible for different areas of functionality, including models, views, forms, URL configurations and automated tests.

I also developed a better understanding of the importance of excluding third-party dependencies and automatically generated files when carrying out code validation.

This allowed me to focus the validation process on the Python source code relevant to the development of the application.

However, it is important to recognise that passing Flake8 validation does not necessarily mean that the Python code is completely free from logical errors, security vulnerabilities or functional problems.

Flake8 performs static code analysis rather than executing the application to determine whether individual features function correctly.

Therefore, Python validation serves a different purpose from the automated Django tests documented earlier within this testing section.

The automated Django tests were used to assess application functionality and expected behaviour, whereas Flake8 was used to assess coding conventions and identify selected potential programming issues.

Using both testing approaches provided a more comprehensive testing strategy by considering both the functionality and the quality of the Python source code.

In future projects, I would consider integrating Flake8 into a continuous integration workflow so that Python validation could be performed automatically whenever new changes are committed to the GitHub repository.

This would help identify coding violations earlier in the development process and support the long-term maintainability of the application.

Overall, Python validation was successful, with zero reported violations and no additional coding corrections identified as necessary.


## Responsive Design Testing
![All devices resposnive testing](../static/images/testing/responsiveness/all-device-repsonsiveness.png)

### Purpose of Responsive Design Testing

I carried out responsive design testing to ensure that UniNotes provided a consistent, accessible and user-friendly experience across different screen sizes.

As UniNotes is an educational e-commerce platform, users may access the application using mobile phones, tablets, laptops and desktop computers.

It was therefore important to ensure that the application adapted to different viewport dimensions without negatively affecting its functionality, readability, visual presentation or usability.

### Testing Methodology

I used Google Chrome Developer Tools to simulate different viewport dimensions and assess the responsive behaviour of the application.

I also manually increased and decreased the viewport width to identify potential layout issues occurring between standard device dimensions.

During responsive design testing, I focused on the following areas:

- Navigation bar layout and functionality.
- Responsive mobile navigation.
- Text readability and content alignment.
- Image scaling and positioning.
- Subject and note card layouts.
- Button positioning and usability.
- Form layouts.
- Horizontal scrolling and content overflow.
- Overall visual consistency.

### Responsive Design Implementation

UniNotes uses several CSS techniques to support responsive design, including:

- **CSS Flexbox:** Used to organise and align navigation elements, buttons and other interface components.
- **CSS Grid:** Used to create responsive subject cards, note cards and page layouts.
- **CSS Media Queries:** Used to adjust application layouts according to the available viewport width.
- **Flexible Containers:** Used to prevent content from exceeding the available screen space.
- **Responsive Images:** Used to ensure images scale appropriately within their containers.
- **CSS Clamp Function:** Used to dynamically adjust typography and selected image dimensions.
- **Responsive Navigation:** Used to provide a collapsible navigation menu at smaller viewport widths.

These techniques allow UniNotes to adapt its interface according to the available screen space rather than relying entirely on fixed dimensions.

### Responsive Testing Results

| Test ID | Component | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| RD01 | General page layout | Page layouts adapt to different screen sizes | Layouts adapted as expected | Pass |
| RD02 | Text and content | Text remains readable and appropriately aligned | Content displayed correctly | Pass |
| RD03 | Images | Images scale appropriately within their containers | Images displayed correctly | Pass |
| RD04 | Subject cards | Subject cards adapt to the available screen space | Subject card layouts adjusted correctly | Pass |
| RD05 | Note cards | Note cards adapt to different viewport widths | Note card layouts adjusted correctly | Pass |
| RD06 | Forms | Forms remain usable at smaller viewport widths | Forms displayed correctly | Pass |
| RD07 | Buttons | Buttons remain visible and usable | Buttons displayed correctly | Pass |
| RD08 | Horizontal scrolling | No unintended horizontal page scrolling | No unintended horizontal scrolling identified | Pass |
| RD09 | Navigation bar | Navigation elements remain separated and readable | Navigation elements initially overlapped | Fail - Corrected |
| RD10 | Responsive navigation retesting | Navigation adapts without overlapping | Navigation displayed correctly following correction | Pass |

### Responsive Design Issue Identified

During the initial responsive design testing, I identified an issue where the navigation bar elements began to overlap when the viewport width was gradually reduced.

Although the remaining application layouts adapted as expected, the navigation issue negatively affected the visual presentation and usability of the application at certain intermediate viewport widths.

Following the identification of this issue, I reviewed the CSS responsible for the navigation layout and made adjustments to the responsive navigation styling.

The application was subsequently retested to confirm that the navigation issue had been resolved.

The full technical investigation, original CSS, revised CSS, explanation of the correction and before-and-after screenshot evidence are documented separately within the Bugs and Fixes section.

**See:** [Navigation Bar Overlapping at Smaller Screen Widths](bug-fixes.md#navigation-bar-overlapping-at-smaller-screen-widths)

### Responsive Design Retesting

Following the correction of the navigation bar issue, I repeated the responsive design testing to assess whether the application adapted correctly when the viewport width was increased or decreased.

The navigation bar displayed correctly following the correction, and the previously identified overlapping issue was resolved.

No further responsive layout issues were identified during the subsequent testing.

The navigation correction also retained the responsive behaviour of the remaining application components.

### Responsive Testing Summary

| Testing Criteria | Result |
|---|---|
| Testing Tool | Google Chrome Developer Tools |
| Testing Type | Manual Responsive Design Testing |
| Initial Responsive Issues Identified | 1 |
| Responsive Issues Corrected | 1 |
| Outstanding Responsive Issues Identified | 0 |
| Retesting Outcome | Passed |
| Overall Responsive Testing Status | Passed |

### Responsive Design Evaluation

Responsive design testing was an important part of the UniNotes development process because it allowed me to assess the adaptability and usability of the application across different viewport dimensions.

Although the majority of the application displayed correctly during the initial testing, the navigation bar issue demonstrated the importance of testing intermediate screen widths rather than relying exclusively on predefined mobile, tablet and desktop dimensions.

Identifying and correcting this issue improved my understanding of CSS Flexbox, absolute positioning, responsive media queries and the importance of selecting appropriate responsive breakpoints.

The testing process also demonstrated the importance of regression testing following changes to application styling.

By repeating the responsive testing after correcting the navigation issue, I was able to assess whether the modification resolved the original problem without negatively affecting the remaining application layouts.

One limitation of this testing approach is that Chrome Developer Tools simulates different viewport dimensions rather than reproducing every aspect of a physical device.

Physical device testing could provide additional evidence relating to touch interactions, device-specific rendering and real-world usability.

In future projects, I would consider introducing automated responsive testing using browser automation tools such as Playwright. This would allow responsive layouts to be assessed across multiple viewport dimensions more efficiently and consistently.

Overall, responsive design testing was successful. The identified navigation issue was corrected, subsequent responsive testing passed, and no further responsive layout issues were identified within the scope of the testing performed.


## Browser Compatibility Testing

### Purpose of Browser Compatibility Testing

I carried out browser compatibility testing to ensure that UniNotes provided a consistent and functional user experience across different web browsers.

Different web browsers use different rendering engines, which can result in variations in how HTML, CSS and JavaScript are interpreted and displayed.

As UniNotes is a web-based educational e-commerce platform, it was important to ensure that users could access the application without being restricted to a particular browser.

### Browsers Tested

I selected Google Chrome, Safari and Mozilla Firefox because these browsers were available within my development environment.

These browsers also use three different browser rendering engines, providing a broader range of compatibility testing.

| Browser | Rendering Engine | Operating System |
|---|---|---|
| Google Chrome | Blink | macOS |
| Safari | WebKit | macOS |
| Mozilla Firefox | Gecko | macOS |

Testing across these three rendering engines allowed me to assess whether the application behaved consistently across different browser technologies.

### Testing Methodology

I manually accessed UniNotes using each of the three browsers and assessed the application's appearance, layout and functionality.

During browser compatibility testing, I focused on the following areas:

- Page layout and visual consistency.
- Navigation bar functionality.
- Responsive navigation menu.
- CSS styling and positioning.
- Image rendering.
- Text readability.
- Form layouts and usability.
- Button functionality.
- JavaScript interactions.
- General application functionality.

The expected outcome was that UniNotes would display and function consistently across all three browsers without significant browser-specific issues.

### Browser Compatibility Testing Results

| Test ID | Browser | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| BC01 | Google Chrome | Application displays and functions correctly | Application displayed and functioned as expected | Pass |
| BC02 | Safari | Application displays and functions correctly | Application displayed and functioned as expected | Pass |
| BC03 | Mozilla Firefox | Application displays and functions correctly | Application displayed and functioned as expected | Pass |

No browser-specific compatibility issues were identified during the testing performed.

### Browser Compatibility Screenshot Evidence

#### ▸ Google Chrome

![UniNotes browser compatibility testing using Google Chrome](../static/images/testing/browser-testing/chrome-browser-testing.png)

*Figure: UniNotes displaying correctly within Google Chrome.*

#### ▸ Safari

![UniNotes browser compatibility testing using Safari](../static/images/testing/browser-testing/safari-browser-testing.png)

*Figure: UniNotes displaying correctly within Safari.*

#### ▸ Mozilla Firefox

![UniNotes browser compatibility testing using Mozilla Firefox](../static/images/testing/browser-testing/firefox-browser-testing.png)

*Figure: UniNotes displaying correctly within Mozilla Firefox.*

### Browser Compatibility Testing Summary

| Testing Criteria | Result |
|---|---|
| Testing Method | Manual Browser Compatibility Testing |
| Operating System | macOS |
| Browsers Tested | 3 |
| Browser Rendering Engines Tested | 3 |
| Tests Passed | 3 |
| Tests Failed | 0 |
| Browser-Specific Issues Identified | 0 |
| Corrections Required | None identified |
| Overall Testing Status | Passed |

### Browser Compatibility Testing Evaluation

Browser compatibility testing allowed me to assess whether UniNotes provided a consistent user experience across different web browsers.

Testing Google Chrome, Safari and Mozilla Firefox was particularly valuable because each browser uses a different rendering engine.

The successful testing outcomes provided evidence that the HTML, CSS and JavaScript used within UniNotes were compatible with the three browsers tested.

No browser-specific issues were identified during the testing process, and therefore no additional browser compatibility corrections were required.

However, one limitation of this testing approach was that testing was restricted to the browsers and operating system available within my development environment.

Microsoft Edge and browsers running on Windows, Linux, Android and iOS were not included within this testing process.

Consequently, although the application passed the browser compatibility tests performed, these results do not guarantee compatibility with every browser version, operating system or physical device.

In future projects, I would consider using automated browser testing tools such as Playwright or Selenium to perform compatibility testing across a wider range of browsers and environments.

This would improve testing coverage, reduce repetitive manual testing and help identify browser-specific issues earlier in the development process.

Overall, browser compatibility testing was successful, with all three tested browsers passing and no compatibility issues identified within the scope of the testing performed.


## Accessibility Testing

### Purpose of Accessibility Testing

I carried out accessibility testing to assess whether UniNotes provided an accessible and inclusive user experience.

As UniNotes is an educational platform, it is important that users with different accessibility requirements can navigate the application, access educational resources and interact with its features.

The Web Content Accessibility Guidelines (WCAG) were used as a reference for considering accessibility throughout the development and testing process.

Further information is available at:

[Web Content Accessibility Guidelines (WCAG)](https://www.w3.org/WAI/standards-guidelines/wcag/)

### Accessibility Implementation

Several accessibility features were incorporated into UniNotes to improve usability.

These include:

- Semantic HTML elements.
- Descriptive page headings.
- Alternative text for relevant images.
- Accessible form labels.
- Visible keyboard focus indicators.
- Keyboard-accessible navigation.
- A skip-to-content link.
- Accessible navigation buttons.
- ARIA attributes for the mobile navigation menu.
- Responsive layouts.
- Readable typography.
- Clear form validation messages.

These features were intended to reduce accessibility barriers and improve the overall user experience.

### Accessibility Testing Methodology

I manually assessed the accessibility of UniNotes by reviewing the application's interface and interacting with its available components.

The testing focused on whether users could navigate the application, understand its content and interact with its features without encountering significant accessibility barriers.

### Accessibility Testing Results

| Test ID | Accessibility Feature | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| AC01 | Keyboard navigation | Interactive elements can be accessed using the keyboard | Navigation worked as expected | Pass |
| AC02 | Focus indicators | Selected interactive elements display a visible focus indicator | Focus indicators displayed correctly | Pass |
| AC03 | Skip-to-content link | Users can bypass the main navigation | Skip link functioned correctly | Pass |
| AC04 | Alternative text | Relevant images contain appropriate alternative text | Alternative text was present | Pass |
| AC05 | Form labels | Form fields have identifiable labels | Form labels displayed correctly | Pass |
| AC06 | Heading structure | Headings follow a logical structure | Heading structure was appropriate | Pass |
| AC07 | Text readability | Text remains clear and readable | Text displayed correctly | Pass |
| AC08 | Colour contrast | Text remains distinguishable from its background | No issues identified during manual inspection | Pass |
| AC09 | Mobile navigation | Navigation can be accessed and operated | Navigation functioned correctly | Pass |
| AC10 | Form validation | Validation messages are clear and understandable | Validation messages displayed correctly | Pass |
| AC11 | Responsive accessibility | Content remains accessible at different viewport widths | Content remained accessible | Pass |
| AC12 | Buttons and links | Interactive elements are identifiable and usable | Buttons and links functioned correctly | Pass |

### Accessibility Screenshot Evidence

#### ▸ Keyboard Focus Indicator

![Visible keyboard focus indicator](../static/images/testing/accessibility-testing/keyboard-testing-focus.png)
*Figure: Visible focus indicator when navigating UniNotes using the keyboard.*

#### ▸ Skip-to-Content Link

![Accessible skip-to-content link](../static/images/testing/accessibility-testing/skip-link.png)

*Figure: Skip-to-content link becoming visible during keyboard navigation.*




### Accessibility Testing Summary

| Testing Criteria | Result |
|---|---|
| Testing Method | Manual Accessibility Testing |
| Accessibility Reference | WCAG |
| Tests Conducted | 12 |
| Tests Passed | 12 |
| Tests Failed | 0 |
| Accessibility Issues Identified | 0 |
| Corrections Required | None identified |
| Overall Testing Status | Passed |

### Accessibility Testing Evaluation

Accessibility testing allowed me to assess whether UniNotes incorporated accessibility features that supported a more inclusive user experience.

The successful testing outcomes demonstrated that the accessibility features included within the scope of manual testing functioned as expected.

Features such as keyboard navigation, visible focus indicators, semantic HTML, form labels and the skip-to-content link were particularly important because they help users navigate and interact with the application without relying entirely on a mouse.

However, passing manual accessibility testing does not necessarily demonstrate full compliance with the Web Content Accessibility Guidelines.

Manual inspection may not identify every accessibility issue, particularly those affecting users who rely on screen readers or other assistive technologies.


Automated accessibility assessment using Google Lighthouse provides an additional method of identifying potential accessibility issues.

The Lighthouse testing will be tested next.

Overall, the manual accessibility testing performed was successful, with no outstanding accessibility issues identified within the scope of the tests conducted.


## Lighthouse Testing

### Purpose of Lighthouse Testing

I used Google Lighthouse to evaluate the performance, accessibility, best practices and search engine optimisation (SEO) of UniNotes.

The purpose of Lighthouse testing was to identify potential technical issues and optimisation opportunities that were not immediately apparent during manual functionality, responsive design and browser compatibility testing.

As UniNotes is an educational e-commerce platform, it is important that the application provides an efficient and accessible user experience across different devices.

### Testing Methodology

I conducted Lighthouse testing using Google Chrome Developer Tools, using both mobile and desktop device configurations.

The initial testing focused on mobile performance because mobile users may experience slower network connections and have access to devices with more limited processing capabilities.

I selected the following pages for testing:

- Homepage.
- Subjects page.
- Login page.

The homepage and subjects page contained several image assets, whereas the login page did not contain the same volume of image content.

This allowed me to compare the performance of pages containing images against a page without substantial image content.

The following Lighthouse categories were assessed:

- **Performance:** Assesses page loading speed and responsiveness.
- **Accessibility:** Identifies potential accessibility issues.
- **Best Practices:** Assesses whether the application follows recommended web development practices.
- **SEO:** Assesses basic search engine optimisation requirements.

### Lighthouse Scoring Criteria

Lighthouse provides a score between 0 and 100 for each assessment category.

| Score Range | Classification |
|---|---|
| 0-49 | Poor |
| 50-89 | Needs improvement |
| 90-100 | Good |

These classifications were used to evaluate the results and identify areas requiring further optimisation.

### Initial Lighthouse Testing

#### ▸ Homepage - Mobile

![Initial homepage mobile Lighthouse results](../static/images/testing/lighthouse-testing/lighthouse-home-mobile-before.png)

*Figure: Initial mobile Lighthouse assessment of the homepage before image optimisation.*

The initial homepage Lighthouse assessment produced a performance score of approximately 70.

Although the application remained functional, the performance score indicated that further optimisation was required.

The Lighthouse report identified image optimisation as an area requiring improvement.

#### ▸ Subjects Page - Mobile

![Initial subjects page mobile Lighthouse results](../static/images/testing/lighthouse-testing/lighthouse-subjects-mobile-before.png)

*Figure: Initial mobile Lighthouse assessment of the subjects page before image optimisation.*

The subjects page also received a lower performance score.

This indicated that the performance issue was not restricted to the homepage and that other pages containing images could benefit from further optimisation.

#### ▸ Login Page - Mobile

![Login page mobile Lighthouse results](../static/images/testing/lighthouse-testing/lighthouse-login-mobile.png)

*Figure: Mobile Lighthouse assessment of the login page.*

The login page achieved a stronger performance result compared to the homepage and subjects page.

As the login page did not contain the same volume of image assets, it provided a useful comparison when investigating the potential causes of reduced performance on other pages.

The difference between the results supported the investigation into image file sizes and their impact on application performance.

### Performance Issue Identified

During the analysis of the initial Lighthouse reports, I identified that insufficiently compressed images were contributing to the reduced performance scores.

Several images used throughout UniNotes had been incorporated into the application without sufficient optimisation.

Although these images displayed correctly and did not affect the functionality of the application, their file sizes increased the amount of data required to load the pages.

This was particularly relevant to mobile users who may access the application through slower network connections.

The main performance issue identified during this investigation was insufficient image optimisation.

### Image Optimisation

To address the identified performance issue, I used an online image compression tool to reduce the file sizes of the images used throughout UniNotes.

**Tool used:** [Image Compressor](https://imagecompressor.com/)

The image optimisation process involved:

1. Identifying the images used throughout the application.
2. Selecting the original image files.
3. Uploading the images to the image compression tool.
4. Compressing the images to reduce their file sizes.
5. Reviewing the compression results.
6. Replacing the original images with their compressed versions.
7. Retesting the application using Google Lighthouse.

Rather than only compressing the images used on the homepage and subjects page, I extended the optimisation process to all application images.

This was a preventative approach intended to reduce unnecessary image file sizes throughout UniNotes and minimise the likelihood of similar performance issues occurring on other pages.

The image optimisation process was followed by further Lighthouse testing to determine whether the changes improved mobile performance.

**See:** [Mobile Lighthouse Retesting](#mobile-lighthouse-retesting)

### Mobile Lighthouse Retesting

Following the image optimisation process, I repeated the Lighthouse assessments on the homepage and subjects page using the mobile device configuration.

The purpose of retesting was to determine whether reducing image file sizes improved the performance of the affected pages.

#### ▸ Homepage - Mobile After Optimisation

![Homepage mobile Lighthouse results after image optimisation](../static/images/testing/lighthouse-testing/lighthouse-home-mobile-after.png)

*Figure: Mobile Lighthouse assessment of the homepage following image optimisation.*

The subsequent Lighthouse assessment demonstrated an improvement in homepage performance following the image compression process.

Although the performance score improved, it remained below the threshold of 90 required to achieve the good performance classification.

#### ▸ Subjects Page - Mobile After Optimisation

![Subjects page mobile Lighthouse results after image optimisation](../static/images/testing/lighthouse-testing/lighthouse-subjects-mobile-after.png)

*Figure: Mobile Lighthouse assessment of the subjects page following image optimisation.*

The subjects page also demonstrated improved performance following image compression.

The mobile performance scores reached approximately 75-80 following the optimisation process.

Although this represented an improvement compared to the initial Lighthouse assessments, further mobile performance optimisation could be beneficial.

### Desktop Lighthouse Testing

Following the image optimisation process, I conducted additional Lighthouse assessments using the desktop device configuration.

The purpose of desktop testing was to assess application performance under different simulated device conditions and compare the results against the mobile assessments.

#### ▸ Homepage - Desktop

![Homepage desktop Lighthouse results](../static/images/testing/lighthouse-testing/lighthouse-home-desktop.png)

*Figure: Desktop Lighthouse assessment of the homepage following image optimisation.*

The homepage achieved a desktop performance score of 96 out of 100.

This falls within the good performance classification and demonstrates that the homepage performed effectively under the desktop testing conditions.

#### ▸ Subjects Page - Desktop

![Subjects page desktop Lighthouse results](../static/images/testing/lighthouse-testing/lighthouse-subject-desktop.png)

*Figure: Desktop Lighthouse assessment of the subjects page following image optimisation.*

The subjects page also achieved a desktop performance score of 96 out of 100.

This demonstrated that both image-heavy pages achieved good performance results under the desktop testing conditions.

#### ▸ Login Page - Desktop

![Login page desktop Lighthouse results](../static/images/testing/lighthouse-testing/lighthouse-login-desktop.png)

*Figure: Desktop Lighthouse assessment of the login page.*

The desktop login page assessment was conducted to provide additional evidence of application performance across different page types and device configurations.

The login page was included as a comparison against the homepage and subjects page because it did not contain the same volume of image assets.

###  Lighthouse Testing Results

| Test ID | Page | Device | Testing Stage | Performance Score | Outcome |
|---|---|---|---|---|---|
| LH01 | Homepage | Mobile | Before optimisation | Approximately 70 | Needs improvement |
| LH02 | Subjects | Mobile | Before optimisation | Below 70 | Needs improvement |
| LH03 | Login | Mobile | Initial testing | Above 90 | Good |
| LH04 | Homepage | Mobile | After optimisation | Approximately 75-80 | Improved - needs further optimisation |
| LH05 | Subjects | Mobile | After optimisation | Approximately 75-80 | Improved - needs further optimisation |
| LH06 | Homepage | Desktop | After optimisation | 96 | Good |
| LH07 | Subjects | Desktop | After optimisation | 96 | Good |
| LH08 | Login | Desktop | Desktop testing | See screenshot evidence | Assessment completed |

The Lighthouse testing results demonstrated that the image optimisation process improved mobile performance on the homepage and subjects page.

Both pages also achieved a desktop performance score of 96 out of 100 following the optimisation process.

However, mobile performance remained within the range classified by Lighthouse as requiring improvement.

This demonstrated that although image compression was beneficial, additional performance optimisation could further improve the mobile user experience.

### Lighthouse Testing Summary

| Testing Criteria | Result |
|---|---|
| Testing Tool | Google Lighthouse |
| Browser | Google Chrome |
| Device Configurations | Mobile and Desktop |
| Pages Assessed | Homepage, Subjects and Login |
| Documented Lighthouse Assessments | 8 |
| Initial Performance Issue | Insufficient image optimisation |
| Correction Implemented | Application-wide image compression |
| Optimisation Tool | Image Compressor |
| Homepage Desktop Performance | 96/100 |
| Subjects Desktop Performance | 96/100 |
| Mobile Performance After Optimisation | Approximately 75-80/100 |
| Desktop Performance Classification for Homepage and Subjects | Good |
| Mobile Performance Classification for Homepage and Subjects | Needs improvement |
| Mobile Retesting Outcome | Performance improved |
| Further Optimisation Required | Mobile performance |
| Overall Optimisation Outcome | Successful improvement with remaining mobile performance limitations |

### Remaining Performance Limitations

Although the image optimisation process improved mobile performance, the application did not consistently achieve a mobile performance score of 90 or above.

This indicated that image compression alone may not be sufficient to achieve optimal performance across all device configurations.

Potential areas for further investigation include:

- Server response times.
- Render-blocking CSS and JavaScript resources.
- Browser caching configuration.
- Responsive image delivery.
- Image dimensions.
- Modern image formats such as WebP and AVIF.
- Lazy loading of images outside the initial viewport.
- Optimisation of static resources.

These represent potential areas for future investigation rather than confirmed causes of the remaining mobile performance limitations.

Further mobile performance optimisation has been identified as a future development opportunity.

### Lighthouse Testing Limitations

Although Lighthouse provided valuable automated testing evidence, there were several limitations associated with the testing process.

Lighthouse results may vary depending on network conditions, server response times, browser configuration and available processing resources.

The mobile device configuration simulates mobile testing conditions rather than reproducing every aspect of a physical mobile device.

Additionally, the documented Lighthouse assessments were conducted on selected representative pages rather than every individual page within UniNotes.

The initial performance assessments focused on mobile devices, meaning that a direct before-and-after desktop performance comparison was not available.

Automated Lighthouse accessibility assessments also do not guarantee full compliance with the Web Content Accessibility Guidelines.

Therefore, Lighthouse testing was used alongside manual accessibility, functionality, responsive design and browser compatibility testing rather than as a replacement for these testing methods.

### Lighthouse Testing Evaluation

Lighthouse testing was an important part of the UniNotes development and testing process because it allowed me to identify performance issues that were not immediately apparent during manual testing.

Although the application displayed and functioned correctly, the initial Lighthouse assessments demonstrated that some pages required further performance optimisation.

Comparing the homepage and subjects page against the login page helped me investigate the relationship between image file sizes and website performance.

The Lighthouse recommendations provided further evidence that image optimisation was an area requiring improvement.

Rather than limiting the correction to the images associated with the initially identified performance issues, I compressed all application images.

This demonstrated a preventative approach to software development, where improvements were applied throughout the application to reduce the likelihood of similar issues occurring elsewhere.

Following the optimisation process, I repeated the mobile Lighthouse assessments and observed improved performance on both the homepage and subjects page.

The additional desktop assessments demonstrated that both pages achieved a performance score of 96 out of 100.

However, the mobile performance scores remained approximately 75-80, demonstrating that further optimisation could improve the mobile user experience.

This process improved my understanding of the relationship between image file sizes, network data transfer, resource loading and web application performance.

It also demonstrated that successful functionality testing does not necessarily mean that an application has been fully optimised.

In future projects, I would incorporate image optimisation earlier in the development lifecycle rather than waiting until the performance testing stage.

I would also consider introducing automated performance testing, modern image formats, responsive image delivery and improved caching strategies.

Overall, Lighthouse testing was successful because it allowed me to identify a genuine performance issue, investigate its cause, implement an appropriate correction, collect supporting evidence and evaluate the effectiveness of the optimisation.

Although further mobile performance improvements remain possible, the testing process demonstrated measurable improvements and highlighted the importance of iterative testing and continuous improvement throughout the software development lifecycle.


## Known Issues and Limitations

### Overview of Known Issues and Limitations

Throughout the development and testing of UniNotes, I identified, investigated and corrected several technical issues.

However, due to the project timeframe, available resources and the defined scope of the application, not every potential improvement was implemented.

I prioritised issues that directly affected the functionality, security, usability and reliability of the application.

The remaining limitations were evaluated according to their impact on the application, the risks associated with leaving them unresolved and the additional development time required to address them.

### Known Issues

#### ▸ Mobile Performance Optimisation

**Issue Identified**

Following application-wide image compression, mobile Lighthouse performance scores improved to approximately 75-80, whilst both the homepage and subjects page achieved desktop performance scores of 96 out of 100.

Although the mobile performance improved, the results remained below the threshold of 90 required to achieve the good performance classification.

**Impact on the Application**

Users accessing UniNotes through slower mobile network connections may experience longer page loading times compared to desktop users.

However, no functional issues were identified as a result of the remaining performance limitation.

**Justification for Not Fully Resolving the Issue**

I decided not to undertake further extensive performance optimisation within the current development timeframe because the application remained functional and usable across the tested device configurations.

The initial image compression process had already demonstrated measurable improvements in mobile performance.

Further optimisation would require additional investigation into server response times, resource loading, caching strategies and image delivery methods.

Implementing these changes could also require additional regression testing to ensure that existing application functionality was not negatively affected.

I therefore prioritised completing and validating the core application functionality, including authentication, educational resource management and payment functionality, rather than attempting to achieve a perfect Lighthouse performance score.

**Future Improvement**

Future development could include:

- Converting images to modern formats such as WebP or AVIF.
- Implementing responsive image delivery.
- Introducing lazy loading where appropriate.
- Reviewing render-blocking CSS and JavaScript resources.
- Investigating server response times.
- Improving browser caching strategies.

**Status:** Partially resolved - performance improved, with further mobile optimisation identified as a future improvement.

**See:** [Lighthouse Testing](#lighthouse-testing)

### Resolved Issues

Throughout development and testing, several issues were identified and corrected.

| Issue | Correction Implemented | Status |
|---|---|---|
| Navigation bar elements overlapping at smaller viewport widths | Adjusted responsive navigation styling and breakpoints | Resolved |
| JavaScript validation warnings | Refactored JavaScript and corrected formatting issues | Resolved |
| Insufficient image compression | Compressed all application images and repeated Lighthouse testing | Improved - further optimisation possible |
| Unhandled Stripe Checkout API exceptions | Implemented Stripe exception handling and user feedback using test-driven development | Resolved for the tested failure scenario |

These issues were prioritised because they directly affected application usability, code quality or performance.

The full technical investigations, corrections and supporting evidence are documented separately.

**See:** [Bugs and Fixes](bug-fixes.md)

### Testing Limitations

#### ▸ Browser Compatibility Limitations

**Limitation**

Browser compatibility testing was conducted using Google Chrome, Safari and Mozilla Firefox.

Microsoft Edge and a wider range of browser versions and operating systems were not included within the testing process.

**Impact**

Although UniNotes functioned correctly across the three tested browsers, compatibility across every browser and operating system cannot be guaranteed.

**Justification**

I selected Google Chrome, Safari and Mozilla Firefox because they were available within my development environment and represented three different browser rendering engines: Blink, WebKit and Gecko.

Testing across these three rendering engines provided a reasonable level of browser compatibility coverage within the available project timeframe.

Although Microsoft Edge was not independently tested, it uses the Blink rendering engine, which is also used by Google Chrome.

This reduced the priority of additional Edge testing, although it does not guarantee identical behaviour between the two browsers.

I therefore prioritised testing across different rendering engines rather than testing every available browser.

**Future Improvement**

Future development could include automated cross-browser testing using Playwright or Selenium and additional testing across different operating systems and browser versions.

#### ▸ Responsive Design Testing Limitations

**Limitation**

Responsive design testing was primarily conducted using Google Chrome Developer Tools rather than a comprehensive range of physical devices.

**Impact**

Although the application adapted correctly across the tested viewport dimensions, simulated device testing does not reproduce every aspect of a physical device.

Differences in touch interactions, hardware capabilities and browser behaviour may affect the user experience.

**Justification**

Testing across a comprehensive range of physical devices would require access to additional mobile phones, tablets and operating systems.

Google Chrome Developer Tools provided an accessible and efficient method of testing different viewport dimensions within my existing development environment.

This approach successfully identified the navigation bar overlapping issue, which was subsequently corrected and retested.

As no further responsive layout issues were identified within the testing performed, I considered the available responsive testing sufficient for the current project scope.

I prioritised correcting the identified navigation issue rather than attempting to test every possible physical device configuration.

**Future Improvement**

Future development could include physical device testing and automated responsive testing across a wider range of screen sizes and device configurations.

#### ▸ Accessibility Testing Limitations

**Limitation**

Accessibility testing was conducted through manual inspection and automated Lighthouse assessments.

Comprehensive screen reader testing and accessibility testing involving users with different accessibility requirements were not included.

**Impact**

Although the accessibility features tested functioned as expected, the results do not guarantee full compliance with the Web Content Accessibility Guidelines (WCAG).

Certain accessibility barriers may remain unidentified.

**Justification**

I prioritised implementing and testing fundamental accessibility features, including semantic HTML, keyboard navigation, visible focus indicators, accessible form labels and alternative text.

These features provided a foundation for an accessible application within the available development timeframe.

A comprehensive accessibility assessment would require additional specialist testing, knowledge of assistive technologies and potentially participation from users with different accessibility requirements.

As this level of assessment extended beyond the testing scope of the current project, I documented it as a limitation rather than claiming full accessibility compliance without sufficient supporting evidence.

**Future Improvement**

Future development could include:

- Screen reader testing using VoiceOver or NVDA.
- Specialist accessibility testing using axe DevTools.
- Formal colour contrast measurements.
- Accessibility testing involving users with different accessibility requirements.
- A more comprehensive assessment against WCAG success criteria.

#### ▸ Automated Testing Limitations

**Limitation**

Automated testing was used to assess selected areas of the application's functionality.

However, not every possible user interaction, input combination or unexpected scenario was covered by automated tests.

**Impact**

Certain edge cases or regression issues may remain unidentified, particularly in scenarios that were not included within the automated testing process.

**Justification**

I prioritised automated tests for important areas of the application where failures could negatively affect core functionality.

Developing automated tests for every possible interaction would require significant additional development time and ongoing test maintenance.

To provide broader testing coverage, I combined automated testing with manual functionality testing, user story acceptance testing and other validation methods.

This allowed me to assess important application features without relying entirely on a single testing methodology.

Given the available development timeframe, I considered a combination of automated and manual testing more appropriate than attempting to automate every possible test scenario.

**Future Improvement**

Future development could include expanding automated test coverage, introducing additional edge-case tests and implementing automated end-to-end browser testing.

#### ▸ Performance Testing Coverage Limitations

**Limitation**

The documented Lighthouse assessments focused on selected representative pages, including the homepage, subjects page and login page.

A comprehensive Lighthouse assessment of every individual page was not documented.

**Impact**

The performance results cannot be used to guarantee that every page within UniNotes achieves the same level of performance.

**Justification**

I selected the homepage and subjects page because they contained several image assets and were particularly relevant to the identified performance issue.

The login page was selected as a comparison because it did not contain the same volume of image content.

This allowed me to investigate the relationship between image file sizes and application performance.

Rather than repeating and documenting identical assessments across every page, I prioritised investigating the identified performance issue, implementing image compression throughout the application and collecting meaningful before-and-after evidence.

This provided evidence of the effectiveness of the correction whilst keeping the performance testing process proportionate to the project scope.

**Future Improvement**

Future development could include automated Lighthouse assessments across all application pages and continuous performance monitoring to identify performance regressions.

#### ▸ Scalability and Load Testing Limitations

**Limitation**

Dedicated load and stress testing was not conducted to establish how UniNotes would perform under a large number of simultaneous users.

**Impact**

Although the application functioned correctly within the testing environment, its ability to maintain performance under significantly increased traffic has not been established.

**Justification**

The primary objective of the current project was to develop and demonstrate a functional educational e-commerce application rather than establish its capacity for large-scale commercial usage.

I therefore prioritised functionality, usability, security and deployment testing over large-scale infrastructure testing.

Conducting meaningful load and stress testing would require defining expected traffic levels, configuring an appropriate testing environment and monitoring server and database performance.

Without established production traffic requirements, large-scale load testing would provide limited evidence of whether the application met its intended usage requirements.

I therefore identified scalability testing as a future development activity that could be undertaken when realistic usage requirements have been established.

**Future Improvement**

Future development could include using tools such as Locust or Apache JMeter to assess:

- Application response times.
- Concurrent user capacity.
- Database performance.
- Server resource consumption.
- Application behaviour under increased traffic.
- Recovery following periods of high demand.

### Prioritisation of Remaining Limitations

The remaining limitations were prioritised according to their potential impact on the application and its users.

| Limitation | Potential Impact | Reason for Deferral | Future Priority |
|---|---|---|---|
| Mobile performance optimisation | Longer loading times for some mobile users | Performance improved and core functionality remained usable | High |
| Browser compatibility coverage | Potential browser-specific issues | Three major rendering engines were successfully tested | Medium |
| Physical device testing | Potential device-specific usability issues | Simulated viewport testing provided useful responsive coverage | Medium |
| Comprehensive accessibility testing | Potential unidentified accessibility barriers | Additional specialist testing and resources required | High |
| Expanded automated testing | Potential unidentified edge cases | Core functionality was assessed through multiple testing methods | Medium |
| Comprehensive performance testing | Potential unidentified page-specific performance issues | Representative pages were selected to investigate the identified issue | Medium |
| Load and stress testing | Unverified performance under increased traffic | Large-scale usage was outside the current project scope | Medium |

The priorities represent the recommended order in which these limitations could be investigated during future development.

They do not indicate that the application is free from all possible defects.

### Known Issues and Limitations Evaluation

Documenting known issues and limitations was an important part of the UniNotes development process because it allowed me to critically evaluate the application rather than relying solely on successful testing outcomes.

Throughout development, I recognised that attempting to implement every possible improvement within the available timeframe would not necessarily represent an effective use of development resources.

I therefore prioritised issues according to their impact on core application functionality, usability, security and reliability.

Issues that directly affected the user experience, such as the navigation bar overlapping at smaller viewport widths, were investigated and corrected.

Performance issues were also investigated through Lighthouse testing, resulting in application-wide image compression and measurable improvements in mobile performance.

However, where further improvements required additional development time, specialist resources or expanded testing environments, I documented them as limitations and identified appropriate future development opportunities.

This approach allowed me to balance the quality of the application against the available development timeframe and defined project scope.

It also improved my understanding of technical debt, development prioritisation, risk management and the importance of making justified development decisions.

Leaving a limitation unresolved does not necessarily mean that it has been ignored. Instead, it requires an assessment of its potential impact, the risks associated with deferring it and the resources required to address it.

Overall, the remaining limitations provide a clear foundation for future development whilst maintaining transparency regarding the current capabilities of UniNotes.

### Final Deployment and Verification
Following the completion of the remaining development tasks, I deployed the final version of UniNotes to Heroku on 15 December 2026.

I repeated the main application tests in both the local development environment and the deployed production environment to ensure that the functionality remained consistent and that the latest changes had not introduced any new errors.

#### ▸ Django Deployment Security Check

On 16 December 2026, I carried out an additional security check directly within the Heroku production environment using the following command:

```bash
heroku run -- python manage.py check --deploy
```

![Django Deployment Security Check](../static/images/testing/django-deployment-security-check.png)

The results identified no errors and one security warning relating to `SECURE_HSTS_PRELOAD`.

| Security check | Result |
| --- | --- |
| Security errors | 0 |
| Security warnings | 1 |
| Warning reference | security.W021 |
| Resolution | Reviewed and justified |

##### Justification for Remaining Warning

The remaining warning relates to `SECURE_HSTS_PRELOAD`, which allows a website to be eligible for inclusion in browsers' HSTS preload lists.

I made the decision to leave this setting disabled because UniNotes already implements HTTPS redirection, HTTP Strict Transport Security (HSTS), secure session cookies and secure CSRF cookies.

Enabling HSTS preloading would introduce a longer-term HTTPS commitment that is unnecessary for the current scope of the project. HSTS preloading also requires additional eligibility checks and submission to the browser preload list.

Leaving this setting disabled does not disable the existing HSTS configuration or HTTPS protection.

The warning has therefore been reviewed, documented and accepted as a current project limitation rather than ignored. HSTS preloading could be considered during future development if the application requires it.

This check provides additional evidence alongside the existing production configuration, environment variable and version control security evidence.

#### ▸ Final Deployment Information

Final deployment verification was carried out on 16 December 2026.

| Verification | Result |
|---|---|
| Hosting platform | Heroku |
| Application | UniNotes |
| Verified release | v133 |
| Deployed commit | 45768f43 |
| Local commit | 45768f4 |
| Git branch | main |
| GitHub synchronisation | Up to date |
| Working directory | Clean |

The Heroku release history was checked against the latest local Git commit. Both referenced the same commit, confirming that the committed local version matched the deployed revision at the time of verification. The local branch was also up to date with GitHub, with no outstanding uncommitted changes.

#### ▸ Final Application Verification

The main application functionality was tested again in both environments to confirm that the deployed application behaved consistently with the local development version.

| Test | Local result | Heroku result | Status |
| --- | --- | --- | --- |
| Homepage and navigation | Working | Working | PASS |
| Browse study notes | Working | Working | PASS |
| Search functionality | Working | Working | PASS |
| Subject filtering | Working | Working | PASS |
| User registration | Working | Working | PASS |
| User login | Working | Working | PASS |
| User logout | Working | Working | PASS |
| Create revision notes | Working | Working | PASS |
| Read revision notes | Working | Working | PASS |
| Update revision notes | Working | Working | PASS |
| Delete revision notes | Working | Working | PASS |
| Attachment downloads | Working | Working | PASS |
| User ownership restrictions | Working | Working | PASS |
| Successful Stripe payments | Working | Working | PASS |
| Cancelled Stripe payments | Working | Working | PASS |
| Purchased resource downloads | Working | Working | PASS |
| Internal navigation links | Working | Working | PASS |

On 16 December 2026, I repeated the final functional checks to ensure that UniNotes continued to work as expected.

The application functionality, including authentication, navigation, search, subject filtering, CRUD operations, Stripe payments and resource downloads, was verified.

The local and deployed versions demonstrated consistent functionality, satisfying the deployment verification requirements.

All tested internal navigation links worked correctly. No unnecessary commented-out executable code was identified during the documented source code review, providing evidence.

The results of the final verification are recorded in the testing tables above.


#### ▸ Final Code Review and Internal Links

Before completing the final deployment, I reviewed the source code to identify unnecessary commented-out executable code and broken internal links.

| Area reviewed | Expected result | Actual result | Status |
| --- | --- | --- | --- |
| Python files | No unnecessary commented-out code | None identified | PASS |
| HTML templates | No unnecessary commented-out code | None identified | PASS |
| CSS files | No unnecessary commented-out code | None identified | PASS |
| JavaScript files | No unnecessary commented-out code | None identified | PASS |
| Internal navigation links | All tested links work correctly | Working | PASS |

Relevant explanatory comments were retained throughout the source code to improve readability and maintainability.

The final navigation checks confirmed that users could access the main pages and features without encountering broken internal links.

#### ▸ Final Production Security Verification

I repeated the production configuration checks directly within the Heroku environment to ensure that UniNotes was using the correct production settings.

During the initial security check, I identified that the Django SECRET_KEY was not being loaded from a Heroku environment variable.

Although a secret key was configured, the verification showed that it was not being retrieved from the expected environment variable.

To resolve this issue, I generated a new Django secret key and configured it securely through the Heroku configuration variables. This change was recorded in Heroku release v112.

I then repeated the production security verification.

| Security check | Expected result | Actual result | Status |
| --- | --- | --- | --- |
| DEBUG mode | False | False | PASS |
| Production database | PostgreSQL | PostgreSQL | PASS |
| SECRET_KEY from environment | True | True | PASS |
| Stripe secret configured | True | True | PASS |
| Secure session cookies | True | True | PASS |
| Secure CSRF cookies | True | True | PASS |

The verification command was designed to confirm that the sensitive configuration values were correctly configured without displaying the actual secret keys.

The local .env file is excluded from version control through the .gitignore file.

Further information regarding environment variables, security measures and application configuration can be found in the [Code Quality documentation](code-quality.md).

#### ▸ Final Deployment Evidence

![Final Heroku Deployment](../static/images/testing/final-heroku-deployment.png)

The screenshot above shows the Heroku release history, including the final verified deployment v115, Git commit d70f5ae1 and the SECRET_KEY configuration change recorded in release v112.

![Final Production Security Verification](../static/images/testing/production-security-final.png)

The screenshot above demonstrates that DEBUG was disabled, PostgreSQL was connected, the Django secret key was loaded from an environment variable and secure cookies were enabled.

#### ▸ Final Deployment Conclusion

The final deployment verification confirmed that the main functionality of UniNotes worked as expected in both the local development and Heroku production environments.

No broken internal application links or unnecessary commented-out executable code were identified during the final review.

The production security verification confirmed that the application was running with DEBUG disabled and that the Django secret key was retrieved from a protected environment variable.

All core production verification checks passed successfully. One advisory security warning relating to HSTS preloading remained, which was reviewed, justified and documented as an accepted project limitation.

This completed the final deployment and verification stage of the UniNotes development process.

Any subsequent documentation-only commits may produce a newer Heroku release without changing the application functionality verified in release v115.