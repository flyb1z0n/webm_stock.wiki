## Requirements:
* Node `>=14.15.1`
* Vuecli `@4.4.6`

---
## Node instalation (MacOS)
1. install nvm (Node version manager) usign brew
```
brew install nvm
```
2. after installation read carefuly log and update your shell configuration
e.g. add the following lines to `.zshrc`
```
export NVM_DIR="$HOME/.nvm"
[ -s "/usr/local/opt/nvm/nvm.sh" ] && . "/usr/local/opt/nvm/nvm.sh"  # This loads nvm
```
3. install nodejs using nvm
```
nvm install 14.15.1
```
4. verify successful instalation by
```
node -v
```
output should be 
```
v14.15.1
```
---


// todo finish
## install vue cli
`npm install -g @vue/cli@4.4.6`
---

## Install dependencies
```
node i
```


### Local host re-bind
```
/etc/hosts

127.0.0.1        local.flyb1z0n.com
```




## Project setup
```
npm install
```

### Compiles and hot-reloads for development
```
npm run serve
```

### Compiles and minifies for production
```
npm run build
```

### Customize configuration
See [Configuration Reference](https://cli.vuejs.org/config/).
