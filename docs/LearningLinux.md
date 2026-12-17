# LearningLinux

## 一、基础命令

### echo
类似复读机，输出后面的语句。

### sleep 时间（s）
等待指定秒数。

---

## 二、命令参数格式

### 1. 不带值的短参数
一般作为开关使用。

语法：

```bash
-[参数名]
```

示例：

```bash
ls -a
```

### 2. 带值的短参数
用来传递具体参数值。

语法：

```bash
-[参数名] [参数值]
```

示例：

```bash
ls -n 10
```

### 3. 不带值的长参数
一般作为开关使用。

语法：

```bash
--[参数名]
```

示例：

```bash
ls --all
```

### 4. 带值的长参数
用来传递具体参数值。

语法：

```bash
--[参数名]=[参数值]
```

示例：

```bash
ls --block-size=KB
```

### 5. 位置参数
用于传递具体的操作对象。

语法：

```bash
[操作对象]
```

示例：

```bash
ls sample.txt
```

### 参数综合示例

```bash
ls -a -l --block-size=KB /home/chriskim
```

---

## 三、参数的简写写法

### 1. 合并多个短参数
多个短参数可以合并写在一起。

语法：

```bash
-[参数名][参数名]...
```

示例：

```bash
ls -alh
```

### 2. 不隔开的带值短参数
短参数和参数值之间完全不隔开。

语法：

```bash
-[参数名][参数值]
```

示例：

```bash
make -j16
```

### 3. 不用等号的带值长参数
长参数和参数值之间用空格隔开，不使用等号。

语法：

```bash
--[参数名] [参数值]
```

示例：

```bash
ls --block-size KB
```

前面的命令可以等价写成：

```bash
ls -al --block-size KB /home/chriskim
```

---

## 四、终端快捷键

### 自动补全与历史记录
- `Tab`：自动补全命令或文件名
- `↑`：向上翻阅历史命令
- `↓`：向下翻阅历史命令

### 光标移动
- `Home`：光标移动到命令开头
  - 替代快捷键：`Ctrl + A`
- `End`：光标移动到命令末尾
  - 替代快捷键：`Ctrl + E`
- `Ctrl + ←`：向左移动一个单词
- `Ctrl + →`：向右移动一个单词

### 复制粘贴
- `Ctrl + Insert`：复制选中的文字
- `Shift + Insert`：粘贴文字

### 清屏
可以使用：

```bash
Ctrl + L
```

或者执行命令：

```bash
clear
```

---

## 五、路径

- **相对路径**：不能以 `/` 开头
- **绝对路径**：必须以 `/` 开头

---

## 六、常用目录与文件命令

### cd：切换目录

```bash
cd 目录名
```

连续执行 `cd -`，会在当前目录和上一次所在目录之间来回切换。

### ls：打印目录内容

```bash
ls
```

以 `.` 开头的文件或目录是隐藏文件。

### ll：列表形式查看

```bash
ll
```

### l：网格形式查看

```bash
l
```

### -h：显示文件大小单位

```bash
ls -lh
```

### pwd：打印当前所在目录

```bash
pwd
```

### cat：查看纯文本文件，也可以连接文件

```bash
cat 文件名
```

---

## 七、新建目录与文件

### mkdir：新建目录

```bash
mkdir 目录名
```

`-p`：父目录不存在时一并创建，可以一次性创建多级目录。

```bash
mkdir -p a/b/c
```

### touch：新建空文件

```bash
touch 文件名
```

---

## 八、查找文件和目录
命令：`find [起始目录] [查找条件]`

常用条件：
- `-name 名称`：按名称查找，区分大小写
- `-iname 名称`：按名称查找，不区分大小写
- `-type f`：只查找普通文件
- `-type d`：只查找目录
- `-maxdepth n`：最多往下查找 n 层目录

示例：
```bash
# 在当前目录及其子目录中查找 config.json
find . -name "config.json"

# 在家目录及其子目录中查找所有 .txt 文件
find ~ -name "*.txt"

# 不区分大小写查找所有名称以 readme 开头的对象
find . -iname "readme*"

# 在 /data 中只查找名为 checkpoints 的目录
find /data -type d -name "checkpoints"

# 在 /data 中只查找 .pt 文件
find /data -type f -name "*.pt"

# 只查找当前目录及其下一层，不再继续深入
find . -maxdepth 1 -name "*.txt"
```
`*` 是通配符，可以简单理解为 “任意一段字符”，例如 `*.txt` 可以匹配所有以 `.txt` 结尾的名称。

