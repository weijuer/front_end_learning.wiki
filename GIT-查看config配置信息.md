config 配置有system级别 global（用户级别） 和local（当前仓库）三个 设置先从system-》global-》local  底层配置会覆盖顶层配置 分别使用--system/global/local 可以定位到配置文件

查看系统config

```
git config --system --list
```
　　

查看当前用户（global）配置

```
git config --global  --list
```
 
查看当前仓库配置信息

```
git config --local  --list
```

## Git全局配置和单个仓库的用户名邮箱配置

Git全局配置
```
git config –-global user.name "github’s Name"

git config –-global user.email "github@xx.com"
```

单个仓库 `--local`可带可不带
```
git config user.name “your Name”

git config user.email “gitlab@xx.com”
```

去掉已经托管的文件或目录（xxxx为目录或文件名），然后提交即可
```
git rm -r --cached "xxxx"
```

清除本地无用远程分支
```bash
git remote prune origin
```
