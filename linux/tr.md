# Linux：tr，逐字符替换和删除

```bash
echo "hello world" | tr 'a-z' 'A-Z'     # HELLO WORLD
echo "a,b,c" | tr ',' '\n'              # 逗号换行，逐个输出
echo "a1b2c3" | tr -d '0-9'             # abc，删掉数字
echo "a    b     c" | tr -s ' '        # a b c，压缩连续空格
echo "hello" | tr -dc 'a-z\n'           # 只保留小写字母和换行
```

- tr 按字符集映射，不是字符串替换；替换整串用 sed。
- `-d` 删除，`-s` 压缩重复，`-c` 取补集，三个可以组合。
- 处理 Windows 换行：`tr -d '\r' < file.txt`。
