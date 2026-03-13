# Mybatisplus - Plugins

---

## 分页插件 | MyBatis-Plus

**URL:** https://baomidou.com/plugins/pagination/

**Contents:**
- 分页插件
- 支持的数据库
- 配置方法
- 属性介绍
- 自定义 Mapper 方法中使用分页
- 其他注意事项
- Page 类

MyBatis-Plus 的分页插件 PaginationInnerInterceptor 提供了强大的分页功能，支持多种数据库，使得分页查询变得简单高效。

于 v3.5.9 起，PaginationInnerInterceptor 已分离出来。如需使用，则需单独引入 mybatis-plus-jsqlparser 依赖 ， 具体请查看 安装 一章。

PaginationInnerInterceptor 支持广泛的数据库，包括但不限于：

如果你需要支持的数据库不在列表中，可以通过 Pull Request 请求添加。

在 Spring Boot 项目中，你可以通过 Java 配置来添加分页插件：

PaginationInnerInterceptor 提供了以下属性来定制分页行为：

你可以通过以下方式在 Mapper 方法中使用分页：

如果返回类型是 IPage，则入参的 IPage 不能为 null。如果想临时不分页，可以在初始化 IPage 时 size 参数传入小于 0 的值。 如果返回类型是 List，则入参的 IPage 可以为 null，但需要手动设置入参的 IPage.setRecords(返回的 List)。 如果 XML 需要从 page 里取值，需要使用 page.属性 获取。

Page 类继承了 IPage 类，实现了简单分页模型。如果你需要实现自己的分页模型，可以继承 Page 类或实现 IPage 类。

通过这些配置和使用方法，你可以轻松地在 MyBatis-Plus 中实现分页查询，提高应用的性能和用户体验。

**Examples:**

Example 1 (java):
```java
@Configuration
@MapperScan("scan.your.mapper.package")
public class MybatisPlusConfig {
    /**
     * 添加分页插件
     */
    @Bean
    public MybatisPlusInterceptor mybatisPlusInterceptor() {
        MybatisPlusInterceptor interceptor = new MybatisPlusInterceptor();
        interceptor.addInnerInterceptor(new PaginationInnerInterceptor(DbType.MYSQL)); // 如果配置多个插件, 切记分页最后添加
        // 如果有多数据源可以不配具体类型, 否则都建议配上具体的 DbType
        return interceptor;
    }
}
```

Example 2 (java):
```java
IPage<UserVo> selectPageVo(IPage<?> page, Integer state);
// 或者自定义分页类
MyPage selectPageVo(MyPage page);
// 或者返回 List
List<UserVo> selectPageVo(IPage<UserVo> page, Integer state);
```

Example 3 (sql):
```sql
<select id="selectPageVo" resultType="xxx.xxx.xxx.UserVo">
    SELECT id,name FROM user WHERE state=#{state}
</select>
```

---

## 数据变动记录插件 | MyBatis-Plus

**URL:** https://baomidou.com/plugins/data-change-recorder/

**Contents:**
- 数据变动记录插件
- 插件简介
- 如何使用
  - 配置拦截器
  - 使用插件
- 注意事项

在数据库操作中，记录数据变动和控制操作的安全性是非常重要的。MyBatis-Plus 提供了一个数据变动记录插件 DataChangeRecorderInnerInterceptor，它能够自动记录操作日志，还支持批量更新或删除的安全阈值控制。

DataChangeRecorderInnerInterceptor 是 MyBatis-Plus 提供的一个拦截器，它可以在执行数据库操作时自动记录数据变动，并且可以根据配置的安全阈值来控制操作，比如限制一次批量更新或删除的记录数不超过 1000 条。

为了更好地理解如何使用 DataChangeRecorderInnerInterceptor，你可以参考官方提供的测试用例：

这个测试用例展示了如何使用插件进行数据变动记录和安全控制。

