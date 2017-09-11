Homebrew 是最初由 Max Howell 用 Ruby 写的 OS X 软件管理系统，其代码开源在 GitHub 上。

Homebrew 给自己贴了个一句话简介：The missing package manager for OS X。翻译过来成中文就是：寻它千百度的软件包管理器。名副其实地是，Homebrew 真的很好用。安装、升级、卸载等操作，在 Homebrew 的生态下，都只需要一条命令就可以了。并且 Homebrew 会自动为你解决软件包的依赖问题。

```bash
brew create http://7xls9k.dl1.z0.glb.clouddn.com/tale-cli-0.0.1.tar.gz
```

修改install部分

```bash
bin.install "tale-cli"
```

本地执行 `brew install tale-cli`

### 让其他人看到

创建 github tale => https://github.com/otale/homebrew-tap

### 完整安装

```bash
brew tap otale/tap && brew install tale-cli
```
