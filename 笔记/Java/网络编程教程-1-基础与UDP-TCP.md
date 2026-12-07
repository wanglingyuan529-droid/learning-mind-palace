# 网络编程教程（一）：基础、UDP 与 TCP

> 用途：学习笔记 · 定位：讲得细、面向刚入门 · **代码完整可运行**
> 覆盖：网络编程-01 ~ 15
> 所有示例都在本机 JDK 27 上实测跑过

---

## 0. 初始网络编程（01）

### 0.1 什么是网络编程

**让两台计算机通过网络互相发送数据。**

```
你的程序 ──网络──► 另一台机器的程序
```

**两个角色的名字**：
- **客户端（Client）**：主动发起连接的一方
- **服务端（Server）**：被动等待连接、提供服务的一方

### 0.2 现在你天天在用的东西

| 场景 | 谁在通信 |
|---|---|
| 浏览器打开网页 | 浏览器（客户端）↔ Web 服务器 |
| QQ 聊天 | 你的 QQ（客户端）↔ 腾讯服务器 |
| 下载文件 | 下载工具（客户端）↔ 文件服务器 |
| 在线游戏 | 游戏客户端 ↔ 游戏服务器 |

**本质都是：客户端和服务端通过网络传数据。**

---

## 1. 网络编程三要素（02）

**任何一次网络通信，都需要三个东西：**

| 要素 | 作用 | 类比 |
|---|---|---|
| **IP** | 找到哪台电脑 | 门牌号 |
| **端口** | 找到电脑上的哪个程序 | 房间号 |
| **协议** | 用什么规则传 | 语言（中文/英文） |

**一句话记忆**：**IP 找机器，端口找程序，协议定规则。**

---

## 2. IP 地址（03–04）

### 2.1 什么是 IP

**IP = 网络中的唯一地址，用来定位一台电脑。**

### 2.2 IPv4 的样子

```
192.168.1.100
```

**四个数字，每个 0~255，用点隔开。**

**IPv4 的结构**：

| 类型 | 范围 | 用途 |
|---|---|---|
| A 类 | 1.0.0.0 ~ 126.255.255.255 | 大型网络 |
| B 类 | 128.0.0.0 ~ 191.255.255.255 | 中型网络 |
| C 类 | 192.0.0.0 ~ 223.255.255.255 | 小型网络（家用） |
| 本机回环 | **127.0.0.1** | 永远指自己 |

**`127.0.0.1` 和 `localhost` 都是"本机"**，你自己测试时用这个。

### 2.3 IPv6（了解）

IPv4 只有约 43 亿个地址，早就用完了。IPv6 用 128 位，地址多到用不完。

**日常开发基本不用管，知道有这个东西就行。**

### 2.4 InetAddress 类（05）

**Java 里用 `InetAddress` 表示 IP 地址。**

```java
import java.net.InetAddress;

public class InetDemo {
    public static void main(String[] args) throws Exception {
        // 获取本机
        InetAddress local = InetAddress.getLocalHost();
        System.out.println("本机名: " + local.getHostName());
        System.out.println("本机IP: " + local.getHostAddress());

        // 按名字获取（会把域名解析成 IP）
        InetAddress localhost = InetAddress.getByName("localhost");
        System.out.println("localhost: " + localhost);

        // 按域名获取（需要联网）
        InetAddress baidu = InetAddress.getByName("www.baidu.com");
        System.out.println("百度IP: " + baidu.getHostAddress());
    }
}
```

**实测输出（本机）：**

```
本机名: Iris
本机IP: 10.150.45.16
localhost: localhost/127.0.0.1
百度IP: 183.2.172.177
```

**常用方法：**

| 方法 | 作用 |
|---|---|
| `getByName(String)` | 按主机名/域名获取 |
| `getLocalHost()` | 获取本机 |
| `getHostName()` | 获取主机名 |
| `getHostAddress()` | 获取 IP 字符串 |
| `isReachable(timeout)` | 能否 ping 通 |

**注意**：`getByName("www.baidu.com")` **需要联网**，没网会抛 `UnknownHostException`。

---

## 3. 端口号（06）

### 3.1 什么是端口

**一台电脑上跑着很多程序，数据来了给谁？用端口区分。**

**范围**：`0 ~ 65535`（16 位无符号数）。

### 3.2 端口的分类

| 范围 | 类型 | 说明 |
|---|---|---|
| 0 ~ 1023 | 知名端口 | 系统程序用（HTTP 80、HTTPS 443） |
| 1024 ~ 49151 | 注册端口 | 用户程序用（MySQL 3306、Tomcat 8080） |
| 49152 ~ 65535 | 动态端口 | 系统临时分配 |

