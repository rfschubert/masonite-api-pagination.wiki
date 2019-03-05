The default query is `self.model.all()` if you want to customize it, you can do with almost no changes to your code.

You will override the default `def index(self)` method and do something like this:

```python
    def index(self):
        return self.paginate(self.model.where('created_at', '<', '2019-01-01'))
```

Currently, the `paginate` method should receive a `Collection`, that is default from `Orator`.

You can do any query that you need, just remember to call `return self.paginate()` with the `query` you want to use.