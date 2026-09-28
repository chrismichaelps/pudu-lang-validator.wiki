<p align="center">
  <img src="https://raw.githubusercontent.com/chrismichaelps/pudu-lang/dev/public/pudu-lang-short.png" alt="Pudu" width="120">
</p>

# Conditions And Sets

Not every rule runs on every input. `Rule.when` and `Rule.unless` guard a whole rule on the record. `Rule.inRuleSet` files a rule under a name, and the caller chooses which names run: `Validator.onlyRuleSets` runs exactly those sets, `Validator.allRuleSets` runs everything, and the default run skips named rules. `Validator.withPreValidation` decides before any rule runs and can return an early result:

```pudu
module Ex05Sets

import Std.Io as Io
import PuduLangValidator.Result as Validation
import PuduLangValidator.Rule as Rule
import PuduLangValidator.Rules.Number as NumberRule
import PuduLangValidator.Rules.Text as TextRule
import PuduLangValidator.Validator as Validator

type Customer = { name: Str, age: Int }

fn baseValidator() -> Validator.Validator[Customer] {
  let name = Rule.build(TextRule.notEmpty(Rule.ruleFor("name", |customer: Customer| customer.name)))
  let age = Rule.build(Rule.inRuleSet(NumberRule.greaterThanOrEqualTo(
    Rule.ruleFor("age", |customer: Customer| customer.age), 18), "strict"))
  Validator.add(Validator.add(Validator.create(), name), age)
}

fn guardedValidator() -> Validator.Validator[Customer] {
  let name = Rule.build(Rule.when(TextRule.notEmpty(Rule.ruleFor("name", |customer: Customer| customer.name)),
    fn(customer: Customer) -> Bool { customer.age >= 18 }))
  Validator.add(Validator.create(), name)
}

fn preValidator() -> Validator.Validator[Customer] {
  Validator.withPreValidation(Validator.create(),
    fn(customer: Customer) -> Option[Array[Validation.Failure]] {
      if customer.name == "Blocked" { Some([Validation.Failure{
          propertyName: "", errorMessage: "Blocked.", errorCode: "Blocked",
          severity: Validation.Error, customState: "" }]) } else { None }
    })
}

export fn main() -> Int {
  let validator = baseValidator()
  let kid = Customer{name: "Bo", age: 3}
  let loose = Validator.validate(&validator, kid)
  let strict = Validator.validateWith(&validator, kid, Validator.onlyRuleSets(["strict"]))
  let teen = Validator.validate(&guardedValidator(), Customer{name: "", age: 3})
  let blocked = Validator.validate(&preValidator(), Customer{name: "Blocked", age: 30})
  let line = "loose=" + show(loose.isValid) + " strict=" + show(strict.errors.length())
    + " teen=" + show(teen.isValid) + " blocked=" + show(blocked.errors[0].errorCode)
  match Io.writeLine(line) {
    case Ok(_) => if loose.isValid && strict.errors.length() == 1 && teen.isValid && blocked.errors[0].errorCode == "Blocked" { 0 } else { 2 }
    case Err(_) => 1
  }
}
```

Output:

```
loose=true strict=1 teen=true blocked="Blocked"
```

The default run passes the three-year-old because the age rule sits in the `strict` set. The guarded name rule only runs for adults. The prevalidation answer arrives without running any rule at all. `Rule.stopOnFirst` and `Validator.stopOnFirst` give the same early-exit shape inside one rule chain and across a whole validator.

## Related

- [Rules And Validators](Rules-And-Validators)
- [Messages And Metadata](Messages-And-Metadata)
- [Async Validation](Async-Validation)