在你的 Spring Boot 配置类中，添加 DataChangeRecorderInnerInterceptor 到拦截器链中，并根据需要配置安全阈值：

在这个例子中，我们设置了批量更新或删除的安全阈值为 1000 条记录。

配置好插件之后，通过 MyBatis-Plus 执行操作，插件会自动记录数据变动并执行安全控制：

当执行批量更新或删除操作时，如果操作的记录数超过了配置的安全阈值，插件会抛出异常。

DataChangeRecorderInnerInterceptor 是一个强大的工具，它可以帮助你自动记录数据变动并控制操作的安全性。通过合理配置，你可以确保数据库操作的安全性和数据的完整性。记得在使用时遵循最佳实践，确保系统的安全性和稳定性。

**Examples:**

Example 1 (java):
```java
import com.baomidou.mybatisplus.extension.plugins.MybatisPlusInterceptor;
import com.baomidou.mybatisplus.extension.plugins.inner.DataChangeRecorderInnerInterceptor;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class MybatisPlusConfig {
    @Bean
    public MybatisPlusInterceptor mybatisPlusInterceptor() {
        MybatisPlusInterceptor interceptor = new MybatisPlusInterceptor();
        DataChangeRecorderInnerInterceptor dataChangeRecorderInnerInterceptor = new DataChangeRecorderInnerInterceptor();
        // 配置安全阈值，限制批量更新或删除的记录数不超过 1000 条
        dataChangeRecorderInnerInterceptor.setBatchUpdateLimit(1000).openBatchUpdateLimitation();
        interceptor.addInnerInterceptor(dataChangeRecorderInnerInterceptor);
        return interceptor;
    }
}
```

---

## 插件主体 | MyBatis-Plus

**URL:** https://baomidou.com/plugins/

**Contents:**
- 插件主体
- MybatisPlusInterceptor 概览
  - 属性
  - InnerInterceptor 接口
- 使用示例
  - Spring 配置
  - Spring Boot 配置
  - mybatis-config.xml 配置
- 拦截忽略注解 @InterceptorIgnore
- 手动设置拦截器忽略执行策略

MyBatis-Plus 提供了一系列强大的插件来增强 MyBatis 的功能，这些插件通过 MybatisPlusInterceptor 来实现对 MyBatis 执行过程的拦截和增强。以下是这些插件的详细介绍和使用方法。

MybatisPlusInterceptor 是 MyBatis-Plus 的核心插件，它代理了 MyBatis 的 Executor#query、Executor#update 和 StatementHandler#prepare 方法，允许在这些方法执行前后插入自定义逻辑。

MybatisPlusInterceptor 有一个关键属性 interceptors，它是一个 List<InnerInterceptor> 类型的集合，用于存储所有要应用的内部拦截器。

所有 MyBatis-Plus 提供的插件都实现了 InnerInterceptor 接口，这个接口定义了插件的基本行为。目前，MyBatis-Plus 提供了以下插件：

使用多个插件时，需要注意它们的顺序。建议的顺序是：

总结：对 SQL 进行单次改造的插件应优先放入，不对 SQL 进行改造的插件最后放入。

在 Spring 配置中，你需要创建 MybatisPlusInterceptor 的实例，并将它添加到 MyBatis 的插件列表中。以下是一个分页插件的配置示例：

在 Spring Boot 项目中，你可以通过 Java 配置来添加插件：

如果你使用的是 XML 配置，可以在 mybatis-config.xml 中添加插件：

@InterceptorIgnore 注解可以用来忽略某些插件的拦截。该注解有多个属性，分别对应不同的插件。如果某个属性没有值，则默认为 false，表示不忽略该插件；如果设置为 true，则忽略对应的插件。

从 3.5.3 版本开始，你可以手动设置拦截器的忽略执行策略，这比注解更加灵活。但是，你需要手动关闭调用方法。

MyBatis-Plus 支持本地缓存 SQL 解析，这对于分页、租户等插件特别有效。你可以通过静态代码块来设置缓存处理类：

