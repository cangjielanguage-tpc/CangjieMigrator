# CangjieMigrator

## 工具简介

本工具是仓颉语言api升级工具，提供自动升级老版本到新版本的api变更功能。

注：工具无法支持所有不兼容变更一键升级，因此无法保证升级后编译一定可以通过，部分不兼容变更需要开发者手动修改。

## 使用要求

* 支持平台：
	- windows x64 cjnative
    - linux x64 cjnative
  	- linux aarch64 cjnative
    - mac aarch64 cjnative

* 支持升级版本：0.53.18

### 单文件升级

需要该文件可以在源版本cjc编译通过

### 标准cjpm工程升级

需要工程完整，能够在源版本使用cjpm build命令构建成功。
工具拥有文件保护，不会升级cjpm工程引用的超出工程目录范围外的文件，防止误修改用户计算机文件。

### 标准5.0.13 deveco工程升级

需要在本地完成升级，要求工程完整，在deveco 5.0.13平台完整构建一次，生成日志.hvigor/outputs/build-logs/build.log包含所使用cjpm构建命令和环境变量。
工具拥有文件保护，不会升级deveco工程引用的超出工程目录范围外的文件，防止误修改用户计算机文件。

* 运行环境：0.53.18版本cangjie-sdk（deveco工程需要所使用5.0cangjie插件对应的cangjie-sdk），并执行`source envsetup.sh`设置依赖cangjie-sdk的环境变量

## 使用方法

升级文件命令`cjm <input-file> [-o <output-file>]`\
升级cjpm工程命令`cjm <input-project-dir> [-o <output-project-dir>]`\
升级deveco工程命令`cjm <input-project-dir>`（deveco工程不能指定输出位置）\
因当前只支持一个版本，`-s`和`-t`参数无需指定。\
注：如果升级后看到如下信息：\
`Some std packages used in the project have been moved to stdx. Please download and add a reference to stdx.`\
代表代码里使用的部分std功能转移到了扩展库stdx里，您需要下载并添加对stdx的依赖。

#### 操作参数

* -s 指定源版本（当前无需指定），缺省为`earliest`。当前支持`earliest`或`0.53.18`，其中`earliest = 0.53.18`。
* -t 指定目标版本（当前无需指定），缺省为`latest`。当前支持`latest`。
* -o 指定输出位置，缺省为与输入相同，即原地进行升级。

#### 辅助参数

* -h 打印帮助

## 支持范围

### 包变更升级

* 从`std.os.process`变更为`std.process`
* 从`std.os.posix`变更为`std.posix`
* 从`std.socket`变更为`std.net`
* 从`std.format`变更为`std.convert`
* 从`std.console`变更为`std.env`
* 从`compress`变更为`stdx.compress`（需添加stdx）
* 从`crypto`变更为`stdx.crypto`（需添加stdx）
* 从`encoding`变更为`stdx.encoding`（需添加stdx）
* 从`fuzz`变更为`stdx.fuzz`（需添加stdx）
* 从`log`变更为`stdx.log`（需添加stdx）
* 从`net`变更为`stdx.net`（需添加stdx）
* 从`serialization`变更为`stdx.serialization`（需添加stdx）

注意事项：
* 除以上变更外，任何情况工具都不会变更`import xxx.xx.*`即ImportAll语句
* 除以上变更外，若某import语句所引入内容并未实际使用，工具不会变更该语句
* import语句涉及范围内的注释和空行不会被保留
* import语句涉及范围内换行符如果和系统不匹配，会被替换为系统换行符（Windows: `\r\n` Linux\Mac: `\n`）
* 不支持如`import std.sort` `std.sort`是一个包名，通过`sort.stableSort`方式调用的升级。
* 不支持如`import std.{math.*, collection.*}`等将'*'符号用于多import的语句，会导致运行错误

### 代码变更升级

请参考表格`Update.md`的`支持情况`列。
其中`天然支持`表示无需升级即支持新版本的变更；
`支持`表示工具当前支持升级的特性；
`不支持`表示工具当前不支持升级的特性，需手动升级。\

### 变更结果

除正常替换外，少数工具不支持的场景会引入`@CangjieMigrator`字样标识的注释，用户需要手动按照注释提示处理对应的问题。

以下场景工具暂不支持：
* 由于宏在编译后会丢失原位置信息，使用宏包裹的语句（含使用宏的类、结构体、接口、枚举和函数）范围内，工具无法保证升级。
* 所有被删除且无替代方案的不支持工具升级不包含在表格内。
* 不支持传入元素匹配Array类型的函数参数作为可变参数的函数的升级。
* 不支持`?.`运算符涉及的调用表达式的升级。
