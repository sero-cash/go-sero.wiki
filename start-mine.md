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
## compile & package to gz 
```$xslt
cd go-sero/build/package
./package.sh
```
it will generate geropackage.tar.gz for deploy.

## run startup gero
```$xslt
cp or scp geropackage.tar.gz to path where gero can run
tar -xvf geropackage.tar.gz
cd geropackage
```
steps to start gero and mine

1. start gero
```
cd geropackage
./startup-beta.sh(or ./startup-alpha.sh for testing)
``` 

2. attach gero process
```
cd geropackage
./attach.sh
```

3. in gero attach console, create miner account
```
personal.newAccount('YOUR_PASSWORD')
```

record your account address(public key) and keep YOUR_PASSWORD in safe place!!!

4. if you start mining in beta net, please send email to gordon@sero.vip with the 

account addres(public key) you got in step 3. to apply license

5. put license in geropackage/data/keystore/license/BLIC.DATA

if there is no BLIC.DATA there, just create it and put the email's license string into it.

6. in gero attach console , start up mining
```
cd geropackage
./attach.sh
miner.setSeroBase("XXXXXXXXXXX") `the account you just created in step 3
miner.start()
```

7. check money earned by miner
```$xslt
sero.getBalance("*********************") `the account you owned 
```