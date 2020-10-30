## 1: Change Background/Theme for better readability

* Go to Terminal > Preferences
* Select the new Profile under Profiles sidebar section
* Click Default button at the left bottom

![](https://i.imgur.com/BO1l65F.png)

## 2: Edit path for easier navigation

### Mac OS before Catalina
* Open up terminal and type nano .bash_profile
* Copy and paste simply type the below words:

```
PS1="\u\w$ "
alias = "ls -lahG"`
export PATH="/usr/local/bin:/usr/local/sbin:/usr/local/mysql/bin:$PATH"
```
* CTRL + X, Y, then return to save.

### Mac OS after Catalina
* Open terminal > Terminal menu > Preferences
* Select Homebrew profile
* Set the "Shells open with: " to "/bin/zsh"
![](https://i.imgur.com/d5NfK46.png)

* Open up terminal and type vim ~/.zshrc
* Copy and paste simply type the below words:

```
PS1="%n%~ "
```

or

```
PS1="%n$ "
``` 

for more refer: [https://superuser.com/questions/1108413/zsh-prompt-with-current-working-directory](https://superuser.com/questions/1108413/zsh-prompt-with-current-working-directory)

* Esc then wq! to save