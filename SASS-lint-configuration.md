The SASS linter uses the [defaults](https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md) apart from in the following cases:

# Default application configuration that all configurations inherit from.

```
  BemDepth:
    enabled: true
    max_elements: 1
```

BEM is set to true as it is the preferred CSS code strucutre

```
  BorderZero:
    enabled: true
    convention: 'none'
```

Border convention is none rather than 0

```
  ChainedClasses:
    enabled: true
```

Chained classes disallowed

```
  Comment:
    enabled: false
```

Both types of comments allowed - all comments are stripped out in minification

```
  DeclarationOrder:
    enabled: false
```

No preference to property order declaration

```
  HexLength:
    enabled: false
    style: long # or 'long'
```

Insignificant issue 

```
`  IdSelector:
    enabled: false
```

IDs may sometimes need to be used in the CSS, such as in forms

```
  MergeableSelector:
    enabled: false
    force_nesting: true
```

Turned off as it may be necessary to repeat selectors in certain CSS methodologies

```
  NameFormat:
    enabled: false
    allow_leading_underscore: true
    convention: camel_case # or 'camel_case', or 'snake_case', or a regex pattern
```

Allow liberal naming convention. May clash with JS

```
  PropertySortOrder:
    enabled: false
```

Don't enforce property order. This can be done in postCSS with CSS comber if necessary

```
  PropertyUnits:
    enabled: true
    global: [
      'ch', 'em', 'ex', 'rem',                 # Font-relative lengths
      'cm', 'in', 'mm', 'pc', 'pt', 'px', 'q', # Absolute lengths
      'vh', 'vw', 'vmin', 'vmax',              # Viewport-percentage lengths
      'deg', 'grad', 'rad', 'turn',            # Angle
      'ms', 's',                               # Duration
      'Hz', 'kHz',                             # Frequency
      'dpi', 'dpcm', 'dppx',                   # Resolution
      '%']                                     # Other
    properties: {}
```

Allow all valid CSS units

```
  QualifyingElement:
    enabled: true
    allow_element_with_attribute: true
    allow_element_with_class: false
    allow_element_with_id: false
```

Allow attributes to be used with qualifying element `a[href='http://example.co.uk'] but not classes or IDs

```
  SelectorDepth:
    enabled: true
    max_depth: 4
```

Increased selector depth from 3 to 4

```
  SelectorFormat:
    enabled: false
    convention: hyphenated_BEM # or 'strict_BEM', or 'hyphenated_BEM', or 'snake_case', or 'camel_case', or a regex pattern
```

Switched to not to enforce. There may be JS / View clash issues

```
  Shorthand:
    enabled: false
    allowed_shorthands: [1, 2, 3]
```

Do not enforce. To minor to be worry about

```
  SingleLinePerProperty:
    enabled: true
    allow_single_line_rule_sets: true
```
<br>
___
continue below
___

  SingleLinePerSelector:
    enabled: true

  SpaceAfterComma:
    enabled: true

  SpaceAfterPropertyColon:
    enabled: false
    style: one_space # or 'no_space', or 'at_least_one_space', or 'aligned'

  SpaceAfterPropertyName:
    enabled: true

  SpaceAfterVariableName:
    enabled: true

  SpaceBeforeBrace:
    enabled: true
    style: space # or 'new_line'
    allow_single_line_padding: false

  SpaceBetweenParens:
    enabled: false
    spaces: 0

  StringQuotes:
    enabled: false
    style: single_quotes # or double_quotes

  TrailingSemicolon:
    enabled: true

  TrailingWhitespace:
    enabled: true

  TrailingZero:
    enabled: true

  TransitionAll:
    enabled: true

  UnnecessaryMantissa:
    enabled: true

  UnnecessaryParentReference:
    enabled: true

  UrlFormat:
    enabled: false

  UrlQuotes:
    enabled: true

  VariableForProperty:
    enabled: true
    properties:
      - color
      - font

  VendorPrefix:
    enabled: false
    identifier_list: base
    additional_identifiers: []
    excluded_identifiers: []

  ZeroUnit:
    enabled: true

  Compass::*:
    enabled: false