**我们开发时用 1024 以上的端口**（比如 10086、8080），避免和系统程序冲突。

### 3.3 常见端口

| 端口 | 服务 |
|---|---|
| 22 | SSH |
| 80 | HTTP |
| 443 | HTTPS |
| 3306 | MySQL |
| 6379 | Redis |
| 8080 | Tomcat |

**记忆**：**IP 是"哪栋楼"，端口是"哪个房间"。**

---

## 4. 协议（07）

### 4.1 什么是协议

**双方约定好的通信规则。**

**生活类比**：两个人都说中文才能聊天；一个说中文一个说英文，就听不懂。

### 4.2 两种最常用的协议

| | UDP | TCP |
|---|---|---|
| 全称 | User Datagram Protocol | Transmission Control Protocol |
| 连接 | **不需要建立连接** | **必须先建立连接** |
| 可靠性 | **不可靠**（可能丢包） | **可靠**（不丢、不重、按序） |
| 速度 | 快 | 较慢 |
| 类比 | 发短信 | 打电话 |
| 用途 | 视频、直播、游戏 | 网页、文件传输、聊天 |

**一句话**：**UDP 快但可能丢，TCP 慢但可靠。**

---

## 5. UDP 协议（08–10）

### 5.1 发送数据

```java
import java.net.*;

public class UdpSend {
    public static void main(String[] args) throws Exception {
        // 1. 创建发送端（不指定端口，系统随机分配）
        DatagramSocket socket = new DatagramSocket();

        // 2. 准备数据
        String msg = "你好，UDP！";
        byte[] data = msg.getBytes("UTF-8");

        // 3. 打包（数据 + 长度 + IP + 端口）
        DatagramPacket packet = new DatagramPacket(
                data, data.length,
                InetAddress.getByName("127.0.0.1"),
                10086
        );

        // 4. 发送
        socket.send(packet);

        // 5. 关闭
        socket.close();
    }
}
```

**关键**：`DatagramPacket` 要指定**目标 IP 和端口**。

### 5.2 接收数据

```java
import java.net.*;

public class UdpReceive {
    public static void main(String[] args) throws Exception {
        // 1. 创建接收端（必须指定端口！）
        DatagramSocket socket = new DatagramSocket(10086);

        // 2. 准备一个空包接数据
        byte[] buf = new byte[1024];
        DatagramPacket packet = new DatagramPacket(buf, buf.length);

        // 3. 接收（阻塞，直到收到数据）
        System.out.println("等待数据...");
        socket.receive(packet);

        // 4. 解析数据
        String msg = new String(packet.getData(), 0, packet.getLength(), "UTF-8");
        System.out.println("收到: " + msg);
        System.out.println("来自: " + packet.getAddress().getHostAddress()
                + ":" + packet.getPort());

        // 5. 关闭
        socket.close();
    }
}
```

**实测（一个进程里用线程模拟发送和接收）：**

```
接收端等待数据...
发送端已发送: 你好，UDP！
接收到: 你好，UDP！
来自: 127.0.0.1:42646
```

**注意**：
- 接收端**必须指定端口**（别人要发给这个端口）
- `receive()` **会阻塞**，没数据就一直等
- `packet.getLength()` 才是实际收到的字节数（`buf` 可能有空余）

### 5.3 UDP 聊天室（10）

**思路**：一个程序同时做发送和接收（两个线程）。

```java
import java.io.*;
import java.net.*;

public class UdpChat {
    public static void main(String[] args) throws Exception {
        // 接收线程：监听 10086
        Thread receiver = new Thread(() -> {
            try (DatagramSocket socket = new DatagramSocket(10086)) {
                byte[] buf = new byte[1024];
                while (true) {
                    DatagramPacket packet = new DatagramPacket(buf, buf.length);
                    socket.receive(packet);
                    String msg = new String(packet.getData(), 0, packet.getLength(), "UTF-8");
                    System.out.println("【收到】" + msg);
                }
            } catch (Exception e) {
                e.printStackTrace();
            }
        });
        receiver.setDaemon(true);
        receiver.start();

        // 主线程：发送（键盘输入）
        try (DatagramSocket socket = new DatagramSocket();
             BufferedReader br = new BufferedReader(new InputStreamReader(System.in))) {

            String line;
            while ((line = br.readLine()) != null) {
                byte[] data = line.getBytes("UTF-8");
                DatagramPacket packet = new DatagramPacket(
                        data, data.length,
                        InetAddress.getByName("127.0.0.1"), 10086);
                socket.send(packet);
            }
        }
    }
}
```

