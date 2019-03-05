To use this package, you will need only 2 minutes.

Install the package:

```shell
$ pip install masonite-api-pagination
```

Now import it on your `Masonite` resource file.

```python
from api.serializers import JSONSerializer
from masonite_api_pagination.resources.PaginatedResource import PaginatedResource

from app.models.tdd.Client import Client


class ClientResource(PaginatedResource, JSONSerializer):
    model = Client
```

And that's it! You are up and running.