---

## 九、复制对象 cp
`cp` 代表 copy
格式：`cp 源对象路径 目标路径`
- `-r`：递归复制，复制目录时必须使用

行为规则：
1. 目标已经存在
   - 文件 → 已存在目录：把文件复制到目标目录里面
   - 目录 → 已存在目录：把目录复制到目标目录里面
   - 文件 → 已存在文件：用文件内容覆盖目标文件（不可恢复！）
   - 目录 → 已存在文件：报错，无效操作
2. 目标不存在、上一层目录存在：复制并重命名
3. 目标的上级目录不存在：直接报错，不会自动新建文件夹

```bash
# 目标对象路径存在（/data 目录和 exist.txt 都存在）
cp file.txt /data        # 将 file.txt 复制为 /data/file.txt
cp -r dir /data          # 将 dir/ 目录复制为 /data/dir/
cp file.txt exist.txt    # 用 file.txt 的内容覆盖 exist.txt
cp -r dir exist.txt      # 报错! 无效操作

# 如果目标对象不存在（但上一层目录存在）
cp file.txt /data/new.txt    # 将 file.txt 复制为 /data/new.txt
cp file.txt /data/new_dir    # 将 file.txt 复制为名为 new_dir 的文件
cp -r dir /data/new_dir      # 将 dir/ 复制为 /data/new_dir/ 目录
cp -r dir /data/new.txt      # 将 dir/ 复制为 /data/new.txt/ 目录

# 上级目录不存在 → 报错
cp file.txt /this/is/a/non/exist/directory/file.txt
```

---

## 十、移动和重命名对象 mv
`mv` 代表 move
格式：`mv 源对象路径 目标路径`
在 Linux 中，重命名也可以理解为一种移动：对象位置不变，只是更换名称。

行为规则：
1. 目标已经存在
   - 文件 → 已存在目录：移入目录
   - 目录 → 已存在目录：移入目录
   - 文件 → 已存在文件：覆盖文件（不可恢复！）
   - 目录 → 已存在文件：报错
   - 目录移入同名已存在目录：目标目录非空一般报错；目标是空目录可替换
2. 目标不存在、上级目录存在：源对象改成目标名字
3. 上级目录不存在：直接报错

```bash
# 如果目标对象路径存在（/data 目录和 exist.txt 文件都存在）
mv file.txt /data        # 将 file.txt 移动为 /data/file.txt
mv dir /data             # 将 dir/ 目录移动为 /data/dir/
mv file.txt exist.txt    # 用 file.txt 覆盖 exist.txt
mv dir exist.txt         # 报错! 不能用目录替换普通文件

# 如果目标对象不存在（但上一层目录存在）
mv file.txt /data/new.txt    # 将 file.txt 移动并重命名为 /data/new.txt
mv file.txt /data/new_dir    # 将 file.txt 移动为名为 new_dir 的文件
mv dir /data/new_dir         # 将 dir/ 移动并重命名为 /data/new_dir/
mv dir /data/new.txt         # 将 dir/ 移动为名为 new.txt 的目录

# 上级目录不存在 → 报错
mv file.txt /this/is/a/non/exist/directory/file.txt
```

---

## 十一、删除对象 rm / rmdir
⚠️ 重要提醒：Linux 没有回收站，删除后很难恢复！

### rm（remove）
- `-i`：删除前逐个询问
- `-I`：高风险场景统一询问一次
- `-f`：强制删除，不询问，对象不存在也不报错
- `-d`：删除空目录
- `-r`：递归删除，目录连同内部全部内容一起删除

### rmdir
专门删除**空目录**，目录里面有内容就会报错。

```bash
# 删除文件
rm test.txt
rm -i a.cpp b.cpp

# 删除空目录
rmdir test_dir
rmdir dir_a dir_b
rm -d test_dir

# 删除带有内容的目录
rm -r test_dir
rm -ri test_dir     # 每一个文件删除前都确认
rm -rI test_dir
rm -rf test_dir     # 强制无提示删除，谨慎使用！
```

安全注意事项：
1. 不要随意多加空格，`rm -rf /home/xxx` 空格错位会造成灾难
2. 区分 `rm -rf data` 和 `rm -rf /data`，前者是当前目录，后者是根目录下的 data
3. 和通配符、脚本变量搭配使用时风险很高，一定要仔细检查

---

## 十二、分页查看文本
### more
分页查看，只能向下翻页
- `+行号`：从指定行开始显示
- `+/字符串`：从第一次匹配该字符串的位置开始显示
快捷键：空格下一屏、Enter 下一行、q 退出

