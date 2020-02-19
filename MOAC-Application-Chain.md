#### MOAC Application Chain

MOAC is a multi-layer public blockchain that supports multiple blockchains for different applications. FileStorm is one of such application chain. It implemented DPOS consensus and built a decentralized storage platform that could be used to store petabytes of data. 

FileStorm has also implemented a PBFT consensus and, together with MOAC, build a PBFT application chain that can be used by other applications. The application chain also includes a data storage feature for the applications to store large volume of data. This is the go-stormchain project. 

Following is a description and installation guide of MOAC PBFT Blockchain, powered by FileStorm.

(The rest of the document will be written in Chinese. English version will come soon.)

***

MOAC区块链旨在提供一种可扩展且有弹性的区块链，通过分层化的结构来支持数字资产交易、数据访问和流程控制。它创建了一个框架并提供了开发的体系结构，采用底层基础设施来快速简便地产生应用区块链。 MOAC底层为基础层，采用POW共识，上层为应用层，可根据需求采用适合的任何共识机制。

go-stormchain项目通过实现PBFT共识，为MOAC打造了一条PBFT应用链。为应用层区块链的架设提供必要的技术和部件，同时加入了FileStorm的区块链存储功能，为私有链的部署、复杂任务的处理和智能合约的应用提供了一个高效，安全，实用的解决方案。

MOAC PBFT应用链首先在MOAC公链上进行注册，抵押MOAC，获取唯一的应用链ID，应用链ID写入MOAC公链，永不篡改。抵押的MOAC也可在MOAC浏览器上公示。通过在公链上注册和抵押通证，一条全新的应用链可以获得被广泛认可的公链的背书，同时，通证抵押也可看成是一种信用的抵押。

MOAC PBFT应用链还必须定期将链上信息刷新到MOAC公链上。这是对应用链信息的双重认证。如果应用链启动时只是私链或者联盟链，未来希望发展成一条公链，通过与MOAC公链上刷新信息的对比，我们可知道应用链数据是否在联盟内被篡改。同时，如果多条联盟链决定合并，公链上的刷新数据可以是链与链之间建立信任的基础。

下面就是MOAC PBFT应用链的安装流程。

## 安装指南

### 准备工作

1. 准备一些 MOAC 用于在主链注册抵押。MOAC基金会建议抵押数量为2000 MOAC。
2. 准备至少3台服务器做应用链出块节点。服务器建议配置为 CPU 2核，内存 8GB，硬盘 100GB。
3. 准备至少2台服务器做应用链同步节点。服务器建议配置为 CPU 4核，内存 16GB，硬盘 500GB。
4. 如果需要使用存储功能，需要准备至少3台服务器做应用链存储节点。服务器建议配置为 CPU 4核，内存 8GB，硬盘 >1TB。（同步节点和存储节点可共用，建议配置为 CPU 4核，内存 16GB，硬盘 >1TB。)
5. 准备1台服务器做主链节点。服务器建议配置为 CPU 4核，内存 8GB，硬盘 100GB。
6. 服务器安装Linux （CentOs 或者 Ubuntu）最新版本。


### 主链节点服务器

