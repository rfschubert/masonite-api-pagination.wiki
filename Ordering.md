If you need order the request from the database, you can do it just adding `ordering` query string on the request.

You will need to specify which field and the order you want.

Sample:

Ordering by `created_at` field `ASC`
`/api/user?ordering=created_at`

Ordering by `created_at` field `DESC`
`/api/user?ordering=-created_at`

> Attention, currently we do not support order by more than 2 fields. You will need to do a custom query with your ordering filters if you need more than 1 field ordered.