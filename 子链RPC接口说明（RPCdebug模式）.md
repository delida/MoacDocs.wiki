## 子链RPC接口说明

当前，MOAC子链有两种类型的RPC接口。一种是以--rpc方式启动的RPC接口，具体文档请参见 [以--RPC方式启动子链节点](https://github.com/MOACChain/moac-core/wiki/JSON-RPC) 中的scs_XXXXXX部分。

另一种是以--rpcdebug方式启动的RPC接口，本节将使用POSTMAN这个工具来说明子链RPC。

[POSTMAN下载地址](https://www.getpostman.com/apps)


所有rpc接口统一为post请求，header设置统一如下：
![rpc_header](image/rpc_header.png)

注：图中隐去的是scs启动时的--rpcaddr和--rpcport，最后需要加上/rpc



### RPC接口1：获取子链矿工地址
![rpc_getscsid](image/rpc_getscsid.png)

result：矿工地址



### RPC接口2：获取子链账号Nonce
![rpc_getnonce](image/rpc_getnonce.png)

Sender：子链账号
SubChainAddr： 子链控制合约地址

result：子链账号Nonce



### RPC接口3：获取当前子链合约状态
判断子链合约是否已经部署到子链上
![rpc_getdappstate](image/rpc_getdappstate.png)

Sender：子链账号
SubChainAddr： 子链控制合约地址

result： 0 -- 没有部署； 1 -- 已经部署



### RPC接口4： 获取子链区块高度
![rpc_getblocknumber](image/rpc_getblocknumber.png)

SubChainAddr： 子链控制合约地址

result： 子链区块高度



### RPC接口5： 获取子链某一区块信息
![rpc_getblock](image/rpc_getblock.png)
![rpc_getblockresponse](image/rpc_getblockresponse.png)

SubChainAddr： 子链控制合约地址
Number： 区块高度

Header： 区块头信息
Transactions： 交易信息



### RPC接口5： 获取子链某个连续区间区块信息
![rpc_getblocks](image/rpc_getblocks.png)

SubChainAddr： 子链控制合约地址
Start： 起始高度
ENd： 结束高度

Header： 区块头信息
Transactions： 交易信息



### RPC接口6： 获取子链某个账户的余额
![rpc_getbalance](image/rpc_getbalance.png)

SubChainAddr： 子链控制合约地址
Sender：子链账号

result： 账号余额



### RPC接口7-1： 设置子链合约ABI
调用此接口后可调用接口7-2，如果子链合约ABI不修改，可连续调用7-2接口，无需每次都调用
![rpc_setdappabi](image/rpc_setdappabi.png)

SubChainAddr： 子链控制合约地址
Sender：子链账号
Data： 子链合约abi数据

result： success


### RPC接口7-2： 获取子链合约中的方法的返回值
第一次调用此接口前需要先调用7-1
![rpc_anycall](image/rpc_anycall.png)

SubChainAddr： 子链控制合约地址
Sender： 子链账号
Params： 【0】 -- 子链合约方法名， 【1+】 -- 方法参数

result： 返回结果



### RPC接口8： 获取子链控制合约基本信息
注意，此接口为子链控制合约的信息
![rpc_getsubchainbase](image/rpc_getsubchainbase.png)
![rpc_getsubchainbaseresponse](image/rpc_getsubchainbasereponse.png)

SubChainAddr： 子链控制合约地址

result： 返回结果
   Sender： 部署账号
   ScsList： 参与的矿工地址
   Balance： 子链控制合约MOAC余额
   BondLimit： 合约参与所需押金（sha）
   BlockReward： 矿工块奖励（sha）
   TxReward： 矿工打包交易奖励（sha）
   ViaReward： 主节点收益账号奖励（sha）  



### RPC接口9： 获取子链交易执行结果
（高阶接口，慎用）此接口需要在交易被执行后调用
![rpc_gettxrlt](image/rpc_gettxrlt.png)

SubChainAddr： 子链控制合约地址
Sender： 子链账号
nonce： 想要查看的子链账号Nonce

result： evm执行结果


...TO BE CONTINUED



