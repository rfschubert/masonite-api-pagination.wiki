To configure max rows per page on pagination, you will need to open your model, on this sample, we will customize the `User` model.

You will need to add the `_per_page` configuration to your model

```python
from config.database import Model


class User(Model):
    """User Model."""
    __fillable__ = ['name', 'email', 'password']
    __auth__ = 'email'

    _per_page = 15
```

The `_per_page` configuration is default set at 15 rows and is configured by `Orator`. You just will add the `_per_page` if you want more or less than 15 rows per page.