**真实聊天室还需要**：用户管理、广播给所有在线用户、昵称等（超出本教程范围）。

---

## 6. 单播、组播、广播（11）

| 方式 | 发给谁 | 用途 |
|---|---|---|
| **单播** | 一个目标 | 一对一（最常见的） |
| **组播** | 一组目标 | 视频会议（一组人看） |
| **广播** | 当前网段所有设备 | 局域网发现（少用） |

**广播地址**：

```java
// 广播到 255.255.255.255（需要 Socket 设置广播权限）
socket.setBroadcast(true);
```

**实际开发中很少直接用广播/组播**，知道概念即可。

---

## 7. TCP 协议（12–14）

### 7.1 TCP 服务端

```java
import java.io.*;
import java.net.*;

public class TcpServer {
    public static void main(String[] args) throws Exception {
        // 1. 创建服务端（必须指定端口）
        ServerSocket serverSocket = new ServerSocket(10087);
        System.out.println("服务端启动，等待连接...");

        // 2. 等待客户端连接（阻塞）
        Socket socket = serverSocket.accept();
        System.out.println("有客户端连入了: " + socket.getInetAddress().getHostAddress());

        // 3. 读客户端发来的数据
        BufferedReader reader = new BufferedReader(
                new InputStreamReader(socket.getInputStream(), "UTF-8"));
        String msg = reader.readLine();
        System.out.println("收到: " + msg);

        // 4. 回写数据
        BufferedWriter writer = new BufferedWriter(
                new OutputStreamWriter(socket.getOutputStream(), "UTF-8"));
        writer.write("收到你的消息了：" + msg);
        writer.newLine();
        writer.flush();      // ⚠️ 必须 flush！

        // 5. 关闭
        socket.close();
        serverSocket.close();
    }
}
```

### 7.2 TCP 客户端

```java
import java.io.*;
import java.net.*;

public class TcpClient {
    public static void main(String[] args) throws Exception {
        // 1. 连接服务端（IP + 端口）
        Socket socket = new Socket("127.0.0.1", 10087);

        // 2. 发数据
        BufferedWriter writer = new BufferedWriter(
                new OutputStreamWriter(socket.getOutputStream(), "UTF-8"));
        writer.write("你好，TCP！");
        writer.newLine();
        writer.flush();

        // 3. 读回复
        BufferedReader reader = new BufferedReader(
                new InputStreamReader(socket.getInputStream(), "UTF-8"));
        System.out.println("服务端回复: " + reader.readLine());

        // 4. 关闭
        socket.close();
    }
}
```

**实测（服务端和客户端都在一个进程里跑）：**

```
服务端启动，等待连接...
客户端已发送
有客户端连入了: 127.0.0.1
客户端收到回复: 收到你的消息了：你好，TCP！
```

### 7.3 中文乱码问题（13）

**原因**：编码和解码用的字符集不一致。

**实测：**

```java
String msg = "中文";
byte[] utf8 = msg.getBytes("UTF-8");    // 6 字节
byte[] gbk = msg.getBytes("GBK");       // 4 字节

new String(utf8, "GBK");     // "涓枃"  ← 乱码
new String(gbk, "UTF-8");    // "����"  ← 乱码
```

**解决**：**发送和接收都用 UTF-8**。

```java
// 发送
writer.write(msg);                          // 用 UTF-8 的 Writer
// 接收
new InputStreamReader(socket.getInputStream(), "UTF-8");
```

**注意**：`PrintWriter` 默认用系统编码，**网络编程不要用它**，用 `BufferedWriter` 指定编码。

### 7.4 代码细节（14）

| 细节 | 说明 |
|---|---|
| **必须 flush** | `BufferedWriter` 有缓冲区，不 flush 数据可能发不出去 |
| **newLine** | 服务端用 `readLine()` 读时，必须发 `\n` 或 `\r\n` |
| **shutdownOutput** | 客户端发完数据要 `socket.shutdownOutput()`，告诉服务端"我发完了" |
| **先 read 再写** | 要注意谁先发、谁先收，否则会互相阻塞 |

**典型坑**：客户端发完不 `shutdownOutput`，服务端 `read()` 永远等不到结束（因为不知道客户端发完没有）。

---

## 8. 三次握手和四次挥手（15）

### 8.1 三次握手（建立连接）

