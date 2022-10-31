## [BleuMintCoin_Installation-V1.0.docx]
_Download & Connect - winscp s/w_
_commands - puTTY terminal fire 	////   _


### Step by Step Guide to Build your coin(Commends)
_**sudo apt install git**_

**Step 1: Install the prerequisite**

**_sudo apt-get update_** 
 
![image](https://user-images.githubusercontent.com/65886153/198962276-0459c01a-9c4a-4591-8204-aa9c529fbf33.png)



_**sudo apt-get install build-essential**_

**_sudo apt-get install build-essential libssl-dev_**

![image](https://user-images.githubusercontent.com/65886153/198961845-85d21ede-130d-4426-a604-80238e33bba3.png)
---------------------------------------
![image](https://user-images.githubusercontent.com/65886153/198961884-6f032737-b7db-4778-ab8f-c489312dfe4d.png)

 
***

_**sudo apt-get install autoconf libtool pkg-config libboost-all-dev libssl-dev libprotobuf-dev protobuf-compiler libevent-dev libqt4-dev libcanberra-gtk-module libdb++-dev**_
---------------
![image](https://user-images.githubusercontent.com/65886153/198963030-e8b3c818-1790-4b2c-b88c-db9c704a3886.png)
-------------
![image](https://user-images.githubusercontent.com/65886153/198963058-921c1a45-b1c4-41ad-b984-52dbc0d66f9c.png)



 
 
**Step 2: Install BerkeleyDB using the below commands (If not already Installed)**

_**wget http://download.oracle.com/berkeley-db/db-4.8.30.NC.tar.gzcd**_

_**wget http://download.oracle.com/berkeley-db/db-4.8.30.NC.tar.gz**_

---------------
![image](https://user-images.githubusercontent.com/65886153/198963601-aef7dc50-8682-4294-a3a3-1e5087b00428.png)
 
_**tar -xvf db-4.8.30.NC.tar.gz**_

![image](https://user-images.githubusercontent.com/65886153/198963672-9e77534d-9737-4aa8-a236-24d4ce32f569.png)

_**cd db-4.8.30.NC/build_unix**_

![image](https://user-images.githubusercontent.com/65886153/198964050-4b8c2e63-97a5-4f76-878c-296b4bbc4b57.png)

_**mkdir -p build**_

![image](https://user-images.githubusercontent.com/65886153/198964298-4b45bf70-b78c-4a6a-a2f0-8ae41c1b9fd0.png)

_**BDB_PREFIX=$(pwd)/build**_

![image](https://user-images.githubusercontent.com/65886153/198964341-cb3b6345-69c8-47fd-b9e3-36fca46144d0.png)


_**cd../dist/configure --disable-shared --enable-cxx --with-pic --prefix=$BDB_PREFIX**_

![image](https://user-images.githubusercontent.com/65886153/198964411-6983e3fc-d0ea-458f-8a94-e1017fd7dbce.png)


_**cd**_
 
_**Step 3: Build the Coin**_

_**cd /home/ubuntu/bleumintcoin/**_

_**./autogen.sh**_

**cd ~**

_**If permission denied – run >>  sudo chmod –R 775 /home/ubuntu/bleumintcoin/**_

![image](https://user-images.githubusercontent.com/65886153/198965323-947218c7-d471-4bbc-8826-3b8addaff01b.png)


_**apt install automake libtool**_

![image](https://user-images.githubusercontent.com/65886153/198965687-97aebfa3-94b6-4b3f-ade3-d46c7b8763d5.png)



_**cd /home/ubuntu/bleumintcoin/**_

_**./autogen.sh**_

![image](https://user-images.githubusercontent.com/65886153/198965821-8d464d72-fbeb-498d-a7b7-354ac3f88d93.png)


 

_**./configure CPPFLAGS="-I${BDB_PREFIX}/include/ -O2" LDFLAGS="-L${BDB_PREFIX}/lib/"**_

![image](https://user-images.githubusercontent.com/65886153/198965966-773c88ff-5ab3-493b-a151-d991b621448b.png)

_**./autogen.sh && ./configure --with-incompatible-bdb && make**_

_**make**_

_**cd /home/ubuntu/bleumintcoin/**_

_**cd src**_

_**./bleumintcoind**_

_**cd src/bleumintcoind**_

**_root/Nicky@2022_**

**_root@SERVERONE16GB4CPU:~#_**

**_/home/ubuntu/bleumintcoin/_**

**_sudo chmod –R 775 /home/ubuntu/bleumintcoin/_**

**_1 000 000 0_**

**_1 000 000 000_**

![image](https://user-images.githubusercontent.com/65886153/198966528-b1d0c415-ecdf-462e-a4f8-93fe99e3f7fe.png)


_Last login: Thu Jan 27 06:15:47 2022_
_root@SERVERONE16GB4CPU:~#_
_/home/ubuntu/bleumintcoin_

![image](https://user-images.githubusercontent.com/65886153/198966642-1d6194f6-c2b9-410d-a873-05b6449e9e9f.png)


![image](https://user-images.githubusercontent.com/65886153/198966670-f2b6be86-066b-4d08-bfbc-ffc7e28d2cb6.png)