自3.5.6开始，对JSQLParser(4.9) 支持了线程池解析复用，可减少重复创建线程池带来的性能开销。

默认创建固定线程池核心数: (Runtime.getRuntime().availableProcessors() + 1) / 2

如果默认的线程池方式不太符合你实际部署情况，请用下面的方式指定你的自定义线程池，自行创建的线程池需要注意自行关闭。

如果需要JsqlParser的sql语句进行加工处理，请通过下面的方式进行指定，处理完成 sql 字符串再交由解析器进行解析。

以上是 MyBatis-Plus 插件主体的详细介绍和使用方法。通过这些插件，你可以大大增强 MyBatis 的功能，提高开发效率。

**Examples:**

Example 1 (xml):
```xml
<bean id="sqlSessionFactory" class="com.baomidou.mybatisplus.extension.spring.MybatisSqlSessionFactoryBean">
    <!-- 其他属性 略 -->
    <property name="configuration" ref="configuration"/>
    <property name="plugins">
        <array>
            <ref bean="mybatisPlusInterceptor"/>
        </array>
    </property>
</bean>
<bean id="mybatisPlusInterceptor" class="com.baomidou.mybatisplus.extension.plugins.MybatisPlusInterceptor">
    <property name="interceptors">
        <list>
            <ref bean="paginationInnerInterceptor"/>
        </list>
    </property>
</bean>
<bean id="paginationInnerInterceptor" class="com.baomidou.mybatisplus.extension.plugins.inner.PaginationInnerInterceptor">
    <!-- 对于单一数据库类型来说,都建议配置该值,避免每次分页都去抓取数据库类型 -->
    <constructor-arg name="dbType" value="H2"/>
</bean>
```

Example 2 (java):
```java
@Configuration
@MapperScan("scan.your.mapper.package")
public class MybatisPlusConfig {
    /**
     * 添加分页插件
     */
    @Bean
    public MybatisPlusInterceptor mybatisPlusInterceptor() {
        MybatisPlusInterceptor interceptor = new MybatisPlusInterceptor();
        interceptor.addInnerInterceptor(new PaginationInnerInterceptor(DbType.H2));
        return interceptor;
    }
}
```

Example 3 (xml):
```xml
<plugins>
  <plugin interceptor="com.baomidou.mybatisplus.extension.plugins.MybatisPlusInterceptor">
    <property name="@page" value="com.baomidou.mybatisplus.extension.plugins.inner.PaginationInnerInterceptor"/>
    <property name="page:dbType" value="h2"/>
  </plugin>
</plugins>
```

Example 4 (java):
```java
// 请尽量使用 try finally 的方式来保证能正确得到关闭
try {
    // 设置忽略租户插件
    InterceptorIgnoreHelper.handle(IgnoreStrategy.builder().tenantLine(true).build());
    // 执行逻辑 ..
} finally {
    // 关闭忽略策略
    InterceptorIgnoreHelper.clearIgnoreStrategy();
}
```

---

## 防全表更新与删除插件 | MyBatis-Plus

**URL:** https://baomidou.com/plugins/block-attack/

**Contents:**
- 防全表更新与删除插件
- 功能特性
- 使用方法
- 测试示例
  - 全表更新测试
  - 部分更新测试

BlockAttackInnerInterceptor 是 MyBatis-Plus 框架提供的一个安全插件，专门用于防止恶意的全表更新和删除操作。该插件通过拦截 update 和 delete 语句，确保这些操作不会无意中影响到整个数据表，从而保护数据的完整性和安全性。

以下测试示例展示了如何使用 BlockAttackInnerInterceptor 来防止全表更新操作。

以下测试示例展示了如何正确地执行部分更新操作，插件不会对此类操作进行拦截。

BlockAttackInnerInterceptor 插件是 MyBatis-Plus 提供的一个重要的安全工具，它能够有效地防止全表更新和删除操作，保护数据库免受意外或恶意的数据破坏。通过合理配置和使用该插件，可以显著提高应用程序的数据安全性。

