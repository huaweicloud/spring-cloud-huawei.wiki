# 背景介绍
Seata作为一款优秀的分布式事务解决方案，Seata也支持很多注册中心和配置中心，但目前Seata还不支持cse，对应的[PR](https://github.com/seata/seata/pull/4513)已经提交到Seata社区，也可以通过源码构建[Seata源码](https://github.com/zhaozw/seata/tree/servicecomb6)体验一下[demo](https://github.com/zhaozw/spring-cloud-huawei-samples/tree/seata/seata).
# demo设计
demo还是继续按照gateway consumer provider的架构，provider有3个，producer-order，producer-storage和producer-account。
场景介绍，consumer通过producer-order下订单，producer-order通过producer-storage减库存，producer-order通过producer-account更新用户余额，consumer提供两个接口，一个是可以正常调用的，一个是调用过程中发生异常，然后触发回滚的。如果想体验demo，需要按照demo的readme操作。
# 开发过程
首先添加依赖
在pom.xml文件的dependencyManagement里面
增加Seata依赖
```
      </dependency>
            <dependency>
                <groupId>io.seata</groupId>
                <artifactId>seata-spring-boot-starter</artifactId>
                <version>${seata.version}</version>
            </dependency>
            <dependency>
                <groupId>com.alibaba</groupId>
                <artifactId>druid-spring-boot-starter</artifactId>
                <version>${druid-spring-boot-starter.version}</version>
            </dependency>
            <dependency>
                <groupId>com.alibaba.cloud</groupId>
                <artifactId>spring-cloud-starter-alibaba-seata</artifactId>
                <version>${seata-alibaba-starter.version}</version>
            </dependency>
```
增加mysql和mybatis依赖
```
            <dependency>
                <groupId>mysql</groupId>
                <artifactId>mysql-connector-java</artifactId>
                <version>${mysql.version}</version>
            </dependency>
            <dependency>
                <groupId>org.mybatis.spring.boot</groupId>
                <artifactId>mybatis-spring-boot-starter</artifactId>
                <version>${mybatis.spring.boot.version}</version>
                <exclusions>
                    <exclusion>
                        <groupId>org.springframework.boot</groupId>
                        <artifactId>spring-boot-starter</artifactId>
                    </exclusion>
                </exclusions>
            </dependency>
```
在provider(依赖Seata的项目)的pom.xml文件的dependencies节点下添加
```
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-jdbc</artifactId>
        </dependency>
        <dependency>
            <groupId>org.mybatis.spring.boot</groupId>
            <artifactId>mybatis-spring-boot-starter</artifactId>
        </dependency>
        <dependency>
            <groupId>io.seata</groupId>
            <artifactId>seata-spring-boot-starter</artifactId>
        </dependency>
        <dependency>
            <groupId>com.alibaba.cloud</groupId>
            <artifactId>spring-cloud-starter-alibaba-seata</artifactId>
        </dependency>
        <dependency>
            <groupId>mysql</groupId>
            <artifactId>mysql-connector-java</artifactId>
        </dependency>
        <dependency>
            <groupId>com.alibaba</groupId>
            <artifactId>druid-spring-boot-starter</artifactId>
        </dependency>
```
依赖添加好之后，还需要修改java代码，只需在需要分布式事务的方法前加上如下注解即可
```
@GlobalTransactional(rollbackFor = Exception.class)
```
GlobalTransactional的相关参数设置可以参考官方文档或者[samples](https://github.com/seata/seata-samples)，示例中的订单也是根据官方的示例移植过来的。
# 运行效果
对数据库进行查询，获取相关数据，执行订单操作，无论是否回滚再次执行数据库操作，正常情况下数据应该有变化，回滚情况下数据应该不变.
错误请求 http://localhost:9090/createRollbackOrder
```
{
    "before": {
        "account": {
            "id": 1,
            "residue": 10000,
            "total": 10000,
            "used": 0
        },
        "storage": {
            "id": 1,
            "residue": 1000,
            "total": 1000,
            "used": 0
        }
    },
    "after": {
        "account": {
            "id": 1,
            "residue": 10000,
            "total": 10000,
            "used": 0
        },
        "storage": {
            "id": 1,
            "residue": 1000,
            "total": 1000,
            "used": 0
        }
    }
}
```
正常请求 http://localhost:9090/createSuccessOrder
```
{
    "before": {
        "account": {
            "id": 1,
            "residue": 10000,
            "total": 10000,
            "used": 0
        },
        "storage": {
            "id": 1,
            "residue": 1000,
            "total": 1000,
            "used": 0
        }
    },
    "after": {
        "account": {
            "id": 1,
            "residue": 9800,
            "total": 10000,
            "used": 200
        },
        "storage": {
            "id": 1,
            "residue": 990,
            "total": 1000,
            "used": 10
        }
    }
}
```
