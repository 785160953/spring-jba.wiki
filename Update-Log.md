
###  **2018-12-16**
1. 更新到：1.5.0版本；
2. 增加：@Table属性增加-表创建、修改的顺序，是否忽略不处理
3. 修正：更新表结构default默认值的问题
4. 优化：更新表结构策略。

###  **2018-08-06**
1. 更新到：1.1.9版本；
2. 增加：对java.sql.Time/java.sql.TimeStamp的支持；
3. 修正：queryCount（sql，Object）时的sql出问题；

###  **2018-05-04**
1. 更新到：1.1.4-beta版本；
2. 修正：mysql判断表是否存在错误的问题
3. 增加：JbaTemplate对多数据源的支持n,增加 -> new JbaTemplate(DruidDataSource dataSource) 构造方法

###  **2018-05-02** 

1. 新增：Boolean&boolean对应数据库 -> tinyint类型
2. 新增：java类型-枚举，能够插入数据库

###  **2018-04-23**
1. 增加：表注释字段 
2. 修正：支持主键guid的生成，长度设置为32
3. 修正：支持多个字段为GUID生成策略
4. 修正：getAllFields过滤掉final&static的字段
5. 增加配置：spring.jba.debugger=false
6. 增加配置：spring.jba.mode=NONE/ALL/CREATE/UPDATE