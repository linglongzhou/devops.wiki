  core-site.xml配置
knox是一种用户代理程序，集群授权给knox后，它才能代理用户请求。通过修改hadoop的核心配置文件core-site.xml中相关参数来授权给knox代理用户请求的权限。
core-site.xml在文件系统中的位置是/etc/hadoop/conf，通过Ambari修改core-site.xml更方便。在Ambari中前往Service -> HDFS -> Configs -> Advanced -> Custom core-site，修改用hadoop.proxyuser.knox.hosts和hadoop.proxyuser.knox.groups参数：

<property>
    <name>hadoop.proxyuser.knox.groups</name>
    <value>users</value>
</property>
<property>
    <name>hadoop.proxyuser.knox.hosts</name>
    <value>FQDN_OF_KNOX_HOST</value>
</property>
在测试中FQDN_OF_KNOX_HOST被替换为u1401.ambari.apache.org，也就是安装knox网关的虚拟机。把users修改成了*，即允许knox代理（仿冒）所有用户组的用户。

