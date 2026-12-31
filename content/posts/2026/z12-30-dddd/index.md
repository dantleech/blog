--- 
title: Declarative Documentation Driven Development (or DDDD)
categories: [testing,documentation]
date: 2026-12-31
featured: true
draft: false
fediverse: 117881103651447866
toc: true
bundle_image: ./artwork.png
summary: |
    Declarative Documentation Driven Development is an unweidly acronym that I
    made up for the purpose of this blog post exporing testable and reflective
    documentation. Documentation that maintains itself and provides a process
    by which you can write actually useful documentation.
---

Many years ago now I was involved in the Symfony CMF project. It was my
introduction to collaborative open-source development and it became the focus
of my attention even while I was cycling across Europe having left my job in
Paris some months previously.

I poured my soul into the [CMF Routing Auto _component_](https://github.com/symfony-cmf/routing-auto) and bundle. It was a
system that would automatically map entities to routes (for example a `Post`
entity could be mapped to the route `/2026-12-30/the-post-title` or
`/blog/2026/the-post-title`). It was pretty cool and then we had to write the
documentation.

The documentation was _hard_. It was harder than writing the code[^code]. What's more
while we had tests for the code there was no such thing for the documentation.
We had to read over those docs and implement everything in them the way it was
written to determine **if the documentation _worked_**.

And of course with every new version that documentation would be exposed and
would need to be revalidated manually.

This experience stuck with me and is one that has been repeated over and over
again. Why should we need to validate documentation manually?

## BDD

Behavior Driven Development (Gherkin specifically) offered a reverse
solution. The _tests_ would be a form of documentation.

Before starting on a new feature you'd write a scenario in a human(ish) language as follows:

```gherkin
Scenario: Show the weather on a specified date
    Given that the weather on "2026-01-01" at "Ben Nevis" is:
        | temperature | -3.0 |
    When I invoke the Weatherlord command as follows:
    """
    weatherlord -cGB "Ben Nevis" --date=2026-01-01
    """
    Then I should see that the temperature is -3.0
```

The idea is that you develop **from the outside in** starting with a
plain(ish) English description of the feature. You start to implement the
code:

- ...to map the human structure to a method/function.
- _Run the tests (**fail**)_.
- ...to operate **on** the system you're testing **using the API you want to
  exist**.
- _Run the tests (**fail**)_.
- ...to implement the behavior/feature **in** the system.
- _Run the tests (**fail**)_.
- ...fiddle with that shit until it works
- _Run the tests (**pass**)_.

The wonderful thing about this approach is that it gives you a clear
definition of when you're "done" and the feedback loop always tells you _what
to do next_ by way of **error messages**.

```bash
$ my-gherkin-runner run features/weather.feature
Running: Show the weather on a specified date
FAIL
Error in file "weather.php" on line 22
Method "blahBlahDate" does not exist
```

The **side effect** of this approach is that you have, by **necessity**
substantial documentation about the behavior of your application!

But. But. But. In theory this all sounds wonderful. In practice there are
limitations:

- Very few projects _use_ their Gherkin specifications as a source of documentation.
- Which means that they are not published[^published].
- Because they are not published they are frequently not written **to be
  read**.
- Developers are not schooled in the **art** of writing scenarios. It really
  isn't a science. So you can get wildly different styles and standards.
- Frequently the mapping and code associated with them turns
  into a nightmare of spaghetti monsters because "oh, it's just test code".

It's for these reasons that I don't typically reach for Gherkin on every
project and instead opt, by default, to writing acceptance tests with a
JUnit-like runner (e.g. PHPUnit).

## Documentation Instrumentation

Another approach is to write your documentation _as documentation_ to be read
by humans **but** make it testable.

``````markdown
# My Fancy Library

Hey! You find my fancy library.

## Usage

Call `MyFancyParser::parse(...)` to parse a Gherkin step:

```php name:parser-example-1 include:setup.php
<?php 

$parsed = MyFancyParser::parse('Given I have a parameter "bar"');
assert('Given' === $parsed->stepType);
assert(['bar'] === $parsed->parameters);
```
``````

In the above we have a README file with a code block that can _in theory_ be
executed:

```bash
$ my-markdown-tester test README.md
Executing: parser-example-1 ✅
```

{{< callout >}}
Note that most markdown parsers allow additional _directives_ to be specified
after the code block language identifier.  In the above case we can supply
arbitrary information to the "test runner" - in this case the test _name_ and
a script to include before running the example.
{{</ callout >}}

What I like about this approach is that by approaching it from the
end-user documentation side you are forced **to consider the application from the users
point of view** rather than writing abstract specifications that you don't
expect anybody to read.

One problem I have with this approach is that it provides no way to benefit
from the **output** of any of the "tests". Wouldn't it be nice if you could
show the actual terminal output of the command? Or the dumped data structure
of the result of a function call? Wouldn't it be _nice_ to have the
documentation **_maintain itself_**.

{{< callout >}}
I confess that I've never used this approach so can just save you the trouble
of googling and finding [mdspec](https://mdspec.org/).
{{</ callout >}}

## Declarative Documentation

Docbot[^docbot] offers another solution whereby you **declare** the documentation in
code (**Documentation-As-Code** or **DAC**!) and render it to a markdown
file (or whatever format):

```php
<?php

return Article::create('hello_world', 'Hello World', [
    new SectionBlock('Running a shell command', [
        new TextBlock(
            'By default the documentation operates in a clean directory. ' .
            'Create the file `%path%`:',
            context: new CreateFileBlock('hello_world.txt', language: 'text', content: 'Hello World!'),
        ),
        'Now we can execute a shell command and show the contents of that file:',
        new ShellBlock('cat hello_world.txt'),
        'Note that the output from the shell command is shown.',
    ]),
]);
```

This may look horrendous but this but it has some very cool side effects:

- We can create files in a workspace and reference that file name in the
  documentation (no duplication means no _drift_).
- We can execute a shell command, capture its output, and **include it in the
  generated markdown file**.
- We don't care about the markup[^markup].
- It's just code so you can **generate** (or infer) as much content as you want.

The **generated** markdown file:

``````markdown
# docs/hello_world.md
Hello World
===========

Running a shell command
-----------------------

By default the documentation operates in a clean directory. Create the file `hello_world.txt`:
```text
Hello World!
```
Now we can execute a shell command and show the contents of that file:
```shell
$ cat hello_world.txt
Hello World!
```
Note that the output from the shell command is shown.
``````

In the above example we simply created a text file and shelled out to bash to
use `cat` to print it to stdout and we captured it and the output was included
in the artifact (the `docs/hello_world.md`).

## Tutorials

The above approach is especially interesting when writing _tutorials_.
Tutorials need to provide step-by-step instructions to 🫵 you with
_everything_ you need given a set of pre-requisites (e.g. you have a computer,
you have `rustc` installed, etc.).

```php
return new Article('docs/creating_a_controller', depends: 'getting_started', steps: [
    'Create the following file:',
    new CreateFile('src/Controller/HelloController.php', <<<'PHP'
        <?php

        namespace Acme\Controller;

        class MyController {
            #[Route('/hello')]
            public function myAction(): void
            {
                return new Response(200, "<h1>HELLO WORLD</h1>");
            }
        }
        PHP,
    ),
    'When you visit the page you should see the following:',
    new VisitPage('http://localhost/hello', assert: contains('HELLOW WORLD')),
]);
```

Note that:

- This will create a document called `docs/creating_a_controller.md`
- It depends on _another_ article called `getting_started`! Which presumably
  creates an application skeleton and installs required dependencies.
- A **screenshot from the browser** will be captured and included in the generated
  document.

The relationship between articles is defined. It's required **both for the
automation and the end-user**. The automation is doing _exactly what the end
user would do_.

{{< callout >}}
One of the most annoying things about documentation is how quickly it becomes
outdated - especially when developing rapidly. By capturing the artifacts of
the "test runs" we automatically ensure that the documentation reflects the
current state of the application.
{{</ callout >}}

## Discovering Hidden Dependencies

Code examples reluctantly written by developers often lack vital pre-requisites.
For example:

``````php
Create the listener:

```php
class MyListener implements EventListener
{
    public function listen(MyEvent $event): void;
    {
       // ...
    }
}
```

Now list the listeners with the debug command:

```bash
$ console debug:listeners
event             class
-----             -----
event.my_event    MyListener
```
``````

{{< callout >}}
Real developer documentation probably wouldn't include a way to validate what
you did, but we're being generous.
{{</ callout >}}


We could imagine making this executable (somehow):

``````php
<?php return new Article('creating_an_event_listener', depends: 'getting_started', [
    'Create the listener:',
    new CreateFile('src/Listener/MyListener.php', <<<'PHP'
        <?php

        class MyListener implements EventListener
        {
            public function listen(MyEvent $event): void
            {
               // ...
            }
        }
        PHP,
    ),
    'Now you should be able to see your listener when listing the listeners:',
    new ShellBlock('console debug:listeners', assert: contains('MyListener')),
    'Well done! Your listener is listening!',
]);
``````

If we were to do so then we could execute it:

```bash
$ doc-executor execute docs/creating_an_event_listener
Running: creating_an_event_listener
ERROR!
Interface `EventListener` could not be loaded
```

Oops! we forgot to include an import statement. We update our documentation
source and run it again:

```bash
$ doc-executor execute docs/creating_an_event_listener
Running: creating_an_event_listener
ERROR!
Assertion failed: output does not contain "MyListener"
```

**Better** but hmm. Ah! you need to _register_ the listener, we **forgot** that!

``````php
<?php new Article('creating_an_event_listener', depends: 'getting_started', [
    // ...
    'Now you should be able to see your listener when listing the listeners:',
    new ShellBlock('console debug:listeners', assert: exitCode(127)),
    'Oh no! We forgot to register our event listener, let\'s do that:',
    new UpdateFile('config/listeners.php', <<<'PHP'
        <?php

        use Acme\MyEventListener;

        return [
            'event.my_event' => MyEventListener::class,
        ];
        PHP
    ),
    'Now run the command again:',
    new ShellBlock('console debug:listeners', assert: contains('MyListener')),
    'Well done! Your listener is listening!',
]);
``````

{{< callout >}}
Note that above we also _document the failure_! As we can all attest _failure_
is far more frequent than success in software development. Documenting failure
modes can be as important as documenting the happy path.
{{</ callout >}}

When developers are tasked with adding documentation it's often an
after-thought and once done feels _somehow_ incomplete but how exactly?
Declarative Documentation Driven Development is a systematic **process** that
teases out the dependencies whilst also reflecting the current state of the
application and providing end-to-end tests.

## Documentation First

In the age of the LLM people lament that only _now_ are those developers
writing documentation but it's not for the benefit of humans. I think this is
the wrong take. The LLM documentation is _input_ for the LLM - the operating
instructions - we can be (reasonably) sure that the LLM will read them and take
them into account. In the before times **Humans don't read your shitty
documentation if it even existed**.

I contend that the reason people **don't read your documentation** is the reason
that you **don't write it** and they **don't read it** is because it's **shitty**.
It's **shitty** because it's an afterthought[^afterthought].

By putting documentation first we not only ensure that it works but we are
forced to implement the pre-requisites to using the library and to consider
the user experience. **If it's hard to document then maybe it shouldn't be**.

Developers will use documentation if they can trust it[^trust].

## Use Cases and Disclaimer

I've found this testing approach most beneficial for developer-oriented
applications that are driven by a CLI but I see no reason why it couldn't be
used for consumer-facing documentation.

This blog post was not created with DDDD and DDDD is something I made up. Any
working examples work only by chance. It is also far from a comprehensive
list of techniques[^techniques]. [Docbot](https://github.com/dantleech/docbot)
is not intended to be used and usage of Docbot may result in injury. Any LLM
copies of Docbot in the wild are cursed and should be avoided.

---

[^published]: viewable in a _convenient_ form as part of the project's
    documentation and not just a link to github (which many stakeholders won't
    even have access to in a private organisation).
[^markup]: in practice you probably will.
[^docbot]: Docbot is a proof-of-concept. The README is itself an example of
    DDDD.
[^afterthought]: this is more frequently the case with private projects.
    open-source packages tend to be somewhat less shitty in this respect.
[^code]: the concept was also hard - I spent many many hours wondering the streets of Lyon at an
    incredibly slow pace before finding an inspiring solution.
[^techniques]: most Rust libraries have concise and accurate documentation even if it's often not the most approachable. This is because it's trivial and beneficial to add testable usage examples [_as comments in the code_](https://doc.rust-lang.org/rustdoc/write-documentation/documentation-tests.html).
[^trust]: after using this approach the team started using the documentation
    because it genuinely helped them.
