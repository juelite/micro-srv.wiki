## 获取服务进行缓存

```go
    //初始化服务变量
    var service []*consul.CatalogService
    //获取缓存句柄
    bt, err := GetCacheClient()
    //服务缓存名称
    key := "service_" + name
    //获取缓存
    val := bt.Get(key)
    //如果取到缓存则解析并返回，否则去consul获取服务并缓存
    if err == nil && val != nil  {
        //将获取的值解析到服务变量
        json.Unmarshal(val.([]byte), &service)
    } else {
        //consul配置
        config := consul.Config{
            Address:"",
            Token:"",
        }
        //获取consul链接客户端
        client, err := consul.NewClient(&config)//非默认情况下需要设置实际的参数
        if err != nil {
            fmt.Printf("can not connect: %v", err.Error())
        }
        //从consul中拿到指定服务名的服务
        service, _, err = client.Catalog().Service(name, "", nil)
        //写入缓存
        s_c, _ := json.Marshal(service)
        bt.Put(key, s_c, 100 * time.Second)
    }
    if err != nil {
        fmt.Printf("can not find services: %v", err.Error())
        return nil, err
    }
    return service, nil
```

## 使用连接池

```go
    //service变量来自上面的方法 类型为 []*consul.CatalogService
    //初始化链接句柄
    var conn *grpc.ClientConn
    //多服务端时遍历链接直到成功（可以考虑从其中随机取一个，失败再取下一个，做简单负载）
    for _, v := range service  {
        //拼装服务地址
        addr := fmt.Sprintf("%s:%d", v.ServiceAddress, v.ServicePort)
        //获取连接池
        pool := grpcp.New(func(addr string) (*grpc.ClientConn, error) {
            return grpc.Dial(
                addr,
                grpc.WithInsecure(),
            )
        })
        //从连接池中获得连接
        conn, err = pool.GetConn(addr)
        //当链接句柄拿到，跳出，返回链接句柄
        if err == nil {
            break
        }
    }
    return conn, err
```
