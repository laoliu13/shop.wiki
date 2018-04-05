# commit规范
1. 在项目根目录执行`npm install -D commitizen cz-conventional-changelog`
2. 在package.json中填入
```
"script": {
    ...,
    "commit": "git-cz",
},
"config": {
    "commitizen": {
      "path": "node_modules/cz-conventional-changelog"
    }
}
```
# 根据commit生成CHANAGELOG.md
1. 项目根目录执行`npm i -S standard-version`
```
"scirpt": {
    ...,
    "release": "standard-version"
}
```