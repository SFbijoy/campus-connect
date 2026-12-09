# Campus Connect API

Django REST Framework backend for Campus Connect. The [Android client](https://github.com/SFbijoy/campus-connect-android) lives in a separate repository.

## API reference

See the [API documentation](campus_connect_api_docs.md) for endpoints, request examples, and JWT authentication.

## Code layout

- `classroom/` contains classroom features, notices, and schedules.
- `users/` contains user and authentication code.
- `shared/` contains shared application code.
- `core/` contains Django configuration.

Python dependencies are listed in [`requirements.txt`](requirements.txt). This repository is a fork of [abutalha-0/campus-connect](https://github.com/abutalha-0/campus-connect).