```bash
more access.log
more +100 access.log
more +/error access.log
```

### less（推荐，功能更强）
- `-N`：显示行号
- `-S`：长行不自动换行，支持左右滚动
快捷键：空格下一屏、↓/Enter 下一行、↑ 上一行、← → 横向滚动、q 退出

```bash
less access.log
less -N access.log
```

---

## 十三、查看文本头尾 head / tail
### head：查看文件头部
默认展示前 10 行，`-n` 指定行数
```bash
head access.log
head -n 100 access.log
```

### tail：查看文件尾部
默认展示最后 10 行
- `-n 行数`：指定末尾展示行数
- `-f`：持续跟踪文件尾部，文件新增内容会实时打印，适合看日志，`Ctrl + C` 退出跟踪

```bash
tail access.log
tail -n 100 access.log
tail -f access.log
```

## 十四、文本编译器
### （1）vim 编译器
#### 打开文件
要使用 vim 编辑器，首先使用 `vim [待编辑文件路径]` 打开想要编辑的文件，例如 `vim test.txt`。vim 编辑器有 3 个主要模式，打开文件后默认进入的是普通模式：

| 模式 | 主要用途 | 进入方式 |
| ---- | ---- | ---- |
| 普通模式（Normal） | 移动光标、删除、复制、粘贴等 | 启动后默认进入；按 `ESC` 返回 |
| 插入模式（Insert） | 输入和修改文本 | 普通模式下按 `i` |
| 命令模式（Command-line） | 保存、退出、查找、替换等 | 普通模式下输入 `:`（即 `SHIFT + ;`） |

在普通模式下，并不能输入和修改文本，需要先按 `i` 进入插入模式，此时左下角显示 `--INSERT--`。进入插入模式后就是熟悉的编辑方式了，键盘输入文本，回车换行，方向键和 `HOME`、`END` 移动光标位置。

#### 保存文件和退出
当完成编辑后，按 `ESC` 键退出插入模式到普通模式，此时左下角 `--INSERT--` 消失。然后输入英文冒号 `:`（即 `SHIFT + ;`）进入命令模式，此时左下角出现冒号开头的命令键入框。与保存文件相关的命令如下：
- `:w`：保存不退出
- `:wq`：保存并退出（这个常用）
- `:q`：退出，文件有未保存修改时会拒绝
- `:q!`：强制退出，文件有未保存修改时丢弃

在冒号开头的命令键入框输入命令后，按回车键执行就可以了。至此，你已经学会了 vim 最基础的使用方式，现在至少不会退出不了编辑器了。

#### 其他常用功能
有一些功能很简单且实用，在这里一并介绍了。

在普通模式时（按 `ESC` 退出到普通模式），输入 `/` 来进行搜索，输入 `/字符串` 来搜索指定字符串。然后进入命令模式（在普通模式输入 `:`），可以使用以下命令开启和跳转行号：
- `:set number`：开启行号显示
- `:行号`：跳转到指定行号

### （2）nano 编译器
#### 打开文件
要使用 `nano` 编辑器，首先使用 `nano [待编辑文件路径]` 打开想要编辑的文件，例如 `nano test.txt`；可以使用 `-l` 参数开启行号，例如 `nano -l test.txt`。

打开文件后 `nano` 编辑器会直接在底部显示常用功能的快捷键。

#### 编辑文件
`nano` 编辑器的操作逻辑很直观，打开后直接就是编辑模式，键盘输入文本，回车换行，方向键和 `HOME`、`END`、`PGUP`、`PGDN` 移动光标位置。

#### 保存文件和退出
完成编辑后，快捷键 `Ctrl + S`（老版本是 `Ctrl + O`）保存文件，然后使用 `Ctrl + X` 退出编辑器。

## 十五、通配符
### （1）任意数量任意字符 `*`
示例匹配：
- 可以被 `*.txt` 匹配
  - `file.txt`
  - `123.txt`
- 可以被 `.*.txt` 匹配
  - `.file.txt`
  - `.123.txt`
- 可以被 `checkpoint*.ckpt` 匹配
  - `checkpoint01.ckpt`
  - `checkpoint_latest.ckpt`
- 可以被 `cache*` 匹配
  - `cache.bin`
  - `cache-file.txt`

注意：默认情况下如果文件名以 `.` 开头，匹配模式也需要显式写出开头的 `.`

