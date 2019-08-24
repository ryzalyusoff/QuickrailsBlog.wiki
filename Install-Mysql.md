## 1: Install Mysql using homebrew

```
brew install mysql
```

## 2: Let Mysql launched when you startup computer everytime

```
brew services start mysql
```

## 3: Change mysql root password

```
mysqladmin -u root password
```
Then enter your new password for root user and reenter to confirm it.

## 4: Install Mysql ruby gem
```
gem install mysql2
```

