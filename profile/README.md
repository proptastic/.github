<img src="pom.webp" alt="Pom, proptastic's pomegranate mascot, smiling" width="130" align="right">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="headline-dark.png">
  <img src="headline-light.png" alt="It worked on three examples. Then it broke on []." width="460">
</picture>

**Say what must hold for every input, and proptastic finds the input where it doesn't.** A test you
write by hand checks the inputs you thought of, and bugs live in the ones you didn't.

proptastic is property-based testing, with model-based testing, coverage-guided fuzzing and
concurrency testing built on the same idea and the same words. You write a property inside a plain
test. proptastic tries many inputs against it, shrinks a failure to the smallest input that still
fails, and gives you the line that pins it as an example. The same property can follow a model
through a sequence of steps, whether the model is code, TLA+ or Lean. It can be steered by coverage
toward inputs that reach new code, or run across threads to find races and deadlocks. And with
[mutastic](https://github.com/mutastic), it tells you whether your properties actually check
anything.

```java
forAll(lists(integers()))
    .check(xs -> assertThat(Sort.sort(xs)).hasSize(xs.size()));
```

| | Edition | For |
|---|---|---|
| ☕ | [**proptastic**](https://github.com/proptastic/proptastic) | Java and Kotlin, and the contract every edition keeps |
| 🦀 | [**proptastic-rs**](https://github.com/proptastic/proptastic-rs) | the `proptastic` command line, and the Rust edition to come |

**[Documentation](https://docs.proptastic.io/)** ·
[Quickstart](https://docs.proptastic.io/getting-started/quickstart/) ·
[Patterns](https://docs.proptastic.io/patterns/)
