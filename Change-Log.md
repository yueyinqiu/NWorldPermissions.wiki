It is recorded after the version '3.1.0' (and 'Pre' versions may not work well).

This page will be wrote in Chinese. You can find the English version in [RELEASES](https://github.com/yueyinqiu/NWorldPermissions/releases).

3.1.1_Pre
- 可能支持更低版本。

3.1.1
- 已测试可以支持更低版本（1.12.2（Mohist）），仅从测试版转为正式版。

3.1.2_Pre1
- 针对必定是玩家触发的内容，提示时统一使用DisplayName；若有可能由其他触发，提示时统一使用Name；
- 支持使用&代替§；
- 为默认的 language.yml 添加了颜色，并修正了部分内容。

3.1.2_Pre2
- 修改 language.yml 结构；
- 增加记录 position 的功能（为以后的其他功能做准备）；
- 允许只记录离线玩家信息，而不启用上线传送。

3.1.2_Pre3
- 指令语法完全重构，修改指令别名，权限结构完全改变；
- 完全改变 language.yml 结构，不再提供过程性的帮助，并改名 messages.yml ；
- 添加移除 position 的功能；
- 在线/离线玩家传送需使用 position ，而不是传送到站立位置。

4.0.0
- 修复测试版出现的 bug ；
- 不提供简中版本。

4.0.1
- 修正 messages.yml ，并提供简中版本。

4.0.2
- 自动检查更新；
- 完善 plugin.yml ；
- 将原来的出现 Exception 时的 warning 改为 printStackTrace ；
- 在 messages.yml 损坏时，将不再给玩家提示，转而记录一个 severe ；
- 可以通过设置 messages.yml 中的某项为空串，指定其不提示消息（原来会有一个空行）；
- 发现了一个 bug ，并修复了。

即将到来
-  messages.yml 错误提示修正。