安装MOAC主链节点服务器，具体流程和程序下载请看[MOAC](https://github.com/MOACChain/moac-core/releases)。安装完MOAC主链节点程序vnode并开始同步后，记下vnode节点的IP地址和端口。

也可以使用[Gateway](http://gateway.moac.io/)与MOAC主链连接。


### 应用链节点服务器

下载运行程序 storm （选择正确的操作系统）

* Linux: [storm-linux](https://github.com/filestorm-fst/go-stormchain/blob/master/storm-linux)
* Mac Os: [storm-os](https://github.com/filestorm-fst/go-stormchain/blob/master/storm-os)

将 storm 复制到需要安装的节点服务器上。在这个指南中，我们将使用三台装有 Ubuntu 操作系统的服务器。

建立账号

在区块链上，账号是用户身份的代表。每个节点程序都必须通过一个账号来运行。这个账号文件必须存在节点服务器上，密码由指定管理员保管。所以第一步，我们在三台服务器上各建一个账号。

``````````````````````````````````
$ cd storm_node
$ ./storm --datadir data account new
INFO [02-06|14:13:49.711] Maximum peer count                       FST=50 LES=0 total=50
Your new account is locked with a password. Please give a password. Do not forget this password.
Password:
Repeat password:

Your new key was generated

Public address of the key:   0x084149366635cD8E727d1eD50c363107b1b2a565
```````````````````````````````````
`0x084149366635cD8E727d1eD50c363107b1b2a565`是账号的公钥，可以公开。

使用 `--datadir data` 的目的是把账号建立在节点运行根目录下的 data 文件夹中，便于查找和管理。运行完后，将会看到 data  中有一个新的名为 keystore 的文件夹。钥匙文件就在这个文件夹内。

我们可以将密码写到一个密码文件中，方便节点启动。这个文件在节点启动后需要手动删除。

``````````````````````````````````
$ echo 'password' > password.txt
``````````````````````````````````

在其他两个节点上也做同样的操作，并将密码保管好。三个公钥收集起来，等下需要使用。


### 初始化应用链（这一部分还在开发中，预计2020年3月完成。）

在第一台出块节点上初始化应用链。这个操作会将新链注册到MOAC公链上。

给第一台出块节点上生成的MOAC地址打至少2000个MOAC。

运行下面的指令
``````````````````````````````````
$ ./storm --datadir data --vnodeaddr 192.168.0.20 --vnodeport 8545 \
          --blockSec 5 \
          --flushNumber 720 \
          --validators "0x53e5c08cb895599e7cfa5da58a783a56e9f140db", "0x14723A09ACff6D2A60DcdF7aA4AFf308FDDC160C", "0x4B0897b0513fdC7C541B6d9D7E929C4e5364D2dB" \
          --exchangeRate 1000 \
          --amount 2000
          init 
``````````````````````````````````
参数的介绍
* vnodeaddr - MOAC公链节点的IP地址 
* vnodeport - MOAC公链节点的端口
* blockSec - 出块速度。也就是多少秒出一次块。MOAC联盟链采用PBFT共识，出块速度非常固定。缺省设置为7秒，但用户可以选择任何整数。
* flushNumber - 隔多少个应用链区块需要刷新一次。刷新越多，主链对联盟链的背书越强。但是消耗的MOAC也越多。建议根据应用链上的应用需求来决定是每小时，每天，还是每月进行一次刷新。刷新一次需要0.01个MOAC。
* validators - 创世验证人列表。MOAC联盟链是授权联盟链。所以要设定一组创世验证人的地址。（必须包括本节点地址。）
* exchangeRate - 通过抵押MOAC数量 (amount)和exchangeRate可确定生成多少个应用链原生币。如果抵押2000，exchangeRate为100000，那原生币就发行20亿个。原生币会给到每个其他创世验证人每人100个做为燃料费用，剩下的都会给到本节点地址中。
* amount - 抵押MOAC数量，建议至少 2000 个。

输入上面的指令后会提示输入密码，也就是本节点上生成的密码。输入密码后得到提示，新链已生成，新链ID为423009。
``````````````````````````````````
Your new account is locked with a password. Please enter your password to init your blockchain:
Password:

Congratulations! You have successfully created a new blockchain. Your blockchain id is 423009.
``````````````````````````````````

在其他的服务器上初始化节点，就不需要再次注册，用如下操作即可
``````````````````````````````````
$ ./storm --datadir data --vnodeaddr 192.168.0.20 --vnodeport 8545 \
          init 423009
``````````````````````````````````

### 启动应用链

``````````````````````````````````
$ ./storm --datadir data --networkid 20090103 --gasprice '0' --syncmode 'full' --port 30317 --unlock '0x084149366635cD8E727d1eD50c363107b1b2a565' --password password.txt --mine
``````````````````````````````````

* --datadir data 是指定区块数据保存在当前目录下的 data 目录中。

* --networkid 423009 这个networkid必须和创世使用的链ID相同。

* --gasprice '0' 这是设置交易费。无通证的联盟链要把交易费用设为0。若是有通证区块链可以不填，用创世区块中的gasLimit。

* --syncmode 'full' 是指同步方式为全同步。创始节点必须用全同步方式启动。后面加入的节点可以不写，或者采用其他同步发方式。

* --port 30317 这是 Storm 区块链的通讯端口。缺省值为30303。这是一个可选项，如果在一台服务器上跑多个节点，就必须修改这个值。

* --unlock '0x084149366635cD8E727d1eD50c363107b1b2a565' 这里的数字记得要改成前面为这台服务器生成的管理员账号。解锁后，这个节点就可以出块。

* --password password.txt 使用存在密码文件中的密码。

* --mine 启动挖矿（验证出块）

运行成功后，打开一个新窗口，将密码文件删除。

``````````````````````````````````
$ rm password.txt
``````````````````````````````````

这时候，我们会看到所有节点都停在第二个块
``````````````````````````````````
INFO [02-06|13:01:02.505] Commit new mining work                   number=1 sealhash=56a809…a06463 uncles=0 txs=0 gas=0 fees=0 elapsed=158.258µs
INFO [02-06|13:01:02.634] Successfully sealed new block            number=1 sealhash=56a809…a06463 hash=17d48d…cb74e4 elapsed=128.207ms
INFO [02-06|13:01:02.634] 🔨 mined potential block                  number=1 hash=17d48d…cb74e4
INFO [02-06|13:01:02.635] Commit new mining work                   number=2 sealhash=72548f…ba20b0 uncles=0 txs=0 gas=0 fees=0 elapsed=809.66µs
INFO [02-06|13:01:02.635] Signed recently, must wait for others
``````````````````````````````````
这是因为三个节点还没有互相连上，所以，下一步，就是要做节点的连接。

#### 节点网络连接

选择一个节点做为连接主节点，在服务器上新开一个窗口，做如下操作，就可以进入节点控制面板。

``````````````````````````````````
$ cd storm_node
$ ./storm attach data/storm.ipc
``````````````````````````````````

然后在面板中做如下操作，就可以得到节点的网络ID
``````````````````````````````````
> admin.nodeInfo.enode
"enode://0e3a9317c4c9e8910e5d34f627ab798ac0814ac732cb433db4d73382a39c1cb2e8fd35fc53ad406f5883f86a45bc9fb083503ed357ed1a07b5c0a078815c534f@[::]:30317"
``````````````````````````````````

在另一个节点上打开节点控制面板
``````````````````````````````````
$ cd storm_node
$ ./storm attach data/storm.ipc
``````````````````````````````````
然后做如下操作，就可以将两个节点相连
``````````````````````````````````
> admin.addPeer("enode://0e3a9317c4c9e8910e5d34f627ab798ac0814ac732cb433db4d73382a39c1cb2e8fd35fc53ad406f5883f86a45bc9fb083503ed357ed1a07b5c0a078815c534f@[::]:30317")
``````````````````````````````````
记得在[::]填入正确的节点IP。如果是内网必须使用内网IP。

在第三个节点上也做同样操作，就可以将三个节点连起来。然后三个节点就开始轮流出块。


### 加新节点（同步节点和/或存储节点）

启动节点
``````````````````````````````````
$ ./storm --datadir data  --networkid 423009 --syncmode 'full' --port 30329 --fs --fsport 7325
``````````````````````````````````
* networkid就是链ID
* port是区块链节点运行端口。
* fsport是filestorm存储端口。
* 同步节点自带存储功能，如果打开fs，就相当于打开filestorm存储。
* 第一次打开fs，启动需要等待2分钟，系统将自动安装filestorm存储模块。

在另一个窗口上打开节点控制面板
``````````````````````````````````
$ cd storm_node
$ ./storm attach data/storm.ipc
``````````````````````````````````
然后连接主节点，从而与整个网络相连
``````````````````````````````````
> admin.addPeer("enode://0e3a9317c4c9e8910e5d34f627ab798ac0814ac732cb433db4d73382a39c1cb2e8fd35fc53ad406f5883f86a45bc9fb083503ed357ed1a07b5c0a078815c534f@[::]:30317")
``````````````````````````````````


