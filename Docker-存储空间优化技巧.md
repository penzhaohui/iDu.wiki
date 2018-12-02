### 修改Docker镜像存储位置

1. 停止 Docker

```
service docker stop
```

2. 备份


```
tar -zcC /var/lib/docker > /mnt/var_lib_docker-backup-$(date + %s).tar.gz
```

3. 迁移/var/lib/docker目录到mnt 目录下

```
mv /var/lib/docker /data/docker
```

4. 建个 symlink


```
ln -s /mnt/docker /var/lib/docker
```

5. 确认文件夹类型为symlink 类型


```
ls /var/lib/docker
```

6) 启动 docker


```
systemctl daemon-reload
systemctl restart docker
systemctl enable docker
```


### 调整Docker存储空间大小
1. 停止 Docker

```
service docker stop
```

2. 使用命令使在daemon环境下运行docker
```
docker -d
```

3. 修改池空间大小
```
dd if=/dev/zero of=/var/lib/docker/devicemapper/devicemapper/data bs=1G count=0 seek=1000
dd if=/dev/zero of=/var/lib/docker/devicemapper/devicemapper/metadata bs=1G count=0 seek=10
```

4. 启动 docker

```
systemctl daemon-reload
systemctl restart docker
systemctl enable docker
```

5. 检查修改后的结果

```
docker info
```

### 参考资料
1. [**docker容器存放目录磁盘空间满了**](https://blog.csdn.net/niu_hao/article/details/78873076)
2. [**Docker: 如何修改 Docker 的镜像存储位置**](https://www.cnblogs.com/csharpsharper/p/5685263.html)
3. [**Docker修改空间大小**](https://www.cnblogs.com/HD/p/4807088.html)
4. [**docker主机出现硬盘空间不足的处理办法**](https://blog.csdn.net/itanger/article/details/78803308)
5. [**docker批量删除容器、镜像**](https://www.cnblogs.com/yanyouqiang/p/8301856.html)
