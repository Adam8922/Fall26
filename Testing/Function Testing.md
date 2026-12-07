---
title: "Testing Levels and Functional Validation"
aliases:
  - Testing Levels
  - Functional Validation
  - Unit, Integration, System and Acceptance Testing
  - CSE337 Testing Levels
  - Testing Pyramid and TDD
tags:
  - software-testing
  - cse337
  - testing-levels
  - functional-testing
  - unit-testing
  - integration-testing
  - system-testing
  - acceptance-testing
  - tdd
  - mocking
---

# Testing Levels and Functional Validation

## Contents

- [[#1. Functional Testing Across Testing Levels]]
- [[#2. Unit Testing]]
- [[#3. Integration Testing]]
- [[#4. System Testing]]
- [[#5. Acceptance Testing]]
- [[#6. AI Across the Testing Levels]]
- [[#7. Putting the Levels Together]]

---

## 1. Functional Testing Across Testing Levels

### 1.1 Test type versus test level

Two ideas are easy to confuse, so separate them first.

- A **test level** describes *how much of the system* is under test at a given moment: a single function, a group of components, the whole application, or the whole application judged against business needs.
- A **test type** describes *what kind of property* is being checked. **Functional testing** is a test type: it checks that the software behaves according to its specified requirements.

Functional testing is therefore not a fifth level. It is applied at every level, and the scope grows as you move up.

| Level | Scope | Illustrative example |
|---|---|---|
| Unit | Functions and classes | `calculateGrade(95)` returns `A` |
| Integration | Interactions between components | `StudentService` + Repository + Database |
| System | The complete application | A complete course registration workflow |
| Acceptance | Business needs | The registrar validates enrollment rules and grading policies |

> [!important]
> Functional testing is a **test type**. Unit, integration, system, and acceptance are **test levels**. The general strategy is to start small, then verify interactions, then verify complete workflows.

### 1.2 Why functional testing matters

Functional testing confirms that the software does what the requirements say it should do. Its value comes from several directions:

- **It validates business logic.** Each feature is checked from the point of view of the user: does it work as intended?
- **It finds critical defects early.** A defect found early is much cheaper to fix than one found late in the lifecycle.
- **It improves user satisfaction.** Users get the functionality they expect.
- **It reduces compliance and contractual risk.** Requirements that appear in contracts can be demonstrated as met.
- **It is the foundation for other quality work.** Functional correctness is the base that performance testing and security testing build on.

### 1.3 The testing pyramid

The testing pyramid is a guideline for how to distribute automated tests across the levels. The wide base holds many small, focused tests; the narrow top holds a few broad, expensive ones.

![[Assets/Figures/testing-pyramid.svg]]

The reason for the shape is economics. As you move up, tests exercise more of the system, so they run more slowly, cost more to build and maintain, and tell you about a problem later.

| Level | Speed | Cost | Feedback |
|---|---|---|---|
| Unit | Fastest | Lowest | Immediate |
| Integration | Medium | Medium | Minutes |
| System | Slower | Higher | Delayed |
| Acceptance | Slowest | Highest | Latest |

> [!important]
> Most automated tests should be unit tests, because they are fast, inexpensive, and give rapid feedback.

The pyramid has three layers while the table has four levels. The reconciliation is that **end-to-end tests are often covered during system and acceptance testing**.

A running example in one system, a Student Management System, shows the three layers:

| Pyramid layer | Example |
|---|---|
| Unit | `calculateGrade(95)` returns `A` |
| Integration | Grade Service + Repository + Database |
| End-to-end | Enter marks, save them, view the final grade |

> [!tip]
> Acceptance criteria can be checked at several levels, not only through the user interface. A business rule such as "marks of 90 or above earn an A" can be verified cheaply by a unit test and then confirmed once through a full workflow.

### 1.4 Which defects each level finds

Each level is good at catching a different class of problem, which is why no single level is enough.

| Level | Typical defects |
|---|---|
| Unit | Logic errors, incorrect calculations |
| Integration | Interface and communication failures |
| System | Workflow and configuration issues |
| Acceptance | Business-rule and requirement mismatches |

---

## 2. Unit Testing

### 2.1 What unit testing is

**Unit testing** is the testing of an individual software unit in isolation, to confirm that the unit performs as expected.

- A *unit* can be a function, method, procedure, class, or object.
- It is usually performed by developers during the coding phase.
- It is the first level of testing in the V-Model, coming before integration testing.
- It can be automated with a unit test framework, so that test cases are written once and re-run cheaply.

> [!warning]
> Passing unit tests does not prove that the whole system works. Unit tests give focused confidence about individual units, nothing more. The later levels exist precisely to cover what units cannot show.

### 2.2 Why unit testing is worth doing

Unit testing sits in a short feedback loop: write code, test it, get feedback, improve the code.

| Benefit | What it means |
|---|---|
| Fast feedback | A check runs quickly because no full application is needed |
| Easier diagnosis | A failing test points at a small unit, so the source of the defect is easy to find |
| Frequent execution | Tests can run during development and in Continuous Integration (CI) |
| Safer refactoring | After a code change, the tests confirm that behavior is unchanged |

### 2.3 Unit testing in a modern pipeline

In modern development, tests are not a phase at the end; they are automated stages in a pipeline that runs on every change.

```mermaid
flowchart LR
    A["Code"] --> B["Build"]
    B --> C["Unit tests"]
    C --> D["Integration tests"]
    D --> E["System tests"]
    E --> F["Deploy"]
    F --> G["Monitor"]
    G -. "feedback" .-> A
```

The unit stage comes first because it is the cheapest and fastest, so a broken change is rejected before it consumes slower, more expensive stages. This supports Agile and DevOps practice, enables continuous delivery, and gives automated quality checks before software is released. Common CI/CD platforms include GitHub Actions, Azure DevOps, Jenkins, and GitLab CI/CD.

### 2.4 Anatomy of a test framework

Frameworks such as **JUnit** (for Java) are built from a few cooperating roles. Understanding them also clarifies the vocabulary of stubs and drivers used later in integration testing.

```mermaid
flowchart TD
    H["Harness: controls the environment"]
    D["Driver: inputs commands"]
    P["Program unit under test"]
    S["Stubs: provide functionality"]
    O["Oracle: produces expected output"]
    C["Output comparison"]
    R["Result"]
    H --> D
    H --> S
    D --> P
    S <--> P
    P -- "actual output" --> C
    O -- "expected output" --> C
    C --> R
```

| Role | Responsibility |
|---|---|
| Harness | Simulates the deployment environment (for example network, OS) and controls the environment of the test |
| Driver | Substitutes for a main or calling program. It calls the module under test, initializes objects and parameters, runs the test, and cleans up |
| Stubs | Mock objects that replace system functionality that is unfinished or unavailable, supplying what the unit needs |
| Oracle | The source of the *expected* output |
| Output comparison | Compares actual output with the oracle's expected output and reports the result |

### 2.5 Assertions: expected versus actual

An **assertion** states what the correct outcome should be and checks it automatically. If the actual result matches the expected result, the test passes; if not, it fails. Assertions are described as the language of testing.

Take the requirement "a student with mark 95 receives grade A". The test is:

```java
assertEquals("A", calculateGrade(95));
```

The first argument is the **expected** value and the second is the **actual** value produced by the code.

| Actual value returned | Outcome |
|---|---|
| `A` | Pass |
| `B` | Fail |

`assertEquals(expected, actual)` is probably the most used assertion. It passes when `expected.equals(actual)` holds.

```java
@Test
public void assertEquals_demo() {
    int expected = 4;
    int actual = 2 + 2;
    assertEquals(expected, actual);
}
```

Here $2 + 2 = 4$, so the test passes. If the expected value had been written as 5, the framework would report a failure of the form `java.lang.AssertionError: Expected: 5 Actual: 4`, which tells you both values at once.

`assertNotEquals(unexpected, actual)` is the inverse: it passes when the two values are different.

Different aspects of behavior call for different assertions:

| Assertion | Purpose | Example |
|---|---|---|
| `assertEquals()` | Two values are equal | `assertEquals("A", calculateGrade(95));` |
| `assertTrue()` | A condition is true | `assertTrue(mark >= 90);` |
| `assertFalse()` | A condition is false | `assertFalse(mark < 0);` |
| `assertNotNull()` | An object exists | `assertNotNull(student);` |
| `assertThrows()` | An exception is thrown | `assertThrows(IllegalArgumentException.class, () -> calculateGrade(-5));` |

`assertThrows` is how error handling is tested: the test passes only if the code raises the named exception, such as when an invalid mark of $-5$ is supplied.

### 2.6 The Arrange - Act - Assert (AAA) pattern

AAA is a simple, widely used structure for writing a unit test. It separates a test into three phases:

1. **Arrange**: prepare the test data and the objects required.
2. **Act**: execute the functionality being tested.
3. **Assert**: verify the result.

```java
// Arrange
Calculator calculator = new Calculator();

// Act
int result = calculator.add(2, 3);

// Assert
assertEquals(5, result);
```

Keeping setup, execution, and verification visibly separate improves readability, organizes the test code, simplifies maintenance, and makes the intent of the test clear. A reader can tell at a glance what is being set up, what is being exercised, and what is being claimed.

### 2.7 Anatomy of a complete test case

A well-formed test case contains these elements:

| Element | Meaning |
|---|---|
| Test input | Any input data required |
| Expected output | The result the test should produce |
| Initialization | Steps performed before the test executes |
| Test steps | The interactions (such as method calls) and the oracle that compares actual output with expected output |
| Tear down | Cleanup after execution |

The lifecycle runs in order: **setup, then execute the test, then verify the result, then cleanup**.

Consider a class under test and its test:

```java
public class Calculator {
    public int evaluate(String expression) {
        int sum = 0;
        for (String summand : expression.split("\\+"))
            sum += Integer.valueOf(summand);
        return sum;
    }
}
```

```java
public class CalculatorTest {
    @Test
    void testEvaluate_Valid_ShouldPass() {
        Calculator calculator = new Calculator();      // initialization
        int sum = calculator.evaluate("1+2+3");        // test step, with input "1+2+3"
        assertEquals(6, sum);                          // oracle: expected 6 vs actual
        calculator = null;                             // tear down
    }
}
```

**Tracing the test by hand.**

1. `evaluate("1+2+3")` splits the string on the `+` character (written `"\\+"` because `+` has a special meaning in regular expressions). The pieces are `"1"`, `"2"`, `"3"`.
2. The loop adds each piece, converted to an integer, to `sum`, which starts at 0: $0 + 1 + 2 + 3 = 6$.
3. The method returns 6, the assertion compares expected 6 with actual 6, and the test passes.

Note the naming convention: the test class is named after the class it tests, and the test method name states the scenario and expected outcome.

### 2.8 Fixtures and test setup

A **fixture** is the set of objects, data, and conditions that must exist before a test executes. When several tests need the same starting state, the fixture avoids repeating it in each test.

For example, many tests might need `Student student = new Student("Ali", 95);`. JUnit lets you declare this once:

```java
@BeforeEach
public void setup() {
    student = new Student("Ali", 95);   // runs before every test
}

@AfterEach
public void cleanup() {
    student = null;                      // runs after every test
}
```

| Annotation | When it runs |
|---|---|
| `@BeforeEach` | Before every test |
| `@AfterEach` | After every test |
| `@BeforeAll` | Once, before all tests (global setup) |
| `@AfterAll` | Once, after all tests (global teardown) |

Fixtures reduce duplicate code, improve readability, create consistent test conditions, and simplify maintenance. Setup and teardown together make sure every test starts from a clean and predictable environment, so one test cannot silently influence another.

### 2.9 Mocking and test isolation

A unit test aims to test **one unit at a time**. The difficulty is that real units depend on other things: databases, external APIs, components not yet written. If the test used those for real, a failure could come from the dependency rather than the unit, and the test would be slow and unrepeatable.

The remedy is a **mock object**: a simulated object that mimics the behavior of a real component. A mock:

- has the **same interface** as the real component;
- returns **predefined responses** to method calls;
- performs **no real operations** (for example, no actual database query);
- is used when the real component is unfinished or unavailable, or is external or complex.

By replacing dependencies with controlled substitutes, tests become faster, easier to debug, repeatable, independent of external systems, and better isolated.

**Worked example (JUnit with Mockito).** `StudentService` depends on a `StudentRepository`, which in production reads from a database. The test replaces the repository with a mock.

```java
@Test
void studentGradeTest() {
    StudentRepository mockRepo = mock(StudentRepository.class);

    when(mockRepo.getGrade(1001)).thenReturn("A");

    StudentService service = new StudentService(mockRepo);

    String grade = service.getStudentGrade(1001);

    assertEquals("A", grade);
}
```

Reading it step by step:

1. `mock(StudentRepository.class)` creates a stand-in object with the repository's interface.
2. `when(mockRepo.getGrade(1001)).thenReturn("A")` configures it: whenever `getGrade(1001)` is called, answer `"A"`. No database is involved.
3. The mock is handed to `StudentService`, which uses it exactly as it would use the real repository.
4. `service.getStudentGrade(1001)` runs the service's own logic.
5. The assertion confirms the service returned `"A"`.

The test therefore verifies `StudentService` alone. The real repository and database are not used here. They are exercised later, in an integration test that combines `StudentService`, the repository, and the database.

![[Assets/Figures/mocking-student-service.svg]]

### 2.10 Test-Driven Development (TDD)

**Test-Driven Development** is a development approach in which developers write the tests *before* writing the implementation code.

**The problem it addresses.** Writing code first and testing afterwards tends to cause testing to be postponed, test cases to be missed, debugging to be difficult, and confidence to be low when modifying code. TDD makes testing part of development from the very start.

| Traditional development | TDD |
|---|---|
| Code first | Test first |
| Test later | Test early |
| Find defects afterwards | Prevent defects early |
| Quality checked later | Quality built in |

**Relationship to unit testing.** Unit testing is a *technique* for verifying code; TDD is a *development approach* that uses unit tests to guide implementation. Not every project that uses unit tests uses TDD, but every TDD project uses unit tests.

#### The TDD life cycle

```mermaid
flowchart TD
    A["Select one requirement"] --> B["Write a test"]
    B --> C["Run test: confirm expected failure (RED)"]
    C --> D["Write minimal implementation"]
    D --> E{"All tests pass?"}
    E -- "No" --> D
    E -- "Yes" --> F["Refactor: improve design without changing behavior"]
    F --> G["Run all tests again"]
    G --> H{"All tests still pass?"}
    H -- "No" --> I["Fix or undo refactoring"]
    I --> G
    H -- "Yes" --> J["Next requirement"]
    J --> A
```

The slogan is **Red, Green, Refactor, Repeat**.

| Step | Goal | What you do |
|---|---|---|
| Red | Expose missing behavior | Write a failing test and run it. Confirm it fails *for the intended reason*, not because of a typo or setup error |
| Green | Implement the behavior | Write the minimal code that makes the new test and all existing tests pass |
| Refactor | Improve structure | Simplify code or remove duplication, add no new rules, and keep all tests passing |

> [!important]
> Refactoring changes design, not behavior. New behavior always starts a new Red-Green-Refactor cycle.

**Worked example: student grading.** Requirement: marks from 90 to 100 receive grade A.

1. **Red.** Choose the input 95 and expect grade A. Run the test. It fails because the behavior does not exist yet; confirm that this is the reason.
2. **Green.** Implement just enough grading behavior for the test to pass, then run the new and existing tests. All pass.
3. **Refactor.** Simplify or de-duplicate the code without adding grading rules, and re-run all tests to keep them passing.
4. **Next cycle.** Add a test for mark 85 expecting grade B. It fails (Red), so implement that behavior (Green), and refactor again.

Each cycle adds one behavior, backed by a test that already exists, so the test suite grows in step with the code.

---

## 3. Integration Testing

### 3.1 Purpose

**Integration testing** verifies that logically related modules work correctly *as a group*.

It is needed because units that pass individually can still fail when combined, typically due to:

- mismatched data formats,
- incorrect assumptions one module makes about another,
- poor exception handling across the boundary.

The focus is on the **interfaces and the flow of data between modules**, not on the internal logic of each module (that was the job of unit testing). Its goals are to:

- detect interface defects after integration;
- update tests for new or changed requirements;
- validate database connections and data flow;
- ensure proper exception handling across modules.

### 3.2 A simple example

Three modules form a flow: Login Page, Mailbox, Delete Mail. Each test case targets an *interface between two modules*.

| ID | Objective | Description | Expected result |
|---|---|---|---|
| 1 | Check the interface between Login and Mailbox | Enter login credentials and click Login | Redirect to Mailbox |
| 2 | Check the interface between Mailbox and Delete Mail | Delete an email | Email appears in the Trash folder |

### 3.3 Worked example: why unit tests are not enough

Consider a shipping system built from nine modules.

```mermaid
flowchart TD
    M1["M-1 Shipping"] --> M2["M-2 Shipping Cost Calculator"]
    M1 --> M3["M-3"]
    M1 --> M4["M-4"]
    M2 --> M5["M-5 Logistics API"]
    M2 --> M6["M-6 Warehouse API"]
    M3 --> M7["M-7"]
    M3 --> M8["M-8"]
    M4 --> M8
    M4 --> M9["M-9"]
```

The Shipping Cost Calculator (M-2) coordinates the two API modules:

```text
function get_shipping_cost(items, provider, user) {
    warehouse = get_nearest_warehouse(items, user.country, user.zip);   // M-6
    weight    = get_weight(items);
    return get_provider_cost(provider, weight,
                             warehouse.country, warehouse.zip,
                             user.country, user.zip);                    // M-5
}
```

The two API modules expose these interfaces:

- M-5: `get_provider_cost(provider, weight, from_country, from_zip, to_country, to_zip)`
- M-6: `get_nearest_warehouse(items, to_country, to_zip)`

Suppose M-5 and M-6 each **passed their unit tests but failed integration tests**. The integration tests for M-5 and M-6 must be written to mimic the behavior of M-2, the module that calls them. The defects found were:

| Defect | Explanation |
|---|---|
| Country code mismatch | One side used 2-character codes, the other 3-character codes |
| Weight unit mismatch | Kilograms on one side, grams on the other |
| Items list cleared unexpectedly | The list of items was emptied as a side effect of the weight calculation |

Every one of these is an *interface-level* defect. Each module was correct according to its own assumptions, so its unit tests passed; the fault only appears when data crosses the boundary.

> [!important]
> Integration testing catches interface-level defects that unit tests cannot.

### 3.4 Integration strategies

There are four main approaches. They differ in the *order* in which modules are combined, and that order determines which stand-ins you must build.

> [!tip] Stubs versus drivers
> A **stub** stands in for a *lower-level* module that the module under test calls. A **driver** stands in for an *upper-level* module that calls the module under test. Top-down needs stubs; bottom-up needs drivers.

#### Big Bang

All modules are integrated at once and tested as a whole. If any module is incomplete, integration cannot proceed. In the shipping example, only M-1's test cases would be written, since M-1 is the entry point to everything.

| Advantages | Disadvantages |
|---|---|
| Convenient for small systems | Hard to localize faults |
| | Some interfaces may be missed |
| | Limited time for testing once all modules are ready |
| | Critical and UI modules may lack priority |

#### Top-Down

Testing starts at the top-level module and moves downward. Missing lower-level modules are replaced by **stubs**. Using a generic hierarchy: Module 1 first, then Modules 2 and 3, then the remaining modules.

| Advantages | Disadvantages |
|---|---|
| Easier fault localization | Needs many stubs |
| An early prototype is possible | Lower-level modules are tested inadequately |
| Critical modules are tested first | |

#### Bottom-Up

Testing starts with the lowest-level modules and combines them progressively until the top-level modules are integrated. Upper modules that do not yet exist are replaced by **drivers**. In the same generic hierarchy: Modules 4 to 6 first, then Modules 2 and 3, then Module 1.

| Advantages | Disadvantages |
|---|---|
| Fault localization is easier | No early prototype |
| Concurrent development saves time | Critical modules are tested last |

#### Sandwich (Hybrid)

A combination of top-down and bottom-up: the two directions are used together and meet in the middle. In the generic hierarchy, the middle modules (2 and 3) are tested first, followed by the remaining modules. Because both directions are active, both stubs and drivers are needed.

| Advantages | Disadvantages |
|---|---|
| A good compromise for large projects | Difficult to design and write |

### 3.5 Comparing the strategies

| Strategy | Description | Advantages | Disadvantages | Example | Best use case |
|---|---|---|---|---|---|
| Big Bang | All modules integrated at once and tested as a whole | Simple to implement; useful when all modules are ready | Difficult to isolate bugs; late bug detection | E-commerce platform with cart, payment, and user profile modules | Small systems with tightly coupled modules |
| Top-Down | Starts from top-level modules and moves downward using stubs | Early detection of major design flaws; not all modules need to be ready | Requires stubs; lower-level modules tested late | Banking app with UI and transaction flow tested against stubbed backend services | Systems with a well-defined control hierarchy |
| Bottom-Up | Starts from lower-level modules and moves upward using drivers | Easier to test utility modules; no stubs needed | Requires drivers; top-level logic tested late | Compiler whose lexical and syntax analyzers are tested before the parser is integrated | Systems with strong foundational components |
| Sandwich (Hybrid) | Combines top-down and bottom-up | Balanced testing; parallel development possible | Complex to manage; requires both stubs and drivers | Healthcare system where patient data and scheduling modules are tested in parallel | Large systems with both control and utility modules |

---

## 4. System Testing

**System testing** evaluates the end-to-end specification and validates the *fully integrated* software product. Where integration testing asks "do these pieces fit together?", system testing asks "does the finished product behave correctly as a whole?"

It is needed because it:

- tests how components interact with each other and with the whole system;
- verifies every input and output for the desired results;
- focuses on user experience and overall functionality;
- is **black-box testing**: the system is tested from the outside, without looking at the source code.

The approach is to build detailed test cases and test suites that exercise each aspect of the application.

**Why it is necessary: an example.** Imagine an online shop with Login, Catalog, Cart, Billing, and Shipping modules. All modules pass both unit and integration tests. System testing nevertheless reports:

| Bug found | Nature of the problem |
|---|---|
| Sponsored products missing from search results | A feature requirement not met across the catalog and search behavior |
| Shopping cart cleared every time the user logs in | Wrong behavior across two modules (Login and Cart) during a real workflow |
| Discounts not applied in billing | Business calculation wrong in the complete purchase flow |
| Shipping charges based on the primary address instead of the delivery address | Wrong data used when the workflow runs end to end |
| Application fails in mobile landscape mode | Environment and usage-condition failure |

> [!important]
> Even when components work individually, they may fail from an end-user perspective. System testing is where that perspective is finally tested.

---

## 5. Acceptance Testing

### 5.1 Definition and purpose

**Acceptance testing** checks whether the software meets the business requirements and is ready for delivery to end users.

- It is the **final step of testing** before release to end users.
- It is **black-box** testing performed against **acceptance criteria**.

It verifies that:

- functional requirements are satisfied;
- business rules are correctly implemented;
- user expectations are met;
- the system is ready for deployment.

The difference from system testing is the question being asked. System testing checks the product against its specification; acceptance testing checks whether the product is the *right* product for the business and its users.

### 5.2 Phases of acceptance testing

Software typically moves through these stages on its way to the public:

```mermaid
flowchart LR
    A["Pre-Alpha"] --> B["Alpha"] --> C["Beta"] --> D["Release Candidate"] --> E["Release"]
```

| Phase | Description |
|---|---|
| Pre-Alpha | The software is a prototype. The UI is complete, some features are still in development, and it is not yet published |
| Alpha | The software is nearing completion and undergoes internal testing for bugs |
| Beta | Stable software is released to a limited user base to gather feedback and make improvements |
| Release Candidate (RC) | Feedback from beta testing leads to minor functional tweaks and bug fixes |
| Release | Everything works and the software is released to the public |

### 5.3 Types of acceptance testing

These are different forms of validation before release:

| Type | Who | Focus | Example |
|---|---|---|---|
| Alpha testing | Internal evaluators | Controlled pre-release evaluation | University IT staff evaluate the student portal |
| Beta testing | Selected external users | Real-world usage and feedback | Selected students try the portal in their normal environment |
| User Acceptance Testing (UAT) | Business representatives and users | Agreed business acceptance criteria | The registrar validates enrollment rules and grading policies |

> [!important]
> Acceptance testing ensures that software is not only technically correct but also valuable and acceptable to its intended users.

---

## 6. AI Across the Testing Levels

AI tools can support testing at every level, mostly by generating material that a tester would otherwise write by hand.

| Testing level | How AI can help |
|---|---|
| Unit | Generate test cases, assertions, mocks, and test data |
| Integration | Create API test scenarios and identify interaction paths |
| System | Generate end-to-end workflows and test suites |
| Acceptance | Generate acceptance criteria and requirement-based test cases |

**Common AI applications in testing:**

- test case generation
- test data creation
- automated test scripts
- code review support
- defect prediction
- test maintenance
- requirement analysis

**Popular tools mentioned:** Microsoft Copilot, GitHub Copilot, ChatGPT, Testim, Mabl, Functionize.

> [!warning]
> AI can assist testing, but it cannot replace human judgment. People remain responsible for validating requirements, evaluating business needs, interpreting test results, and making quality decisions.

---

## 7. Putting the Levels Together

### 7.1 One comparison table

| | Unit | Integration | System | Acceptance |
|---|---|---|---|---|
| What is tested | Functions and classes | Component interactions | The complete application | Business needs |
| Typical defects | Logic errors, incorrect calculations | Interface and communication failures | Workflow and configuration issues | Business-rule and requirement mismatches |
| Speed | Fastest | Medium | Slower | Slowest |
| Cost | Lowest | Medium | Higher | Highest |
| Feedback | Immediate | Minutes | Delayed | Latest |
| Who typically performs it | Developers, during coding | Testers and developers working on combined modules | Testers, treating the product as a black box | Business representatives and users |
| Illustrative example | `calculateGrade(95)` returns `A` | `StudentService` + Repository + Database | Complete course registration workflow | Registrar validates enrollment and grading policies |

### 7.2 How the levels pair with development stages (V-Model)

In the V-Model, each development stage on the way down has a matching test level on the way up. Unit testing is the first level of testing, and acceptance testing is the last.

| Development stage | Matching test level |
|---|---|
| Requirement gathering | Acceptance testing |
| System analysis | System testing |
| Software design | Integration testing |
| Module design | Unit testing |
| Coding | The base of the V, where testing begins |

![[Assets/Figures/v-model.svg]]

### 7.3 Key takeaways

- Functional testing is a **type**; unit, integration, system, and acceptance are **levels**, and functional validation happens at all of them.
- Build many fast unit tests, fewer integration tests, and a small number of end-to-end workflows (the testing pyramid).
- Unit tests rely on **assertions**, the **AAA** structure, **fixtures** for repeatable setup, and **mocks** for isolation.
- **TDD** writes the test first and loops through Red, Green, Refactor.
- Integration testing targets **interface defects** that unit tests cannot see; choose among Big Bang, Top-Down, Bottom-Up, and Sandwich based on system size, structure, and which modules are ready.
- System testing validates the whole product from the outside; acceptance testing validates that it meets business needs and is ready for release.
- AI accelerates test creation at every level, while humans retain responsibility for judgment and quality decisions.