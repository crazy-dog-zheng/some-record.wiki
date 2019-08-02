PBFT论文阅读笔记
1.请描述PBFT论文中节点的状态机？
 
2.View change存在的意义？
保障主节点故障时，可以通过view change的方式从replica中产生新的主节点，从不会中断对外的服务。
3.为什么到了prepared == true之后不能直接执行client request（即m），而是还要再进行一轮commit？
结论是可能导致不同replica上执行的client request不一致。下面举一个不一致的例子进行说明。
 
4.对于一个non-faulty 节点来说：我发出prepare意味着什么？
在view v下，此节点收到了由主节点进行统一编号的客户端请求 <<pre-prepare,v,n,d>δp,m>>
5.我收到2f+1个prepare意味着什么？
多数节点在pre-prepare消息(请求m在视图v上占用了序列号n)已经在多数节点上达成共识。
6.我发出commit意味着什么？
我到达了prepared状态 ==> 
我收到了至少2f+1条prepare消息(with same <v,n,d>) ==> 
我收到了至少f+1条非拜占庭replica发出的prepare消息 ==> 
至少有f+1个非拜占庭replica收到了pre-prepare ==>
可以保证在视图v上，n的唯一性和最终一致性。
7.证明当某个节点prepared== true时，保证了client request在全网中对应n唯一。
prepared== true ==>
至少有2f+1个replica发出了<prepare, v, n, d>消息 ==>
1. 最多有f个replica未发出<prepare, v, n, d>消息；
2. 这2f+1个replica中最多f个(拜占庭)节点可能会发出其它prepare消息。
不妨设上述1，2中的replica发出的全部是<prepare, v, n’, d>，也就是说最多有2f个节点可能会发送<prepare, v, n’, d>，这是少于2f+1的，不能在全网达成共识，即：
当某个节点prepared== true时，保证了client request在全网中对应n唯一。
8.我发出checkpoint意味着什么？
满足了两个条件：
1.携带sn n的request已经被执行 ==> request到达了committed状态 ==> Replica i 到达了committed local状态 ==> prepared&& 收到2f+1 committ ==> 至少f+1个正常节点进入到了prepared状态。
2.n%CONST == 0 ==> 降低网络开销
9.我收到2f+1个commit意味着什么？
至少f+1个正常节点发送了commit ==> 至少f+1个正常节点(即多数节点)进入了prepared状态。节点可以进行事务执行操作，保证即使在发生new-view的场景下，事务的执行也不会有二意性。
10.我收到f+1个view change意味着什么？
至少有一个正常节点发送了view-change消息 ==> 至少有一个正常节点在等待事务执行过程中超时了。
11.我收到2f+1个view change意味着什么？
至少有f+1个正常节点发送了view-change消息 ==> 多数节点发送了view-change。
12.我收到2f+1个checkpoint意味着什么？
多数节点已经对sequence number n的事务进行了执行，可以认为事务已经被提交（因为即使少部分节点没有执行，然后出现了故障，也可以有效的进行恢复）。
13.为什么需要3个阶段 pre-prepare，prepare ，commit, 这三个阶段都在做什么？
少了任何一个阶段都可能会导致client request在不同replica上执行不一致。
首先由主节点给client的请求分配唯一的sequence number n,并将<<pre-prepare,v,n,d>δp,m>>广播给所有的replica.
Replica i收到pre-prepare消息之后，会执行四个检查,1.检查pre-preare消息的签名；2.检查自己的v和收到的pre-prepare中的v是否相同；3.检查自己之前是否接受过v,n相同但是d不同的pre-prepare消息；4.检查n是否在water mark范围内。检查正常之后，将m、pre-prepare写入日志并广播<prepare,v,n,d,i>。
当replica i在自己的log中有m,自己的<prepare, v,n,d>以及2f条其它不同replica发出的<prepare, v,n,d>，则进入到prepared状态。
当replica i进入到prepared状态，就意味这client request在v轮占用n能达成最终一致性，会广播<commit, v, n, d>消息。
当replica i收到2f+1条来自不同其它replica的commit且replica i已经到达了prepared状态，则replica I 进入到committed-local状态。此时意味着client request已经具备执行的条件了，接下来可以进行执行。
14.在什么情况下 prepared==true, 为什么要等prepared==true才往外发commit
满足m、自己的pre-prepare消息、2f条其它不同replica的pre-prepare消息都能在log中找到时，prepared==true。如果prepared！=true时发commit，可能会导致client request的执行不满足最终一致性(可以举出反例，参考问题3)。
15.什么时候会发生view change, 2f+1节点达到commit-local的时候,会发生view change吗？
当replica i等待消息超时（从收到pre-prepare消息开始记时，执行完client request停止计时）的时候。
可能会有少数节点会发送view-change消息，但是不会导致v+1轮的primary收到足够的view change，即不会发生主节点迁移。发送view-change的节点也会因为收到足够的checkpoint而进行状态恢复。
16.当只有1个节点达到了commit-local, 这时候发生view change，如何保证数据的安全性(最终一致性), 证明过程。
有一个节点到达了commit-local ==> 至少2f+1个节点发送了commit(到达了prepared状态) ==>至少f+1个非拜占庭节点(记为集合A)到达了prepared状态
收到2f+1个view-change ==> 最多f个节点（记为集合B）未发送view-change
在最坏的情况下，即:B中所有元素都在A中，即使在这种场景下，也至少存在一个节点属于A但是不属于B，即：在至少存在一个节点i达到了prepared状态，并且发出了view-change消息，到达了commit-local的client request信息会保存在这个view-change的P中，从而在v+1轮的时候，这个client request中会得到处理。
17.committed-local中为何要保证自己的prepared是true？这个条件是否能去掉？
不能去掉，committed-local的条件是:1.自己的prepared == true;2.收到2f+1个commit。
第一个条件去掉，在极端情况下可能会导致client request在不同replica上的执行最终不一致，可以举出反例：replica i是集群中第一个收到2f+1个commit的节点replica，且自己的prepared!=true，这时replica i执行了client request；接下来，发生view-change，新一轮的primary发出的new-view消息中的V并没有包含replica i执行了的client request；这就导致了replica i和其它replica在数据上最终不一致。
18.为何view-change中P中的prepare message是2f条，而不是2f+1条？
 仔细阅读就可以发现2f条是来自其它replica的，而另外还存放了一条自己replica收到的pre-prepare消息(这等同于自己节点的一条prepare消息)，所以实际上是满足2f+1条prepare消息的。
