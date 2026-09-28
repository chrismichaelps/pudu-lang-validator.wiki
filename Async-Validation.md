<p align="center">
  <img src="https://raw.githubusercontent.com/chrismichaelps/pudu-lang/dev/public/pudu-lang-short.png" alt="Pudu" width="120">
</p>

# Async Validation

Some checks need to wait: a name registry, a remote allow-list. The `Async` module mirrors the sync API behind an explicit await boundary. `Async.mustAsync` takes an async predicate; `Async.mustAsyncWithContext` also receives immutable context data. `Async.fromSync` lifts an ordinary rule. Nothing async runs until `Async.validateAsync` is awaited:

```pudu
module Ex07Async

import Std.Io as Io
import PuduLangValidator.Async as Async
import PuduLangValidator.Rule as Rule
import PuduLangValidator.Validator as Validator

type Signup = { name: Str, email: Str }

async fn nameFree(_root: Signup, name: Str) -> Bool { name != "taken" }

async fn emailKnown(_root: Signup, email: Str, _data: Rule.ContextData) -> Bool {
  email == "ada@example.com"
}

fn syncEmail() -> Rule.Rule[Signup] {
  Rule.build(Rule.must(Rule.ruleFor("email", |signup: Signup| signup.email),
    |email: Str| email != ""))
}

export async fn main() -> Int {
  let validator = Async.add(Async.add(Async.add(Async.create(),
    Async.mustAsync("name", |signup: Signup| signup.name, nameFree,
      "Name is taken.", "Taken")),
    Async.mustAsyncWithContext("email", |signup: Signup| signup.email, emailKnown,
      "Email is unknown.", "Unknown")),
    Async.fromSync(syncEmail()))
  let bad = Async.validateAsync(&validator, Signup{name: "taken", email: "ghost@example.com"}).await
  let chosen = Async.validateAsyncWith(&validator, Signup{name: "taken", email: "ghost@example.com"},
    Validator.includeProperties(Validator.defaults(), ["name"])).await
  let line = "bad=" + show(bad.errors.length()) + " chosen=" + show(chosen.errors.length())
  match Io.writeLine(line) {
    case Ok(_) => if bad.errors.length() == 2 && chosen.errors.length() == 1 { 0 } else { 2 }
    case Err(_) => 1
  }
}
```

Output:

```
bad=2 chosen=1
```

Async validators keep the sync habits: named rule sets, property selection, child validators (`setValidatorAsync`, `setOptionalValidatorAsync`, `forEachValidatorAsync`), per-element collection checks, `when`/`whenAsync` conditions, severity and state overrides, and a prevalidation hook with sync (`withPreValidation`) and awaited (`withPreValidationAsync`) forms. Failures arrive in declaration order either way, so sync and async results read the same.

## Related

- [Conditions And Sets](Conditions-And-Sets)
- [Nested Data](Nested-Data)
- [Testing Results](Testing-Results)
