You can filter by model `column` using query strings in many different ways.

### Supported filters operands

`gt`, `gte`, `lt`, `lte`, `not`, `contains`, `not_contains`, `starts_with`, `not_starts_with`, `ends_with`, `not_ends_with`

On version `>0.2.0` we added more filters:
`in`, `not_in`, `between`, `not_between`

You must add to the url querystrings that will be `field__filter`.

### Samples:
```
/api/user?id__gt=10  # greater then
/api/user?id__gte=10 # greater then or equal
/api/user?id__lt=10  # less then
/api/user?id__lte=10 # less then or equal
/api/user?id=10      # equal to
/api/user?id__not=10 # not equal to
```