19.为什么要到达stable-checkpoint才能进行垃圾回收？
这个问题问的有问题，作者实际上是为了进行垃圾回收才设计的stable checkpoint。
20.为什么prepared状态的前提条件要求：1.log中有m;2.自己收到了PrePrepare消息;3.收到2f条其它node发来的消息，而不是简单的要求收到了2f+1条PrePrepare消息之后就认为达到了prepared?
在执行的时候需要使用实际的m，所以必须要有m；每一个Replica都需要对m做合法性校验(Does the digest of m match m)，保证主节点至少给另外2f个节点发送的pre-prepare消息与主节点给自己发送的pre-prepare消息是一样的，从而防止主节点作恶。
21.有2f个node达到了committed-local，但是较长时间没有2f+1个node达到了committed-local，是否会发生view-change？
未到达committed-local的replica超时之后，会发出view-change，即会有f+1个replica发出view-change。
如果“有2f个node达到了committed-local”中有f个作恶节点，且这f个作恶节点也恶意发送了view-change，那么v+1轮的primary会收到足够的view-change消息，从而发出new-view进入到v+1轮，但是不会导致client request丢失；如果“有2f个node达到了committed-local”中不足f个作恶节点，那么v+1轮的primary不会收到足够的view-change消息。发出了view-change的节点，最终通过收到足够的checkpoint消息将状态回到committe-local。
22.如果系统中仅有少数节点Timeout会出现什么情况？
这些少数节点在Timeout之后，通过收集齐2f+1个check point消息，来让自己回到commit-local。
23.没有任何replica到达committed-local（有replica到达了prepared），这时发生view-change，最后导致new-view会发生什么情况？
到达了prepared状态的请求会存在于view-change消息的P中，最终primary发送的new-view中会存放此client request，从而在新一轮(v+1轮)得到处理。
24.没有任何replica到达prepared，这时发生view-change，最后导致new-view会发生什么情况？
未到达prepared状态的请求，也就意味着集群中的replicas未对client request占用n这件事达成一致，所有的view-change中都没有保存此请求，所以此请求最终不会得到执行。当然论文中通过客户端重新向所有的replicas广播此client request，再次由主节点进行重新编号，但是仅从服务器端来看，此请求确实丢弃了。

