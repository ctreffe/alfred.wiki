# How do I correctly tell Alfred about the login data for my MongoDB?

> **Note**: You only need to do this, if you want to locally run Alfred experiments that still save data to a web-database. If you are using Alfred with Mortimer, Mortimer handles the database operations for you.

We have three options available:

1. Set your login data as encrypted environment variables (recommended)
1. Set your login data as encrypted strings in the config.conf(recommended if you need more flexibility)
1. Set your login data as raw, unencrypted strings in the config.conf(not recommended)

We'll now take a closer look at these options.

# Set your login data as encrypted environment variables

Environment variables are hidden variables on your computer. Don't fool yourself, because environment variables don't offer full protection against someone getting hold of your password, if you use local experiments. But they make it harder to identify your login data. In order to create some extra obfuscation, we first encrypt the login data using symmetric encryption.

## How to set environment variables

These short (5 min) Youtube - Videos do a good job at explaining:
- [Mac & Linux: Hiding Passwords and Secret Keys in Environment Variables](https://www.youtube.com/watch?v=5iWhQWVXosU&t=2s)
- [Windows: Hiding Passwords and Secret Keys in Environment Variables](https://www.youtube.com/watch?v=IolxqkL7cD8)

After setting an environment variable, you need to restart your code editor(e.g. PyCharm, SublimeText) and the shell / terminal, if you use it. Otherwise, the new environment variable will not be found.

## How to encrypt your login data

We use the python module `cryptography` with its encryption class `Fernet`.

### Generate and save a random key to an environment variable
The code below will generate a random key for you. We use this key to encrypt and decrypt the login data.
```python
from cryptography.fernet import Fernet
key = Fernet.generate_key().decode()
print(key)
```

Now copy the key and save it to an environment variable with the name `ALFRED_SECRET_KEY`.

### Encrypt login data and save to environment variables
The code below will prompt you to enter your login data and return an encrypted version.

```python
from cryptography.fernet import Fernet
import os

key = os.environ.get("ALFRED_SECRET_KEY")
username = str(input("\nUsername: ")).encode()
password = str(input("\nPassword: ")).encode()

f = Fernet(key)
encrypted_username = f.encrypt(username).decode()
encrypted_password = f.encrypt(password).decode()

print("Encrypted Username (please copy): {x}\n".format(x=encrypted_username))
print("Encrypted Password (please copy): {x}\n".format(x=encrypted_password))
```

Now copy both the encrypted username and password and save them to environment variables called `ALFRED_MONGODB_USER` and `ALFRED_MONGODB_PASSWORD`.


### How should your config.conf look?
Here, we show only the part relevant for the access to MongoDB. As you can see, you can leave the fields `user`, `password` and `encrypted_login_data` empty if you use an environment variable.

```ini
[mongo_saving_agent]
use = true
assure_initialization = true
level = 1
host = <address of the server holding your mongodb >
database = <name of the database you want to use >
collection = <name of the collection you want to use >
user =
password =
encrypted_login_data =
```
# Set your login data as encrypted strings in the config.conf

If you think you might need to change your login data sometimes, and changing the environment variable every time seems too tedious in your case, you can take this alternative approach. You still want your login data not to be too obvious, so we use symmetric encryption here aswell.

What does that mean? It's quite straight - forward:

1. You generate a random key and save it in an environment variable
1. Using this random key, you encrypt your password
1. You put the encrypted password into your config.conf
1. If you specified the environment variable correctly, alfred will automatically decrypt your password using the random key from the environment variable

Security - wise, this approach is about as good as the first one. Here, we trade a little greater initial effort for the possibility to easily change login data for individual experiments. Note that you still need to encrypt your new password with the ** exact same key ** for this approach to work.

## Step-by-step

We use the python module `cryptography` with its encryption class `Fernet`.

### Generate and save a key
The code below will generate a random key for you.
```python
from cryptography.fernet import Fernet
key = Fernet.generate_key().decode()
print(key)
```

Now copy the key and save it to an environment variable with the name `ALFRED_SECRET_KEY`:
- [Mac & Linux: Hiding Passwords and Secret Keys in Environment Variables](https://www.youtube.com/watch?v=5iWhQWVXosU&t=2s)
- [Windows: Hiding Passwords and Secret Keys in Environment Variables](https://www.youtube.com/watch?v=IolxqkL7cD8)

After setting an environment variable, you need to restart your Editor(e.g. PyCharm, SublimeText) and the Shell / Terminal, if you use it. Otherwise, the new environment variable will not be found.

### Encrypt your login data

The code below will prompt you to enter your login data and return an encrypted version.

```python
from cryptography.fernet import Fernet
import os

key = os.environ.get("ALFRED_SECRET_KEY")
username = str(input("\nUsername: ")).encode()
password = str(input("\nPassword: ")).encode()

f = Fernet(key)
encrypted_username = f.encrypt(username).decode()
encrypted_password = f.encrypt(password).decode()

print("Encrypted Username (please copy): {}\n".format(x=encrypted_username))
print("Encrypted Password (please copy): {}\n".format(x=encrypted_password))
```

### Set your config.conf

In your config.conf, you simply paste the encrypted password and set `encrypted_login_data = true`:


```ini
[mongo_saving_agent]
use = true
assure_initialization = true
level = 1
host = <address of the server holding your mongodb >
database = <name of the database you want to use >
collection = <name of the collection you want to use >
user = <encrypted username >
password = <encrypted password >
encrypted_login_data = true
```

# Set your login data as raw, unencrypted strings in the config.conf

> **WARNING**: If you are using this method, any subject who opens the config.conf file belongig to your experiment will be able to gain access to your database login data. This is very unsafe and should only be used for testing purposes.

You can also paste your password directly into the config.conf, although **this is not recommended**, because anyone will be able to get hold of your password simply by opening your config.conf. You also need to be very careful when sharing your code, because you probably don't want your mongoDG password archived on the OSF.

Still, if you want to do it, all you need to do is paste your password into the config.conf and set `encrypted_login_data = false`.

Your config.conf will look like this:

```ini
[mongo_saving_agent]
use = true
assure_initialization = true
level = 1
host = <address of the server holding your mongodb >
database = <name of the database you want to use >
collection = <name of the collection you want to use >
user = <username >
password = <password >
encrypted_login_data = false
```
