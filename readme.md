# 执行初始化命令
redis-cli -a 123456 --cluster create \
172.22.0.2:6379 172.22.0.3:6379 172.22.0.4:6379 \
172.22.0.5:6379 172.22.0.6:6379 172.22.0.7:6379 \
--cluster-replicas 1


# 进入集群模式的 Redis 客户端
redis-cli -a 123456 -c -p 7001



docker exec -it redis-7001 redis-cli -a 123456 cluster nodes

# 2. 重启单个节点
docker restart redis-7001

# 3. 重启所有节点
docker-compose restart

# 4. 查看集群健康状态
docker exec -it redis-7001 redis-cli -a 123456 cluster info

# 5. 模拟主节点故障（测试自动故障转移）
docker stop redis-7002  # 停止主节点 7002
# 等待 10 秒后查看节点状态，会发现对应的从节点（7007）升级为主节点
docker exec -it redis-7001 redis-cli -a 123456 cluster nodes