### （2）一个任意字符 `?`
示例匹配：
- 可以被 `?.txt` 匹配
  - `1.txt`
  - `a.txt`
- 可以被 `img_??.png` 匹配
  - `img_00.png`
  - `img_aa.png`
- 可以被 `archive.tar.gz.part?` 匹配
  - `archive.tar.gz.part1`
  - `archive.tar.gz.part9`

### （3）指定的字符 `[...]`
示例匹配：
- 可以被 `[ab].json` 匹配
  - `a.json`
  - `b.json`
- 可以被 `img_[0-9].png` 匹配
  - `img_0.png`
  - `img_9.png`
- 可以被 `[0-9a-fA-F][0-9a-fA-F]` 匹配
  - `60`
  - `1b`
  - `ef`

## 十六、重定向
重定向用于改变命令从哪里读取输入，以及把输出发送到哪里。Shell 中最常用的重定向符号有：
- 重定向输入：
  - `<`：从文件中读取标准输入（stdin）
- 重定向输出：
  - `>`：将标准输出（stdout）写入文件，原有内容会被覆盖
  - `>>`：将标准输出（stdout）追加到文件末尾
  - `2>`：将标准错误（stderr）写入文件，原有内容会被覆盖
  - `2>>`：将标准错误（stderr）追加到文件末尾

## 十七、命令连接
命令连接用于将多个命令组合在一起执行。Shell 中最常用的命令连接符号有：
- 连续执行：
  - `;`：依次执行多个命令
  - `&&`：前一个命令执行成功时，才执行后一个命令
  - `||`：前一个命令执行失败时，才执行后一个命令
- 管道符号：
  - `|`：将前一个命令的标准输出（stdout）连接到后一个命令的标准输入（stdin）

### （1）连续执行
三种连续执行符号都是从左到右执行命令，通过返回码（成功/失败）控制后续是否执行：
```bash
# ; 依次执行，不管成功失败
mkdir test; cd test; touch hello.txt

# && 依次执行，前面成功才继续，失败就断开
mkdir test && cd test && touch hello.txt

# || 前面命令失败，才执行后面
cd non-exist-dir || echo "无法进入目录"
```

### （2）管道符号 `|`
把前一个命令的标准输出交给后一个命令作为标准输入。

示例：
- `ll | head -n 50`：列出目录，只看前 50 行
- `cat access.log | head -n 50 | tail -n 25`：查看 access.log 的第 26～50 行

特点：所有命令同时启动，流式传递输出；中间命令报错退出，后续命令不会停止，只是收不到输入。

### （3）优先级
优先级：`|` > `&&` = `||` > `;`
`&&` 和 `||` 同级，从左向右结合。

建议：不要把多个连接符混写在一起，复杂逻辑写脚本更清晰。

## 十八、变量
使用变量临时储存数据，便于数据复用。Shell 变量常见写法：
- `=`：为变量赋值
- `$变量名` 或 `${变量名}`：读取变量的值

### （1）设置变量
Bash 直接 `变量名=值` 创建变量，示例：`os=linux`
⚠️ `=` 两侧**不能加空格**，`os = linux` 会被当成执行 `os` 命令。

变量名规则：由字母、数字、下划线组成，**不能以数字开头**
- ✅ 正确：`name=Linux`、`user_name=ChrisKim`、`version2=Ubuntu`
- ❌ 错误：`2version=Ubuntu`

### （2）读取变量
变量前加 `$` 取值：`echo $os`
- 只有读取的时候才加 `$`，赋值、删除不用
- `${变量名}` 用于和其他字符串拼接，划分边界：`echo ${os}system`，输出 `linuxsystem`

### （3）删除变量
`unset 变量名`，例：`unset os`

## 十九、引号
### （1）单引号
单引号内内容原样输出，变量、特殊符号都不会解析。
- `echo '*.txt'` → 直接输出 `*.txt`，不会匹配文件
- `echo 'this is ${os} system'` → 原样输出 `this is ${os} system`，不解析变量

### （2）双引号
大部分特殊符号原样保留，**变量会正常展开**。
- `echo "*.txt"` → 输出 `*.txt`
- `echo "$os"` → 输出变量 `os` 的值
- `echo "this is ${os} system"` → 输出 `this is linux system`

### 重要建议
变量使用时，推荐用双引号包起来 `"$path"`。
如果变量值包含空格，不加双引号会被分割成多个参数，引发错误（例如 `rm` 误删别的文件）。
- `rm -rf $path`：路径带空格，会被拆开
- `rm -rf "$path"`：把整条路径当成一个整体，安全

