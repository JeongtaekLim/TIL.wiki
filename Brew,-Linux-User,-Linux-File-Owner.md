### Contents
- Brew - MySQL
- MySQL
- Create User - Linux
- File Owner Change - Linux

### Brew - MySQL
- To see all status using brew
```
$ brew services list
```
- To start some process(eq. mysql)
```
$ brew services start mysql
```
- To stop some process
```
$ brew services stop mysql
```
- To restart some process
```
$ brew services restart mysql
```

### MySQL
- To login mysql server with console
```
$ mysql -u root -p
```

### Create User - Linux
1. Make user
```
# useradd jtlim
```
2. Set user's password
```
# passwd jtlim
```
3. Set user's home directory
```
# mkhomedir_helper username
```
4. If you want to add this user into root group,
```
# usermod -aG sudo username
```
5. If you have no username information in shell,
```
# getent passwd username
# chsh -s /bin/bash
# sudo chsh -s /bin/bash username
```

### File Owner Change - Linux
If you want to change file owner,
```
# chown username filename
```






