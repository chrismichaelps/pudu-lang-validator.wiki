<p align="center">
  <img src="https://raw.githubusercontent.com/chrismichaelps/pudu-lang/dev/public/pudu-lang-short.png" alt="Pudu" width="120">
</p>

# Built In Checks

The `Rules` modules cover the common cases so most validators never need a hand-written predicate:

| Module | Checks |
| --- | --- |
| `Rules.Text` | `notEmpty`, `empty`, `length`, `minimumLength`, `maximumLength`, `emailAddress`, `matches`, `creditCard`, `enumName` |
| `Rules.Number` | `greaterThan`, `greaterThanOrEqualTo`, `lessThan`, `lessThanOrEqualTo`, `inclusiveBetween`, `exclusiveBetween`, `equal`, `notEqual`, `notEmpty`, `empty`, `isInEnum` |
| `Rules.Decimal` | `precisionScale` |
| `Rules.Presence` | `notNull`, `isNull`, `notEmpty` |
| `Rules.Collection` | `notEmpty`, `empty`, `countBetween`, `forEach`, `forEachWhere`, element chains |
| `Rules.Comparison` | `equal`, `notEqual`, `equalToProperty`, `notEqualToProperty`, `oneOf` |
| `Rules.Ordering` | Bounds, between, and cross-property comparisons |

`Text.matches` compiles its pattern up front and reports a typed error for a bad pattern instead of failing at validation time. Braces interpolate in Pudu string literals, so a quantifier such as `{2}` is written with escaped braces (`\{2\}`); an unescaped brace never reaches the regex engine. `Decimal.precisionScale` counts exact decimal digits: with precision 4 and scale 2, at most two digits may stand before the point, whether or not the value uses both fractional places.

```pudu
module Ex03Checks

import Std.Io as Io
import PuduLangValidator.Rule as Rule
import PuduLangValidator.Rules.Collection as CollectionRule
import PuduLangValidator.Rules.Comparison as ComparisonRule
import PuduLangValidator.Rules.Decimal as DecimalRule
import PuduLangValidator.Rules.Number as NumberRule
import PuduLangValidator.Rules.Ordering as OrderingRule
import PuduLangValidator.Rules.Presence as PresenceRule
import PuduLangValidator.Rules.Text as TextRule
import PuduLangValidator.Validator as Validator

type Signup = {
  name: Str, email: Str, password: Str, confirm: Str,
  age: Int, price: Decimal, nickname: Option[Str],
  low: Int, high: Int, tags: Array[Str]
}

fn signupValidator() -> Validator.Validator[Signup] {
  let v0 = Validator.create()
  let v1 = Validator.add(v0, Rule.build(TextRule.minimumLength(Rule.ruleFor("name", |s: Signup| s.name), 2)))
  let v2 = Validator.add(v1, Rule.build(TextRule.emailAddress(Rule.ruleFor("email", |s: Signup| s.email))))
  let v3 = Validator.add(v2, Rule.build(NumberRule.inclusiveBetween(Rule.ruleFor("age", |s: Signup| s.age), 18, 120)))
  let v4 = Validator.add(v3, Rule.build(DecimalRule.precisionScale(Rule.ruleFor("price", |s: Signup| s.price), 6, 2, false)))
  let v5 = Validator.add(v4, Rule.build(PresenceRule.notNull(Rule.ruleFor("nickname", |s: Signup| s.nickname))))
  let v6 = Validator.add(v5, Rule.build(ComparisonRule.equalToProperty(
    Rule.ruleFor("confirm", |s: Signup| s.confirm), "password", |s: Signup| s.password)))
  let v7 = Validator.add(v6, Rule.build(OrderingRule.greaterThanProperty(
    Rule.ruleFor("high", |s: Signup| s.high), "low", |s: Signup| s.low)))
  let v8 = Validator.add(v7, Rule.build(CollectionRule.countBetween(Rule.ruleFor("tags", |s: Signup| s.tags), 1, 5)))
  v8
}

fn good() -> Signup {
  Signup{name: "Ada", email: "ada@example.com", password: "s3cret!", confirm: "s3cret!",
    age: 30, price: 19.99d, nickname: Some("ada"), low: 3, high: 9, tags: ["pudu"]}
}

export fn main() -> Int {
  let validator = signupValidator()
  let ok = Validator.validate(&validator, good())
  let bad = Validator.validate(&validator, Signup{..good(), email: "nope", age: 3, confirm: "other"})
  let line = "ok=" + show(ok.isValid) + " bad=" + show(bad.errors.length())
  match Io.writeLine(line) {
    case Ok(_) => if ok.isValid && bad.errors.length() == 3 { 0 } else { 2 }
    case Err(_) => 1
  }
}
```

Output:

```
ok=true bad=3
```

Cross-property checks take the other property's path as well as its selector, so failure messages can name the property they were compared against.

## Related

- [Rules And Validators](Rules-And-Validators)
- [Nested Data](Nested-Data)
- [Messages And Metadata](Messages-And-Metadata)
