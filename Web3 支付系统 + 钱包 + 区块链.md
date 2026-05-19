Web3 支付系统 + 钱包 + 区块链核心概念

![image-20260519213732611](E:\study_notes\渗透\image\image-20260519213732611.png)

![image-20260519213823253](E:\study_notes\渗透\image\image-20260519213823253.png)

![image-20260519213911267](E:\study_notes\渗透\image\image-20260519213911267.png)

![image-20260519213945211](E:\study_notes\渗透\image\image-20260519213945211.png)

![image-20260519214036060](E:\study_notes\渗透\image\image-20260519214036060.png)

![image-20260519214051941](E:\study_notes\渗透\image\image-20260519214051941.png)

![image-20260519214226503](E:\study_notes\渗透\image\image-20260519214226503.png)

![image-20260519214248659](E:\study_notes\渗透\image\image-20260519214248659.png)

![image-20260519214336638](E:\study_notes\渗透\image\image-20260519214336638.png)

![image-20260519214415693](E:\study_notes\渗透\image\image-20260519214415693.png)

以下为我要深入了解一下具体实现的部分，我会在今天的笔记中记录自己的理解
1. 支付服务为这笔 order 计算一个 deposit account（可以是智能合约生成的子账户或临时地址）

2. 用户收到 deposit account 地址，使用自己的钱包 App 支付代币

3. 交易上链

   （1）钱包（如 MetaMask）构造一个 `Transaction` 对象，然后用私钥对这个对象的 RLP 编码签名，得到 `v, r, s` 签名值。最终生成一个原始的签名交易（raw transaction），是一个十六进制串

   （2）钱包调用 JSON-RPC 方法 `eth_sendRawTransaction(rawTx)` 发送给一个 RPC 节点（比如 Infura、Alchemy 或自己的节点）。

   ​	**RPC 节点作用**（这个节点是一台或者一组运行着区块链客户端软件的服务器，能提供API接口）

   ​	验证签名，恢复出 `from` 地址

   ​	检查 nonce 是否正确（与该地址当前 nonce 相等）

   ​	检查余额是否足够支付 gas

   ​	将交易放入本地交易池（TxPool / Mempool），并广播给所有连接的邻居节点。

   （3）共识过程，比如PoS，PoW，Solana PoH

4. 链上数据监听服务（tc）通过 pull 方式同步区块，解析每个 block 中的交易和 event,检测到向 deposit account 的转账

   pull 方式同步数据：监听服务主动向 RPC 节点拉取最新区块，而不是被动接收推送（这里是因为如果用push方式断线后会丢失区块，断开期间产生的区块，节点不会缓存或者补推，链重组期间，节点可能先推送一个区块 A，然后发现它被弃用，又推送另一个区块 B。但通过 WebSocket 推送时，客户端很难判断哪个才是最终链，也可能推送会重复，而且这个方式效率低，多个延迟不一致）

   检测转账，例如直接检查 `block.transactions` 中每个 `tx.to` 是否为 deposit account：（这个例子ai写的不一定对但是能帮助理解）

   ```
   if (tx.to && tx.to.toLowerCase() === depositAccount.toLowerCase()) {
     const value = ethers.formatEther(tx.value);
     console.log(`收到转账 ${value} from ${tx.from}`);
   }
   ```

5. 等待足够的 block confirmation（应对 reorg 链重组问题）

区块链账本偶尔会回滚，应对一些情况，比如产生分叉，网络选择了其中一条，另一条链子的区块变为“孤块”。

重组会影响监听服务，比如看到区块 `#1000` 里有一笔向 deposit account 的转账，立刻通知支付服务钱到了，然后reorg了，#1000被丢弃，新的#1000区块里没这笔转账，就会造成资产损失

解决办法：

1.不只检查一次，等待confirmations

2.Reorg 检测，每次拉取新区块时，检查已确认的交易所在的区块是否还存在于当前规范链上。如果不存在，则回退订单状态

3.业务对时间不敏感，可以等待 finality