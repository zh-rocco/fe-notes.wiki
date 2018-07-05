## 背景

使用 Sourcetree 贮藏工作现场后，误删了这个 stash

## 恢复方法

Google 一通，找到：

- [恢复误删除的git stash记录 (how to retrieve a deleted git stash)](https://blog.csdn.net/hierophantzw/article/details/52163823)
- [恢复被删除的Git stash记录](https://www.jianshu.com/p/ae1987efec61)

## 恢复步骤

### 第一步：`git fsck --unreachable`

[git-fsck 文档](https://git-scm.com/docs/git-fsck)

查找所有的 unreachable 记录

### 第二步：`git show <sha>`

其中 sha 是记录的 key（如下面的：bb3cc162df1270fcabac0dec53effc8166b9563b）

#### 1. 命令行中 drop：

```bash
$ git stash drop
Dropped refs/stash@{0} (bb3cc162df1270fcabac0dec53effc8166b9563b)
```

#### 2. Sourcetree 中 drop：

使用 Sourcetree 删除时，我们是不知道 sha 的，此时回到第一步 `git fsck --unreachable`

查找所有的 unreachable 记录，例如：

```bash
$ git fsck --unreachable

Checking object directories: 100% (256/256), done.
Checking objects: 100% (3730/3730), done.
unreachable tree 3f80ada1c908812f125a5869ca7f77429e42a8c8
unreachable tree 7a409b8150ff5533ab4d22ebfbec520d4ce0bf7d
unreachable blob 8600c5b5609fbb541a2aa492d4eb4ed72c1e43a0
unreachable blob ee006fdb6554149a9f6aa6c3ef3d21853292b44f
unreachable blob b0c14ad2a35149815261ade2f89f3cf8e9fa096c
unreachable blob 57c221b28812aec98f2c44ee226ae75325ef28f3
unreachable blob 2783aa80d2dcdb51ac8cfe2f0cdbfd813ac6bc15
unreachable blob 65439852e70c0649d605a8452d79b4e16d40dada
unreachable blob 4b0472cf3317cbe8a476abd35ead1db1f791ebb7
unreachable tree c8c4ae2a9580bf788b39bf9ad770cc50cdeec734
unreachable tree 178594b9b22143860b6894377bc72b5c0ecbf6ea
unreachable tree 2a45ce0eb08dac0efe095b65eb9e98e3b1e26625
unreachable commit 49863934d99402979b2f43abd77b05e5a19780f2
```

对所有 **unreachable commit** 开头的记录，依次执行 `git show <sha>`，查看是否为误删的提交，例如：

```bash
$ git show bb3cc162df1270fcabac0dec53effc8166b9563b

commit bb3cc162df1270fcabac0dec53effc8166b9563b
Merge: 2800dc1 d7625d4
Author: *** <***@***.com>
Date:   Thu Jul 5 11:43:10 2018 +0800

    WIP on dev: 2800dc1 style(pc): 样式修改

diff --cc src/common/filters/index.js
index ac9ea48,ac9ea48..1f72657
--- a/src/common/filters/index.js
+++ b/src/common/filters/index.js
@@@ -1,5 -1,5 +1,3 @@@
  import currency from './currency'
  
--export default {
--  currency
--}
++export default { currency }
```

### 第三步：`git stash apply <sha>`

找到误删的 stash 后，使用 `git stash apply <sha>` 即可恢复