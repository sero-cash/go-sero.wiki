# Steps for account create and mining

## make ready
refer [Installation Instructions](https://github.com/sero-cash/go-sero/wiki/Building-Sero)

to make your miner environment available simple commands in linux is:
```
mkdir sero
cd sero
git clone https://github.com/sero-cash/go-sero
git clone https://github.com/sero-cash/go-czero-import

```
## compile 
```$xslt
cd go-sero
make gero
```


## run mine.sh
```$xslt
cd build
./mine.sh
```
### steps to do when running mine.sh
1. it will prompt you to accept default datadir where it will store informations of block chain

    just type return to accept the default datadir: **~/.datadir**
2. it will prompt previous process of gero is still running , do you want to stop it 

    just type **yes** to let the script to kill previous running gero
3. if you haven't create account before, then it will prompt you to input passwd to create account

    type your **passwd** to create account    
    retype to make your confirm the **passwd** without random mistake
4. the mine.sh will create account and start mine on sero network

# experienced user

   with time go, experienced user can just use gero command line options to setup account and start mine
## compile 
is the same as above
## start gero
1. in ```go-sero/build/bin``` copy the gero to the directory you like to put
2. ./gero --help to seek your options to run
    then start the main process by following command

    ```./gero --datadir=~/.datadir ......```
    when gero main process is running then start to attach a console to it by following command

    ```./gero --datadir=~/.datadir attach```
 
     you enter into the gero console connected with a living gero if you haven't create account, use following
      
     command to create it 
 
    ```$xslt
    personal.newAccount()
    ```
    please keep the **password** and **account** ,please make a backup for the ~/.datadir/keystore often
    
    then begin to mine
    
    ```$xslt
    miner.setSerobase("*******************") `the account just created
    miner.start()
    ```

3. check money earned by miner
    ```$xslt
    sero.getBalance("*********************") `the account you owned 
    ```