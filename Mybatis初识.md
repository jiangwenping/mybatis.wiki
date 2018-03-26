* 一. Mybatis是什么?
   它是一款优秀的持久层框架，它支持定制化 SQL、存储过程以及高级映射。MyBatis 避免了几乎所有的 JDBC 代码和手动设置参数以及获取结果集。MyBatis 可以使用简单的 XML 或注解来配置和映射原生信息，将接口和 Java 的 POJOs(Plain Old Java Objects,普通的 Java对象)映射成数据库中的记录.
* 二. MyBatis源码结构
   ### ## ## ## ### 主要有 annotations包:mybatis为了简化开发,不适用配置文件而开发的一些注解(select insert 等)
### ## ## ## ###           binding包:   只要是mapper接口的封装 绑定,mapper接口的代理对象生成,
### ## ## ## ###           builder包:   接口上注解的解析封装,xml的解析,MappedStatement对象的封装
### ## ## ## ###           cache包:     定义缓存接口,以及mybatis提供几种默认的缓存策略.
### ## ## ## ###           cursor包:    操作结果数据集的默认实现
### ## ## ## ###           datasource包:数据源工厂,以及三种默认的实现方式(jndi pooled unpooled)
### ## ## ## ###           exceptions包:定义异常类型
### ## ## ## ###           executor包:  MyBatis执行器，是MyBatis 调度的核心，负责SQL语句的生成和查询缓存的维护
### ## ## ## ###           jdbc包:      执行数据库脚本的工具包 
### ## ## ## ###           logging包:   mybatis日志工具包
### ## ## ## ###           mapping包:   sql映射以及参数的映射
### ## ## ## ###           parsing包:   xml节点解析工具类
### ## ## ## ###           plugin包:    mybatis插件开发扩展类
### ## ## ## ###           session包:   mysql数据库会话管理(重点)
### ## ## ## ###           transaction包:处理mysql事务管理的包 