**Examples:**

Example 1 (java):
```java
@Configuration
public class MybatisPlusConfig {
    @Bean
    public MybatisPlusInterceptor mybatisPlusInterceptor() {
        MybatisPlusInterceptor interceptor = new MybatisPlusInterceptor();
        interceptor.addInnerInterceptor(new BlockAttackInnerInterceptor());
        return interceptor;
    }
}
```

Example 2 (java):
```java
@SpringBootTest
public class QueryWrapperTest {
    @Autowired
    private UserService userService;

    /**
     * SQL：UPDATE user  SET name=?,email=?;
     */
    @Test
    public void testFullUpdate() {
        User user = new User();
        user.setId(999L);
        user.setName("custom_name");
        user.setEmail("xxx@mail.com");
        // 由于没有指定更新条件，插件将抛出异常
        // com.baomidou.mybatisplus.core.exceptions.MybatisPlusException: Prohibition of table update operation
        Assertions.assertThrows(MybatisPlusException.class, () -> {
            userService.saveOrUpdate(user, null);
        });
    }
}
```

Example 3 (java):
```java
@SpringBootTest
public class QueryWrapperTest {
    @Autowired
    private UserService userService;

    /**
     * SQL：UPDATE user  SET name=?, email=? WHERE id = ?;
     */
    @Test
    public void testPartialUpdate() {
        LambdaUpdateWrapper<User> wrapper = new LambdaUpdateWrapper<>();
        wrapper.eq(User::getId, 1);
        User user = new User();
        user.setId(10L);
        user.setName("custom_name");
        user.setEmail("xxx@mail.com");
        // 由于指定了更新条件，插件不会拦截此操作
        userService.saveOrUpdate(user, wrapper);
    }
}
```

---

## 多租户插件 | MyBatis-Plus

**URL:** https://baomidou.com/plugins/tenant/

**Contents:**
- 多租户插件
- 示例工程
- 属性介绍
- 使用方法
  - 步骤 1：实现租户处理器
  - 步骤 2：将租户处理器注入插件
- 本地缓存 SQL 解析
- 插入时自动添加租户字段
- 注意事项

TenantLineInnerInterceptor 是 MyBatis-Plus 提供的一个插件，用于实现多租户的数据隔离。通过这个插件，可以确保每个租户只能访问自己的数据，从而实现数据的安全隔离。

为了更好地理解如何使用 TenantLineInnerInterceptor，你可以参考官方提供的示例工程：👉 mybatis-plus-sample-tenant

TenantLineInnerInterceptor 的关键属性是 tenantLineHandler，它是一个 TenantLineHandler 接口的实例，用于处理租户相关的逻辑。

TenantLineHandler 接口定义了以下方法：

实现 TenantLineHandler 接口，创建一个租户处理器。在这个例子中，我们假设每个租户都有一个唯一的 tenantId，并且我们通过请求头来获取当前租户的 tenantId。

将自定义的租户处理器注入到 TenantLineInnerInterceptor 中：

通过以上步骤，你已经成功地在 Spring Boot 项目中配置了多租户插件，并实现了一个简单的租户处理器。现在，你的应用将能够根据当前请求的租户ID自动处理多租户数据隔离。

请注意，实际应用中，获取租户ID的方式可能会有所不同，这取决于你的应用架构和业务需求。此外，确保在处理租户ID时考虑到安全性，避免潜在的安全风险。

为了提高性能，MyBatis-Plus 支持本地缓存 SQL 解析。你可以通过以下方式设置缓存处理类：

默认插入 SQL 是需要判断租户条件，因此需要配合自动填充字段功能填充租户字段，否则租户字段不会自动保存到数据库。

通过以上配置和使用方法，你可以在 MyBatis-Plus 应用中实现多租户的数据隔离，确保每个租户的数据安全。
