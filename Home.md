Welcome to the HoshinoBot-Plugins wiki!
PS：所有功能均只在了windows上测试过(懒得弄Linux

# RSS功能
移植自[ELF_RSS](https://github.com/Quan666/ELF_RSS)，具体使用说明前往源项目查看<br>
将RSS文件夹直接复制到HoshinoBot的modules文件夹内<br>
使用需修改config文件夹内的__bot__.py<br>
将config_example的实例配置文件内的有关RSS的内容复制到自己的正在使用的实例配置文件中<br>
大概就是#------RSS------开头和结尾的部分，还有在MODULES_ON里加上modules文件夹内的rss文件夹的名字

# Custom
### 不需要使用到的文件自行删掉(<br>
- **antiQQMINIAPP.py

  > 解析B站的小程序

- **music.py

  > QQ音乐点歌，抄的[MyNoneBot](https://github.com/abc1763613206/MyNoneBot)

- **manage_group.py

  > 群管理，查看群列表和退群，具体使用看group -h

- **nbnhhsh.py

  > [能不能好好说话](https://lab.magiconch.com/nbnhhsh/)，常用网络用语缩写释义

  > 使用'sx', '缩写', 'zy', '转义', 'nhnhhsh'其中一个前缀加上需要转义的内容，或直接@bot输入需要转义的内容

- **custom_chat.py

  > 一些自定义回复
