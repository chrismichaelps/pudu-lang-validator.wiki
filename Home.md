<p align="center">
  <img src="https://raw.githubusercontent.com/chrismichaelps/pudu-lang/dev/public/pudu-lang-short.png" alt="Pudu" width="120">
</p>

# Pudu Validator

pudu-lang-validator is a typed validation package for Pudu, written in Pudu. You describe rules for a record with ordinary Pudu functions, run them against a value, and get back an ordered list of failures. Each failure carries a property path, a message, a code, a severity, and application state.

This wiki documents the 0.1.0 API. Every program in it was checked with `pudu check` and run with `pudu run` against `@chrismichaelps/pudu-lang-validator@0.1.0`. The versioned design notes live in the repository [`wiki/`](https://github.com/chrismichaelps/pudu-lang-validator/tree/main/wiki) directory.

## Reading the book

The chapters follow the order in which you meet the API. New readers should begin with [Getting Started](Getting-Started), then continue through Parts I–III. The [Reference Index](Reference-Index) lists every module on one page.

### Part I — First steps

1. [Getting Started](Getting-Started)
2. [Rules And Validators](Rules-And-Validators)
3. [Built In Checks](Built-In-Checks)

### Part II — Real data

4. [Nested Data](Nested-Data)
5. [Conditions And Sets](Conditions-And-Sets)
6. [Messages And Metadata](Messages-And-Metadata)

### Part III — Boundaries

7. [Async Validation](Async-Validation)
8. [Testing Results](Testing-Results)
9. [Http Responses](Http-Responses)

The [Worked Programs](Worked-Programs) appendix collects the complete modules behind every chapter, ready to run.

## Repository

- [Source](https://github.com/chrismichaelps/pudu-lang-validator)
- [Release 0.1.0](https://github.com/chrismichaelps/pudu-lang-validator/releases/tag/v0.1.0)
- [Pudu language](https://github.com/chrismichaelps/pudu-lang)
