<p align="center">
  <img src="https://raw.githubusercontent.com/chrismichaelps/pudu-lang/dev/public/pudu-lang-short.png" alt="Pudu" width="120">
</p>

# Nested Data

Records nest, and validators nest with them. `Child.setValidator` runs a validator for one nested record. `Child.setOptionalValidator` skips an absent `Option` value. `Child.forEachValidator` runs a validator per array element. Every failure keeps its full path, with collection indices in brackets:

```pudu
module Ex04Nested

import Std.Io as Io
import PuduLangValidator.Rule as Rule
import PuduLangValidator.Rules.Child as ChildRule
import PuduLangValidator.Rules.Text as TextRule
import PuduLangValidator.Validator as Validator

type Address = { street: Str, zip: Str }

type Order = { id: Str, address: Address, items: Array[OrderItem] }

type OrderItem = { sku: Str, quantity: Int }

fn addressValidator() -> Validator.Validator[Address] {
  let street = Rule.build(TextRule.notEmpty(Rule.ruleFor("street", |address: Address| address.street)))
  let zip = Rule.build(TextRule.length(Rule.ruleFor("zip", |address: Address| address.zip), 5, 5))
  Validator.add(Validator.add(Validator.create(), street), zip)
}

fn itemValidator() -> Validator.Validator[OrderItem] {
  let sku = Rule.build(TextRule.notEmpty(Rule.ruleFor("sku", |item: OrderItem| item.sku)))
  let quantity = Rule.build(Rule.must(Rule.ruleFor("quantity", |item: OrderItem| item.quantity),
    |quantity: Int| quantity > 0))
  Validator.add(Validator.add(Validator.create(), sku), quantity)
}

fn orderValidator() -> Validator.Validator[Order] {
  let id = Rule.build(TextRule.notEmpty(Rule.ruleFor("id", |order: Order| order.id)))
  let address = ChildRule.setValidator("address", |order: Order| order.address, addressValidator())
  let items = ChildRule.forEachValidator("items", |order: Order| order.items, itemValidator())
  Validator.add(Validator.add(Validator.add(Validator.create(), id), address), items)
}

export fn main() -> Int {
  let validator = orderValidator()
  let bad = Order{id: "o1", address: Address{street: "", zip: "12345"},
    items: [OrderItem{sku: "a", quantity: 0}, OrderItem{sku: "b", quantity: 2}]}
  let outcome = Validator.validate(&validator, bad)
  let first = if outcome.errors.isEmpty() { "none" } else { outcome.errors[0].propertyName }
  let line = "failures=" + show(outcome.errors.length()) + " first=" + first
  match Io.writeLine(line) {
    case Ok(_) => if outcome.errors.length() == 2 && first == "address.street" { 0 } else { 2 }
    case Err(_) => 1
  }
}
```

Output:

```
failures=2 first=address.street
```

The empty street fails as `address.street`; the zero quantity fails as `items[0].quantity`. Validation can also run over a subset of properties: `Validator.includeProperties(Validator.defaults(), ["items[].sku"])` selects `sku` from every order item while failures still name their original indices.

`Case.forCase` dispatches on one variant of an `Option` value with its own validator, which is how a record with alternative shapes stays typed.

## Related

- [Built In Checks](Built-In-Checks)
- [Conditions And Sets](Conditions-And-Sets)
