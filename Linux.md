# GitHub和Git使用介绍
**www.github.com** ，*集项目托管 开源 分享 协作开发于一体的网站*
* Github网站要素
	* explore 搜索标签
	* Topics 按类别查找对应内容快
	* Trending 推荐
	* 绝对查询（按关键查询）
	* 按查询标识
	* C++ tutorial（资料）
	* socket sample （样本）
	
Git 分布式版本控制软件
* Git三要素
	* 仓库
	 是用户的项目管理单位，一般每个项目创建一个仓库，一个用户可以有多个仓库
	 *code* 存储工程数据，包含源代码，配置文件，资源文件等
	 *LICESEN*：GPL3.0,  APACHE2.0,  MIT 给用户最大的使用权限
    * 分支
	  是资源存储单位，直接存储项目的代码资源，文件资源，配置数据等，每个仓库有多个分支，但是默认有自带Master主分支
	  如果本地主分支与云端主分支同名上传会合并替换，不同名就在云端创建新分支保存上面内容
    * 提交
     用户的每一次提交都有一次提交记录，开发者可以方便地根据提交记录回溯到任意时刻的修改代码
![将本地内容传到云端仓库](https://imgloc.com/image/7qwtwh)
1.设备认证，生成设备信息和加密信息，并复制粘贴到网络中，让对应的账号认识此设备，允许此设备上传并修改内容
```
git init #创建本地仓库，后续的所有操作都是在仓库位置有master标识
git config --list #查看所有git配置信息
git config --global user.name “your account”
git config --global user.email “email”
ssh-keygen -t rsa -C "email" #查询密文
ssh -T git@github.com #如果显示 Hi 用户名，表示成功
```
2.为目标仓库创建别名，后续向指定的仓库中上传内容
```
git remote add origin"仓库的ssh地址" #建别名
git remote remove origin #删除别名
```
### 上传数据的命令 文件/文件夹
```
git add filename or dir #将数据添加到缓冲区
git commit -m "提交说明" #将缓冲区的数据提交到本地仓库
git push origin master #将本地分支上传至云端origin
git status #查看缓冲区状态
git rm filename #从本地彻底删除，从云端删除还要commit和push
git restore filename #没有彻底删除可恢复
git pull origin master #拉取仓库分支（协作开发使用）
git clone "开源项目的https地址" #下载开源工程代码
```
