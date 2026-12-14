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