```
客户端                          服务端
  │                              │
  │ ─────── SYN ───────────────► │  ① 我要连你
  │                              │
  │ ◄────── SYN + ACK ────────── │  ② 收到了，我也要连你
  │                              │
  │ ─────── ACK ───────────────► │  ③ 收到了，连接建立
  │                              │
  ═══════════ 连接建立 ═══════════
```

**为什么是三次？**

**两次不够**：如果客户端第一个 SYN 因为网络延迟，很久之后才到，服务端以为是新请求，回了 SYN+ACK，客户端不理它（因为已经过期了），服务端就**白白建立了一个连接**。

**三次能确认**：客户端第三个 ACK 才让服务端确认"对方真的收到了我的响应"。

### 8.2 四次挥手（断开连接）

```
客户端                          服务端
  │ ─────── FIN ───────────────► │  ① 我不发了
  │ ◄────── ACK ──────────────── │  ② 收到
  │                              │
  │ ◄────── FIN ──────────────── │  ③ 我也不发了
  │ ─────── ACK ───────────────► │  ④ 收到，断开
```

**为什么是四次？**

**因为 TCP 是全双工的**（两边都能发能收），所以两个方向要**分别关闭**：
- 客户端说"我不发了"（FIN）
- 服务端先回"收到"（ACK），此时客户端不发了，但服务端还能继续发
- 服务端发完了，再说"我也不发了"（FIN）
- 客户端回"收到"（ACK）

**记忆**：**三次握手是因为"确认双方都能收发"，四次挥手是因为"两个方向要独立关闭"。**

---

## 9. UDP vs TCP 对比（面试常问）

| | UDP | TCP |
|---|---|---|
| 连接 | 无连接 | 面向连接（三次握手） |
| 可靠性 | 不可靠（可能丢、乱序） | 可靠（确认+重传+排序） |
| 速度 | 快 | 慢（有确认、重传开销） |
| 数据形式 | 数据报（独立包） | 字节流（连续） |
| 头部大小 | 8 字节 | 20 字节 |
| 适用 | 视频、直播、游戏、DNS | 网页、文件传输、邮件 |
| Java 类 | `DatagramSocket` / `DatagramPacket` | `Socket` / `ServerSocket` |

---

## 10. 一页速查表

### IP 与端口

| 操作 | 写法 |
|---|---|
| 获取本机 | `InetAddress.getLocalHost()` |
| 按名字获取 | `InetAddress.getByName("localhost")` |
| 获取 IP 字符串 | `getHostAddress()` |
| 获取主机名 | `getHostName()` |

### UDP

| 操作 | 写法 |
|---|---|
| 创建发送端 | `new DatagramSocket()` |
| 创建接收端 | `new DatagramSocket(端口)` |
| 发包 | `new DatagramPacket(data, len, ip, port)` |
| 发送 | `socket.send(packet)` |
| 收包 | `socket.receive(packet)` |
| 解析 | `new String(data, 0, packet.getLength())` |

### TCP

| 操作 | 写法 |
|---|---|
| 服务端 | `new ServerSocket(端口)` |
| 等待连接 | `serverSocket.accept()` |
| 客户端连 | `new Socket(ip, port)` |
| 读数据 | `socket.getInputStream()` |
| 写数据 | `socket.getOutputStream()` |
| 关闭输出 | `socket.shutdownOutput()` |

---

## 11. 常见错误速查

| ❌ 错法 | ✅ 对法 | 后果 |
|---|---|---|
| UDP 接收端不指定端口 | `new DatagramSocket(端口)` | 别人发不进来 |
| `receive()` 后不判断长度 | 用 `packet.getLength()` | 读到脏数据 |
| TCP 用 `PrintWriter` 不指定编码 | 用 `BufferedWriter` + UTF-8 | 中文乱码 |
| 发完不 flush | `flush()` | 数据卡在缓冲区 |
| 发完不 `shutdownOutput` | 调用它 | 服务端永远等 |
| 用 `readLine` 但没发换行 | `writer.newLine()` | 永远读不到一行 |
| 端口被占用 | 换端口或先关旧进程 | `BindException` |
| 编码解码不一致 | 统一 UTF-8 | 乱码 |

---

## 记忆口诀

> **IP 找机器，端口找程序，协议定规则；**
> **UDP 不连接、快但可能丢，TCP 先握手、可靠但慢；**
> **UDP 用 DatagramSocket，TCP 用 Socket/ServerSocket；**
> **发完必须 flush，否则数据卡缓冲区；**
> **三次握手确认双方能收发，四次挥手两个方向分开关。**
