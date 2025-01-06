# Server Authentication
You can view settings in [configurations](https://github.com/LeandroTheDev/server_auth/wiki/Configurations) section

Available commands:
- register
- login
- changepassword
- forcechangepassword

### Registering
Once you joined on the server you can type the ``register`` command followed by a ``password`` if you dont have any account yet
> /register supersecret123

### Login in
To login you need to have account registered, if you have, just type the ``login`` command followed by the ``password`` you used in the register, if you forget what your password tell any admin to use the ``forcechangepassword`` command to change your password
> /login supersecret123

### Changing password
Changing password is quite simply, you need to be already login in to change the password, type the ``changepassword`` command followed by the new ``password`` you want to change it
> /changepassword supersecret321

### Admin changing password
If a player lost the account password and cannot login in, the admin can use the command ``forcechangepassword`` followed by the ``player name`` or ``player uid`` if using the secure UID authentication and the new ``password`` to force changing the password
> /forcechangepassword playername supersecret321