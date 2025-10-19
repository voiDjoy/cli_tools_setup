# Dotenv

for Python

https://github.com/theskumar/python-dotenv


```bash
pip install python-dotenv


```

```py
from dotenv import load_dotenv

load_dotenv()  # reads variables from a .env file and sets them in os.environ
```


example file

```.env

# Development settings
DOMAIN=example.org
ADMIN_EMAIL=admin@${DOMAIN}
ROOT_URL=${DOMAIN}/app

```


Or do not override current env like this


```py
from dotenv import dotenv_values

config = dotenv_values(".env")  # config = {"USER": "foo", "EMAIL": "foo@example.org"}

```


or like this

```py
import os
from dotenv import dotenv_values

config = {
    **dotenv_values(".env.shared"),  # load shared development variables
    **dotenv_values(".env.secret"),  # load sensitive variables
    **os.environ,  # override loaded values with environment variables
}

```
