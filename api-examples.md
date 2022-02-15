The CKAN API is somewhat idiosyncratic:

- It only allows HTTP verbs `GET` and `POST`
- `POST` requests are expected to send their parameters as JSON in the request body
- Authenticated requests must send in the `Authorization: <token>` header, where tokens are generated previously by the user

_NOTE: All examples below use [httpie](https://httpie.io/docs/cli), which is a command-line HTTP client_


##### Updating a dataset's abstract (notes)

```sh
http POST localhost:5000/api/3/action/package_patch id=sample-ds-1 notes="updated abstract" "Authorization:$TOKEN"
```
