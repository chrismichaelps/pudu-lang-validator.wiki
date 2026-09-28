<p align="center">
  <img src="https://raw.githubusercontent.com/chrismichaelps/pudu-lang/dev/public/pudu-lang-short.png" alt="Pudu" width="120">
</p>

# Rules And Validators

Three functions build most validators. `Rule.ruleFor` names a property and selects it. `Rule.must` adds a predicate over the selected value. `Rule.build` freezes the rule so a validator can hold it:

```pudu
module Ex02Rules

import Std.Io as Io
import PuduLangValidator.Rule as Rule
import PuduLangValidator.Validator as Validator

type Customer = { name: Str, age: Int }

fn startsUpper(value: Str) -> Bool {
  if value.isEmpty() {
    false
  } else {
    let first = value.chars()[0]
    first >= 'A' && first <= 'Z'
  }
}

fn customerValidator() -> Validator.Validator[Customer] {
  let name = Rule.build(Rule.withMessage(
    Rule.must(Rule.ruleFor("name", |customer: Customer| customer.name), startsUpper),
    "Name must start with a capital letter."))
  let adult = Rule.build(Rule.mustWith(Rule.ruleFor("age", |customer: Customer| customer.age),
    fn(customer: Customer, age: Int) -> Bool { age >= 18 || customer.name == "Junior" }))
  Validator.add(Validator.add(Validator.create(), name), adult)
}

export fn main() -> Int {
  let validator = customerValidator()
  let bad = Validator.validate(&validator, Customer{name: "ada", age: 16})
  let junior = Validator.validate(&validator, Customer{name: "Junior", age: 16})
  let line = "bad=" + show(bad.errors.length()) + " juniorValid=" + show(junior.isValid)
  match Io.writeLine(line) {
    case Ok(_) => if bad.errors.length() == 2 && junior.isValid { 0 } else { 2 }
    case Err(_) => 1
  }
}
```

Output:

```
bad=2 juniorValid=true
```

Two details matter here. `Rule.mustWith` receives the whole record alongside the selected value, so one property's check can read another. `Rule.withMessage` replaces the default message for the latest check only; anything you do not touch keeps its built-in text and code.

Validators compose. `Validator.include` appends another validator's rules in order, and `Validator.stopOnFirst` stops a validator after the first rule that fails. Rules are immutable values, so one validator can be reused across many inputs safely.

## Related

- [Getting Started](Getting-Started)
- [Built In Checks](Built-In-Checks)
- [Conditions And Sets](Conditions-And-Sets)