## 二十、转义
想让特殊符号按字面本身含义使用，可以用反斜杠 `\` 转义。
- 创建名字叫 `*.txt` 的文件：`touch \*.txt`
- 删除这个文件：`rm \*.txt`（不加 `\` 会删除全部 txt 文件）
- 转义空格，创建带空格目录：`mkdir My\ File`

引号同样可以实现转义效果。

### 二十一、用户查询命令
- `whoami`：查看当前用户名
- `id`：查看当前用户完整信息
- `groups`：查看当前用户所属用户组

### 二十二、用户管理相关命令
1. **`passwd`**：修改密码
   - 不加用户名：修改自己密码
   - 加用户名：修改他人密码（需要权限）
2. **`su`（switch user）**：切换用户
   - `su 用户名`：切换用户，需要目标用户密码；root 可直接切
   - `su -` / `su -l`：登录式 shell 切换（加载环境变量）
3. **`sudo`（superuser do）**：借用 root 权限执行命令
   - 前提：当前用户在 sudo 配置里有授权
   - `sudo 命令`：root 帮你执行这条命令
   - `sudo -i`：直接进入 root 的 shell；`exit` 返回普通用户

### 二十三、`chown` 修改所有者、所属组
格式：`chown [所有者][:组] 目标`
- `chown alice test.txt`：所有者改为 alice，组不变
- `chown alice:stu test.txt`：所有者 alice，组 stu
- `chown :stu test.txt`：只改组为 stu
- `-R`：递归，目录连同内部全部文件一起修改

### 二十四、权限字符串结构 `-rwxrwxrwx`
- 第 0 位：文件类型（`-`普通文件，`d`目录）
- 1～3：所有者 user 权限
- 4～6：所属组 group 权限
- 7～9：其他用户 others 权限
- `r` 读、`w` 写、`x` 执行、`-` 无权限

> 文件 vs 目录权限含义不一样
> - 文件：r 读内容｜w 修改内容｜x 运行文件
> - 目录：r 列出目录内容｜w 创建/删除/改名里面文件｜x **进入目录**（目录必须有 x 才能访问，路径任意一层缺 x 就进不去）

### 二十五、`chmod` 修改权限
两种写法：数字、字母（这里是数字形式）
规则：`r=4，w=2，x=1`，相加得到一位数字，三位依次对应 user、group、others
- `---` → 0
- `--x` → 1
- `-w-` → 2
- `-wx` → 3
- `r--` → 4
- `r-x` → 5
- `rw-` → 6
- `rwx` → 7

常用例子：
- `777` → `rwxrwxrwx`
- `755` → `rwxr-xr-x`
- `644` → `rw-r--r--`
- `600` → `rw-------`

示例：
```bash
chmod 777 dir/
chmod 755 -R dir/
chmod 644 a.md
chmod 600 privkey
```

#### 补充：chmod 字母形式权限
适合增减权限
1. 用户类别
   - `u`：所有者
   - `g`：所属组
   - `o`：其他用户
   - `a`：所有用户
2. 操作符号
   - `+`：增加权限
   - `-`：移除权限
   - `=`：直接设置权限
3. 权限位
   - `r`：读取
   - `w`：写入
   - `x`：执行

示例：
```bash
chmod u+x main          # 给 main 的所有者添加执行权限
chmod a-x main          # 移除所有人的执行权限
chmod u=rwx,g=rw,o=rw main
```

常用八进制权限表
| 权限组合 | 八进制 | 场景 |
| ---- | ---- | ---- |
| rwxrwxrwx | 777 | 全开，危险 |
| rwxr-xr-x | 755 | 目录、可执行程序 |
| rwx------ | 700 | 私密目录 |
| rw-r--r-- | 644 | 普通文件 |
| rw------- | 600 | 私密文件 |

### 二十六、Ubuntu apt 软件包管理（安装大多需要 sudo 特权）
1. 更新软件源索引
```bash
sudo apt update
```
2. 安装
```bash
sudo apt install curl        # 手动确认
sudo apt install curl -y     # 自动确认
sudo apt install curl wget htop
```
3. 搜索包
```bash
apt search openjdk
```
4. 升级全部软件
```bash
sudo apt upgrade
```
5. 查看已安装
```bash
apt list --installed
```
6. 卸载
```bash
sudo apt remove 包名     # 保留配置
sudo apt purge 包名      # 卸载+清除配置
```
7. 清理孤立依赖
```bash
sudo apt autoremove
```
