Naming conventions:
- names that follow are 'idiomatic'
- names that don't, but work, are 'non-idiomatic'
- invalid names are 'illegal'

For most identifiers:
- snake_case
- may contain lowercase letters, digits and underscores
- start with a letter
- multiple words should be separated by _
- don't use underscores at the beginning or end until we understand how to use
- only letters and digits from the standard ASCII set

For constants:
- SCREAMING_SNAKE_CASE
- uppercase letters, digits and underscores
- begin with letter
- multiple words separated by _
- don't use underscores at the beginning or end until we understand how to use
- only letters and digits from the standard ASCII set

For classes:
- PascalCase/CamelCase
- uppercase and lowercase letters, digits, no underscores
- begin with uppercase letter
- multiple words capitalized and not separated

Non-idiomatic but still legal:
- Extended ASCII and Unicode
- no punctuation characters, most special characters, hyphens, or whitespace
- can't start with digit
- no reserved words as names
- if the illegal name looks like valid Python, you won't get an error:
    first,last = ['Mary', 'Wonder']

Augmented assignment is when 