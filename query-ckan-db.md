CKAN uses [sqlalchemy v1.3.x](https://docs.sqlalchemy.org/en/13/) to handle database access. We can use the SQLAlchemy ORM to query the CKAN DB. By importing `ckan.model` we get access to most needed objects in order to work with the DB. Examples:

```python
from ckan import model

user_t2 = model.Session.query(model.User).filter_by(name="tester2").first()
```