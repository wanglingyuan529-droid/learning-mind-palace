# Java 错题本

> 只放待复习的题。做对后删除。

## 待复习

### [J-20251125-05] 字符串排序与数字排序的区别
- 科目：Java · IO / 排序
- 来源：[[测试卷/2026-11-25]] Q28
- 首次记录：2026-11-25
- 状态：待复习
- 重考次数：2
- 最近错误：2026-12-02（重做版第二行写成 `[1, 2, 10]`，丢了 `.txt`）
- 题目：目录下有 `1.txt`、`2.txt`、`10.txt`，写出两行输出。
  ```java
  String[] names = {"1.txt", "2.txt", "10.txt"};
  Arrays.sort(names);
  System.out.println(Arrays.toString(names));
  Arrays.sort(names, (a, b) ->
      Integer.parseInt(a.replace(".txt", "")) - Integer.parseInt(b.replace(".txt", "")));
  System.out.println(Arrays.toString(names));
  ```
- 我的答案：`[10.txt, 2.txt, 1.txt]` / `[1.txt, 2.txt, 3.txt]`（第一遍）
- 正确答案：`[1.txt, 10.txt, 2.txt]` / `[1.txt, 2.txt, 10.txt]`
- 错因：第一行按字符串逐位比，`10.txt` 排在 `1.txt` 和 `2.txt` 中间；第二行是数字排序，但 `Arrays.toString` 输出的仍是完整文件名，不是去掉 `.txt` 的数字。

### [J-20251128-02] Properties 中文乱码的两种解法
- 科目：Java · Properties
- 来源：[[测试卷/2026-11-28]] Q30
- 首次记录：2026-11-28
- 状态：待复习
- 重考次数：2
- 最近错误：2026-12-02（第三空仍写 `\uXXXX` 转义）
- 题目：Properties 默认按 `____` 编码读；解决中文乱码的两种办法是：`____`、`____`。
- 我的答案：`ISO-8859-1` / `\u转义` / `指定 utf-8 字符集`（第一遍）
- 正确答案：`ISO-8859-1` / `new InputStreamReader(in, UTF_8)` / `JDK9+ 带 charset 参数的 load 重载`
- 错因：第一空对；第二空要具体到「用 InputStreamReader 指定 UTF-8」；`\uXXXX` 是 store 时把中文写成转义的**现象**，不是读的时候修复乱码的办法。
