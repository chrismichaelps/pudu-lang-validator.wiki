<p align="center">
  <img src="https://raw.githubusercontent.com/chrismichaelps/pudu-lang/dev/public/pudu-lang-short.png" alt="Pudu" width="120">
</p>

# Testing Results

Validators are ordinary values, so tests assert on their results directly. The `Testing` module runs a validator and narrows its failures by path, message, code, severity, and state:

```pudu
module Ex08Testing

import Std.Io as Io
import PuduLangValidator.Rule as Rule
import PuduLangValidator.Rules.Number as NumberRule
import PuduLangValidator.Rules.Text as TextRule
import PuduLangValidator.Testing as Testing
import PuduLangValidator.Validator as Validator

type Customer = { name: Str, age: Int }

fn customerValidator() -> Validator.Validator[Customer] {
  let name = Rule.build(Rule.withCode(Rule.withMessage(
    TextRule.notEmpty(Rule.ruleFor("name", |customer: Customer| customer.name)),
    "Name is required."), "NameRequired"))
  let age = Rule.build(Rule.withCode(
    NumberRule.greaterThanOrEqualTo(Rule.ruleFor("age", |customer: Customer| customer.age), 18), "AgeCheck"))
  Validator.add(Validator.add(Validator.create(), name), age)
}

export fn main() -> Int {
  let validator = customerValidator()
  let result = Testing.testValidate(&validator, Customer{name: "", age: 3})
  let nameFails = Testing.forProperty(&result, "name")
  let coded = Testing.withCode(nameFails, "NameRequired")
  let line = "any=" + show(Testing.hasAny(&coded))
    + " none=" + show(Testing.hasNone(&Testing.withCode(Testing.forProperty(&result, "name"), "Other")))
    + " onlyAge=" + show(Testing.onlyErrorsFor(&result, ["name", "age"]))
  match Io.writeLine(line) {
    case Ok(_) => if Testing.hasAny(&coded)
      && Testing.hasErrorFor(&result, "age")
      && Testing.hasCode(&result, "AgeCheck")
      && Testing.onlyErrorsFor(&result, ["name", "age"]) { 0 } else { 2 }
    case Err(_) => 1
  }
}
```

Output:

```
any=true none=true onlyAge=true
```

`Testing.testValidateWith` runs with explicit options, and `testValidateAsync` covers async validators. Each `withX` filter has a `withoutX` mirror for asserting absence. `hasAny` and `hasNone` ask whether a query matched; `only` asks whether the query caught every failure; `onlyErrorsFor` pins down the exact set of failing paths.

The `Result` module works one level lower: `messages` joins failure text, `forProperty` filters by path, `toDictionary` groups messages by path, and `toResult` turns a result back into a `Result` holding the value or its failures.

## Related

- [Rules And Validators](Rules-And-Validators)
- [Messages And Metadata](Messages-And-Metadata)
- [Http Responses](Http-Responses)
