# Mybatisplus - Guides

**Pages:** 23

---

## 代码生成器 | MyBatis-Plus

**URL:** https://baomidou.com/guides/code-generator/

**Contents:**
- 代码生成器
- 使用教程
  - 添加依赖
  - 编写配置
- 自定义模板引擎
- 自定义代码模板
- 自定义属性注入
- 字段其他信息查询注入

AutoGenerator 是 MyBatis-Plus 的代码生成器，通过 AutoGenerator 可以快速生成 Entity、Mapper、Mapper XML、Service、Controller 等各个模块的代码，极大的提升了开发效率。

老代码生成器适用于 3.5.1 以下版本，如果您用的是 3.5.1 以上的版本，请参考 新代码生成器 进行配置与使用，新的代码生成器更加的简洁与强大，推荐大家都升级到新的代码生成器。

MyBatis-Plus 从 3.0.3 之后移除了代码生成器与模板引擎的默认依赖，需要手动添加相关依赖：

添加 模板引擎 依赖，MyBatis-Plus 支持 Velocity（默认）、Freemarker、Beetl，用户可以选择自己熟悉的模板引擎，如果都不满足您的要求，可以采用自定义模板引擎。

注意！如果您选择了非默认引擎，需要在 AutoGenerator 中 设置模板引擎。

MyBatis-Plus 的代码生成器提供了大量的自定义参数供用户选择，能够满足绝大部分人的使用需求。

更多生成器配置请移步至 代码生成器配置 查看。

请继承类 com.baomidou.mybatisplus.generator.engine.AbstractTemplateEngine

自定义模板有哪些可用参数？AbstractTemplateEngine 类中方法 getObjectMap 返回 objectMap 的所有值都可用。




**Examples:**

Example 1 (java):
```java
// 演示例子，执行 main 方法控制台输入模块表名回车自动生成对应项目目录中public class CodeGenerator {
    /**     * <p>     * 读取控制台内容     * </p>     */    public static String scanner(String tip) {        Scanner scanner = new Scanner(System.in);        StringBuilder help = new StringBuilder();        help.append("请输入" + tip + "：");        System.out.println(help.toString());        if (scanner.hasNext()) {            String ipt = scanner.next();            if (StringUtils.isNotBlank(ipt)) {                return ipt;            }        }        throw new MybatisPlusException("请输入正确的" + tip + "！");    }
    public static void main(String[] args) {        // 代码生成器        AutoGenerator mpg = new AutoGenerator();
        // 全局配置        GlobalConfig gc = new GlobalConfig();        String projectPath = System.getProperty("user.dir");        gc.setOutputDir(projectPath + "/src/main/java");        gc.setAuthor("jobob");        gc.setOpen(false);        // gc.setSwagger2(true); 实体属性 Swagger2 注解        mpg.setGlobalConfig(gc);
        // 数据源配置        DataSourceConfig dsc = new DataSourceConfig();        dsc.setUrl("jdbc:mysql://localhost:3306/ant?useUnicode=true&useSSL=false&characterEncoding=utf8");        // dsc.setSchemaName("public");        dsc.setDriverName("com.mysql.jdbc.Driver");        dsc.setUsername("root");        dsc.setPassword("密码");        mpg.setDataSource(dsc);
        // 包配置        PackageConfig pc = new PackageConfig();        pc.setModuleName(scanner("模块名"));        pc.setParent("com.baomidou.ant");        mpg.setPackageInfo(pc);
        // 自定义配置        InjectionConfig cfg = new InjectionConfig() {            @Override            public void initMap() {                // to do nothing            }        };
        // 如果模板引擎是 freemarker        String templatePath = "/templates/mapper.xml.ftl";        // 如果模板引擎是 velocity        // String templatePath = "/templates/mapper.xml.vm";
        // 自定义输出配置        List<FileOutConfig> focList = new ArrayList<>();        // 自定义配置会被优先输出        focList.add(new FileOutConfig(templatePath) {            @Override            public String outputFile(TableInfo tableInfo) {                // 自定义输出文件名 ， 如果你 Entity 设置了前后缀、此处注意 xml 的名称会跟着发生变化！！                return projectPath + "/src/main/resources/mapper/" + pc.getModuleName()                        + "/" + tableInfo.getEntityName() + "Mapper" + StringPool.DOT_XML;            }        });        /*        cfg.setFileCreate(new IFileCreate() {            @Override            public boolean isCreate(ConfigBuilder configBuilder, FileType fileType, String filePath) {                // 判断自定义文件夹是否需要创建                checkDir("调用默认方法创建的目录，自定义目录用");                if (fileType == FileType.MAPPER) {                    // 已经生成 mapper 文件判断存在，不想重新生成返回 false                    return !new File(filePath).exists();                }                // 允许生成模板文件                return true;            }        });        */        cfg.setFileOutConfigList(focList);        mpg.setCfg(cfg);
        // 配置模板        TemplateConfig templateConfig = new TemplateConfig();
        // 配置自定义输出模板        //指定自定义模板路径，注意不要带上.ftl/.vm, 会根据使用的模板引擎自动识别        // templateConfig.setEntity("templates/entity2.java");        // templateConfig.setService();        // templateConfig.setController();
        templateConfig.setXml(null);        mpg.setTemplate(templateConfig);
        // 策略配置        StrategyConfig strategy = new StrategyConfig();        strategy.setNaming(NamingStrategy.underline_to_camel);        strategy.setColumnNaming(NamingStrategy.underline_to_camel);        strategy.setSuperEntityClass("你自己的父类实体,没有就不用设置!");        strategy.setEntityLombokModel(true);        strategy.setRestControllerStyle(true);        // 公共父类        strategy.setSuperControllerClass("你自己的父类控制器,没有就不用设置!");        // 写于父类中的公共字段        strategy.setSuperEntityColumns("id");        strategy.setInclude(scanner("表名，多个英文逗号分割").split(","));        strategy.setControllerMappingHyphenStyle(true);        strategy.setTablePrefix(pc.getModuleName() + "_");        mpg.setStrategy(strategy);        mpg.setTemplateEngine(new FreemarkerTemplateEngine());        mpg.execute();    }
}
```

Example 2 (xml):
```typescript
<dependency>    <groupId>com.baomidou</groupId>    <artifactId>mybatis-plus-generator</artifactId>    <version>3.5.0</version></dependency>
```

Example 3 (xml):
```typescript
<dependency>    <groupId>org.apache.velocity</groupId>    <artifactId>velocity-engine-core</artifactId>    <version>最新版本</version></dependency>
```

Example 4 (gradle):
```typescript
<dependency>    <groupId>org.freemarker</groupId>    <artifactId>freemarker</artifactId>    <version>最新版本</version></dependency>
```

---

## 流式查询 | MyBatis-Plus

**URL:** https://baomidou.com/guides/stream-query/

**Contents:**
- 流式查询
- 常用方法
- 使用示例

MyBatis-Plus 从 3.5.4 版本开始支持流式查询，这是 MyBatis 的原生功能，通过 ResultHandler 接口实现结果集的流式查询。这种查询方式适用于数据跑批或处理大数据的业务场景。

在 BaseMapper 中，新增了多个重载方法，包括 selectList, selectByMap, selectBatchIds, selectMaps, selectObjs，这些方法可以与流式查询结合使用。

需要注意的是，在低版本的 MyBatis-Plus 中，如果自定义 ResultHandler 结合分页查询，可能会出现错误。在这种情况下，需要手动关闭 count 查询。具体问题和解决方案可以参考 GitHub 上的相关 issue。

以下是使用流式查询的示例代码，展示了如何结合分页从数据库中拉取数据进行批量处理，以及如何获取表中的所有记录进行处理。

在上述示例中，我们创建了一个 Page 对象来指定分页参数，然后调用 selectList 方法并传入 ResultHandler 来处理每一条记录。在 ResultHandler 的 handleResult 方法中，我们可以获取当前处理的记录，并进行相应的业务处理。通过计数器 count，我们可以知道当前处理的是第几条记录。




**Examples:**

Example 1 (java):
```java
// 结合分页，按批次从数据库拉取数据出来跑批，例如从数据库获取10万记录，做数据处理Page<H2User> page = new Page<>(1, 100000);baseMapper.selectList(page, Wrappers.emptyWrapper(), new ResultHandler<H2User>() {    int count = 0;    @Override    public void handleResult(ResultContext<? extends H2User> resultContext) {        H2User h2User = resultContext.getResultObject();        System.out.println("当前处理第" + (++count) + "条记录: " + h2User);        // 在这里进行你的业务处理，比如分发任务    }});
// 从数据库获取表所有记录，做数据处理baseMapper.selectList(Wrappers.emptyWrapper(), new ResultHandler<H2User>() {    int count = 0;    @Override    public void handleResult(ResultContext<? extends H2User> resultContext) {        H2User h2User = resultContext.getResultObject();        System.out.println("当前处理第" + (++count) + "条记录: " + h2User);        // 在这里进行你的业务处理，比如分发任务    }});
```

---

## 自动填充字段 | MyBatis-Plus

**URL:** https://baomidou.com/guides/auto-fill-field/

**Contents:**
- 自动填充字段
- 原理概述
- 使用步骤
  - 1. 定义实体类
  - 2. 实现 MetaObjectHandler
  - 3. 配置自动填充处理器
- 注意事项
- 参数填充示例
- 无法填充示例
- FieldFill 枚举

MyBatis-Plus 提供了一个便捷的自动填充功能，用于在插入或更新数据时自动填充某些字段，如创建时间、更新时间等。以下是如何使用这一功能的详细说明。

自动填充功能通过实现 com.baomidou.mybatisplus.core.handlers.MetaObjectHandler 接口来实现。你需要创建一个类来实现这个接口，并在其中定义插入和更新时的填充逻辑。

在实体类中，你需要使用 @TableField 注解来标记哪些字段需要自动填充，并指定填充的策略。

创建一个类来实现 MetaObjectHandler 接口，并重写 insertFill 和 updateFill 方法。

确保你的 MyMetaObjectHandler 类被 Spring 管理，可以通过 @Component 或 @Bean 注解来实现。

通过以上步骤，你可以轻松地在 MyBatis-Plus 中实现自动填充功能，提高开发效率。




**Examples:**

Example 1 (csharp):
```csharp
public class User {    @TableField(fill = FieldFill.INSERT)    private String createTime;
    @TableField(fill = FieldFill.UPDATE)    private String updateTime;
    // 其他字段...}
```

Example 2 (java):
```java
// java example@Slf4j@Componentpublic class MyMetaObjectHandler implements MetaObjectHandler {
    @Override    public void insertFill(MetaObject metaObject) {        log.info("开始插入填充...");        this.strictInsertFill(metaObject, "createUserId", Long.class, 123456L)        this.strictInsertFill(metaObject, "createTime", LocalDateTime.class, LocalDateTime.now());    }
    @Override    public void updateFill(MetaObject metaObject) {        log.info("开始更新填充...");        this.strictInsertFill(metaObject, "updateUserId", Long.class, 123456L)        this.strictUpdateFill(metaObject, "updateTime", LocalDateTime.class, LocalDateTime.now());    }}
```

Example 3 (lua):
```lua
// kotlin example@Componentclass MyMetaObjectHandler : MetaObjectHandler {
    private val log = LoggerFactory.getLogger(MyMetaObjectHandler::class.java)
    // 注意将kotlin类型转为java类型请使用 xxx::class.javaObjectType，防止部分类型使用xxx::class.java转换为基本类型导致类型不一致无法填充    override fun insertFill(metaObject: MetaObject) {        log.info("开始插入填充...");        this.strictInsertFill(metaObject, "createUserId", Long::class.javaObjectType, 123456L)        this.strictInsertFill(metaObject, "createTime", LocalDateTime::class.javaObjectType, LocalDateTime.now())    }
    override fun updateFill(metaObject: MetaObject) {        log.info("开始更新填充...");        this.strictUpdateFill(metaObject, "updateUserId", Long::class.javaObjectType, 123456L)        this.strictUpdateFill(metaObject, "updateTime", LocalDateTime::class.javaObjectType, LocalDateTime.now())    }
}
```

Example 4 (elixir):
```elixir
// 插入填充示例insertFillByCustomMethod1(H2User h2User);insertFillByCustomMethod8(H2User[] h2Users);insertFillByCustomMethod4(Collection<H2User> h2User);
// 更新填充示例updateFillByCustomMethod2(@Param("coll") Collection<Long> ids, @Param("et") H2User h2User);updateFillByCustomMethod4(@Param("colls") Collection<Long> ids, @Param("et") H2User h2User);
```

---

## 多数据源支持 | MyBatis-Plus

**URL:** https://baomidou.com/guides/dynamic-datasource/

**Contents:**
- 多数据源支持
- dynamic-datasource
  - 特性
  - 约定
  - 使用方法
- mybatis-mate
  - 特性
  - 使用方法

随着项目规模的扩大，单一数据源已无法满足复杂业务需求，多数据源（动态数据源）应运而生。本文将介绍两种 MyBatis-Plus 的多数据源扩展插件：开源生态的 dynamic-datasource 和 企业级生态的 mybatis-mate。

dynamic-datasource 是一个开源的 Spring Boot 多数据源启动器，提供了丰富的功能，包括数据源分组、敏感信息加密、独立初始化表结构等。

更多使用教程请参考Dynamic-Datasource 官网

mybatis-mate 是一个 MyBatis-Plus 的付费企业组件，内置很多好用的高级特性，其中包括多数据源扩展组件，提供了高效简单的多数据源支持。

多数据源动态加载卸载：👉 mybatis-mate-sharding-dynamic

多数据源事务（jta atomikos）：👉 mybatis-mate-sharding-jta-atomikos

通过上述介绍，我们可以看到 dynamic-datasource 和 mybatis-mate 都提供了强大的多数据源支持，开发者可以根据项目需求选择合适的插件来实现数据源的灵活管理。




**Examples:**

Example 1 (xml):
```typescript
<dependency>  <groupId>com.baomidou</groupId>  <artifactId>dynamic-datasource-spring-boot-starter</artifactId>  <version>${version}</version></dependency>
```

Example 2 (xml):
```typescript
<dependency> <groupId>com.baomidou</groupId> <artifactId>dynamic-datasource-spring-boot3-starter</artifactId> <version>${version}</version></dependency>
```

Example 3 (yaml):
```yaml
spring:  datasource:    dynamic:      primary: master      strict: false      datasource:        master:          url: jdbc:mysql://xx.xx.xx.xx:3306/dynamic          username: root          password: 123456          driver-class-name: com.mysql.jdbc.Driver        slave_1:          url: jdbc:mysql://xx.xx.xx.xx:3307/dynamic          username: root          password: 123456          driver-class-name: com.mysql.jdbc.Driver        slave_2:          url: ENC(xxxxx)          username: ENC(xxxxx)          password: ENC(xxxxx)          driver-class-name: com.mysql.jdbc.Driver
```

Example 4 (java):
```java
@Service@DS("slave")public class UserServiceImpl implements UserService {
  @Autowired  private JdbcTemplate jdbcTemplate;
  @Override  @DS("slave_1")  public List selectByCondition() {    return jdbcTemplate.queryForList("select * from user where age >10");  }}
```

---

## 字段类型处理器 | MyBatis-Plus

**URL:** https://baomidou.com/guides/type-handler

**Contents:**
- 字段类型处理器
- JSON 字段类型处理器
  - 配置
  - XML 配置对应写法
  - Wrapper 查询中的 TypeHandler 使用
- 自定义类型处理器
  - 创建自定义类型处理器
  - 使用自定义类型处理器

在 MyBatis 中，类型处理器（TypeHandler）扮演着 JavaType 与 JdbcType 之间转换的桥梁角色。它们用于在执行 SQL 语句时，将 Java 对象的值设置到 PreparedStatement 中，或者从 ResultSet 或 CallableStatement 中取出值。

MyBatis-Plus 给大家提供了提供了一些内置的类型处理器，可以通过 TableField 注解快速注入到 MyBatis 容器中，从而简化开发过程。

示例工程：👉 mybatis-plus-sample-typehandler

MyBatis-Plus 内置了多种 JSON 类型处理器，包括 AbstractJsonTypeHandler 及其子类 Fastjson2TypeHandler、FastjsonTypeHandler、GsonTypeHandler、JacksonTypeHandler 等。这些处理器可以将 JSON 字符串与 Java 对象相互转换。

在 XML 映射文件中，可以使用 <result> 元素来指定字段的类型处理器。

从 MyBatis-Plus 3.5.3.2 版本开始，可以在 Wrapper 查询中直接使用 TypeHandler。

通过上述示例，你可以看到 MyBatis-Plus 提供了灵活且强大的类型处理器支持，使得在处理复杂数据类型时更加便捷。在使用时，请确保选择了正确的 JSON 处理器，并引入了相应的 JSON 解析库依赖。

在 MyBatis-Plus 中，除了使用内置的类型处理器外，开发者还可以根据需要自定义类型处理器。

例如，当使用 PostgreSQL 数据库时，可能会遇到 JSONB 类型的字段，这时可以创建一个自定义的类型处理器来处理 JSONB 数据。

以下是一个自定义的 JSONB 类型处理器的示例：

示例工程：👉 mybatis-plus-sample-jsonb

在实体类中，通过 TableField 注解指定自定义的类型处理器：

通过上述步骤，你可以在 MyBatis-Plus 中使用自定义的 JSONB 类型处理器来处理 PostgreSQL 数据库中的 JSONB 类型字段。自定义类型处理器提供了极大的灵活性，使得开发者可以根据具体的数据库特性和业务需求来定制数据处理逻辑。




**Examples:**

Example 1 (csharp):
```csharp
@Data@Accessors(chain = true)@TableName(autoResultMap = true)public class User {    private Long id;
    ...
    /**     * 必须开启映射注解     *     * @TableName(autoResultMap = true)     *     * 选择对应的 JSON 处理器，并确保存在对应的 JSON 解析依赖包     */    @TableField(typeHandler = JacksonTypeHandler.class)    // 或者使用 FastjsonTypeHandler    // @TableField(typeHandler = FastjsonTypeHandler.class)    private OtherInfo otherInfo;}
```

Example 2 (sql):
```sql
<!-- 单个字段的类型处理器配置 --><result column="other_info" jdbcType="VARCHAR" property="otherInfo" typeHandler="com.baomidou.mybatisplus.extension.handlers.JacksonTypeHandler" />
<!-- 多个字段中某个字段的类型处理器配置 --><resultMap id="departmentResultMap" type="com.baomidou...DepartmentVO">    <result property="director" column="director" typeHandler="com.baomidou.mybatisplus.extension.handlers.JacksonTypeHandler" /></resultMap><select id="selectPageVO" resultMap="departmentResultMap">   select id,name,director from department ...</select>
```

Example 3 (xml):
```typescript
Wrappers.<H2User>lambdaQuery()    .apply("name={0,typeHandler=" + H2userNameJsonTypeHandler.class.getCanonicalName() + "}", "{\"id\":101,\"name\":\"Tomcat\"}"))
```

Example 4 (java):
```java
import com.baomidou.mybatisplus.extension.handlers.JacksonTypeHandler;import org.apache.ibatis.type.JdbcType;import org.apache.ibatis.type.MappedJdbcTypes;import org.apache.ibatis.type.MappedTypes;import org.postgresql.util.PGobject;
import java.sql.CallableStatement;import java.sql.PreparedStatement;import java.sql.ResultSet;import java.sql.SQLException;
@MappedTypes({Object.class})@MappedJdbcTypes(JdbcType.VARCHAR)public class JsonbTypeHandler<T> extends JacksonTypeHandler<T> {
    private final Class<T> clazz;
    public JsonbTypeHandler(Class<T> clazz) {        if (clazz == null) {            throw new IllegalArgumentException("Type argument cannot be null");        }        this.clazz = clazz;    }
    // 自3.5.6版本开始支持泛型,需要加上此构造.    public JsonbTypeHandler(Class<?> type, Field field) {        super(type, field);    }
    @Override    public void setNonNullParameter(PreparedStatement ps, int i, T parameter, JdbcType jdbcType) throws SQLException {        PGobject jsonbObject = new PGobject();        jsonbObject.setType("jsonb");        jsonObject.setValue(toJson(parameter));        ps.setObject(i, jsonbObject);    }}
```

---

## 逻辑删除支持 | MyBatis-Plus

**URL:** https://baomidou.com/guides/logic-delete/

**Contents:**
- 逻辑删除支持
- 逻辑删除的工作原理
- 支持的数据类型
- 使用方法
  - 方法 1: 配置全局逻辑删除属性
  - 方法 2: 如不想使用全局配置，可以在实体类中使用 @TableLogic 注解，对类单独进行配置
- 常见问题解答
  - 1. 如何处理插入操作？
  - 2. 删除接口自动填充功能失效怎么办？

逻辑删除是一种优雅的数据管理策略，它通过在数据库中标记记录为“已删除”而非物理删除，来保留数据的历史痕迹，同时确保查询结果的整洁性。MyBatis-Plus 提供了便捷的逻辑删除支持，使得这一策略的实施变得简单高效。

MyBatis-Plus 的逻辑删除功能会在执行数据库操作时自动处理逻辑删除字段。以下是它的工作方式：

逻辑删除字段支持所有数据类型，但推荐使用 Integer、Boolean 或 LocalDateTime。 如果使用 datetime 类型，可以配置逻辑未删除值为 null(长度为4的字符串,在yaml中需使用转义符(单引号)包裹)，已删除值可以使用函数如 now() 来获取当前时间。 如果使用 bigint 类型，可以配置逻辑未删除值为 0，已删除值可以使用函数如 UNIX_TIMESTAMP() 来获取当前时间戳作为删除标识。适合用于将删除字段作为唯一索引组成列,可以多次逻辑删除.

在 application.yml 中配置 MyBatis-Plus 的全局逻辑删除属性：

在实体类中，对应数据库表的逻辑删除字段上添加 @TableLogic 注解：

同样，逻辑未删除值默认为 0，逻辑已删除值默认为 1。这两个值可以通过设置 @TableLogic 注解的 value 属性和 delval 属性的值来进行修改。

通过以上步骤，你可以轻松地在 MyBatis-Plus 中实现逻辑删除功能，提高数据管理的灵活性和安全性。




**Examples:**

Example 1 (json):
```json
mybatis-plus:  global-config:    db-config:      logic-delete-field: deleted # 全局逻辑删除字段名(deleted为实体类属性名称)      logic-delete-value: 1 # 逻辑已删除值。可选，默认值为 1      logic-not-delete-value: 0 # 逻辑未删除值。可选，默认值为 0
```

Example 2 (csharp):
```csharp
import com.baomidou.mybatisplus.annotation.TableLogic;
public class User {    // 其他字段...
    @TableLogic    private Integer deleted;}
```

---

## 自动映射枚举 | MyBatis-Plus

**URL:** https://baomidou.com/guides/auto-convert-enum/

**Contents:**
- 自动映射枚举
- 枚举声明
  - 方式一：注解标记
  - 方式二：实现接口
- 未声明枚举
  - 修改全局 defaultEnumTypeHandler
- 号外参考: 如何序列化枚举值为前端返回值
  - Jackson
    - 一、重写 toString 方法
      - Spring Boot

我们在 mybatis 的 EnumOrdinalTypeHandler(基于枚举常量序号) 和 EnumTypeHandler(基于枚举常量名) 之外 提供了更加灵活的枚举处理器 MybatisEnumTypeHandler(基于枚举常量属性) 只需要对枚举进行声明,即可实现枚举的自动映射 未进行声明的枚举则根据 mybatis的defaultEnumTypeHandler 的默认值EnumTypeHandler 来进行映射

声明该枚举使用 MybatisEnumTypeHandler(基于枚举常量属性) 进行映射

枚举属性使用 @EnumValue 注解，指定枚举值在数据库中存储的实际值。支持枚举类中的任意字段，如序号或编码。

实现 IEnum 接口，实现 getValue 方法，指定枚举值在数据库中存储的实际值。支持枚举类中的任意字段，如序号或编码。

未声明的枚举将使用 mybatis 的 defaultEnumTypeHandler 的默认值 EnumTypeHandler 进行映射 可以通过修改全局配置来变更,不过这对上面步骤声明的枚举无效

在枚举中重写 toString 方法，以上两种方式任选其一。

在枚举中重写 toString 方法，以上两种方式任选其一。

通过以上步骤，你可以优雅地在 MyBatis-Plus 中使用枚举属性，并且能够方便地将枚举值序列化为前端所需的格式。




**Examples:**

Example 1 (csharp):
```csharp
public class User {    private String name; // 名字    private AgeEnum age; // 年龄    private GradeEnum grade; // 年级}
```

Example 2 (lua):
```lua
@Getter@AllArgsConstructorpublic enum GradeEnum {    PRIMARY(1, "小学"),    SECONDARY(2, "中学"),    HIGH(3, "高中");
    @EnumValue // 标记数据库存的值是code    private final int code;    // 其他属性...}
```

Example 3 (dart):
```dart
@Getter@AllArgsConstructorpublic enum AgeEnum implements IEnum<Integer> {    ONE(1, "一岁"),    TWO(2, "二岁"),    THREE(3, "三岁");
    private final int value;    private final String desc;
    @Override    public Integer getValue() {        return this.value;    }}
```

Example 4 (unknown):
```unknown
mybatis-plus:  configuration:    default-enum-type-handler: xx.xx.xx.MyEnumTypeHandler
```

---

## SQL分析与打印 | MyBatis-Plus

**URL:** https://baomidou.com/guides/p6spy/

**Contents:**
- SQL分析与打印
- p6spy简介
- 示例工程
- 依赖引入
- 配置
  - application.yml
  - spy.properties
- Spring Boot集成
  - 依赖
  - 配置

MyBatis-Plus提供了SQL分析与打印的功能，通过集成p6spy组件，可以方便地输出SQL语句及其执行时长。本功能适用于MyBatis-Plus 3.1.0及以上版本。

p6spy 是一个针对数据库访问进行拦截和记录的工具，它通过代理JDBC驱动程序来工作。这意味着你的应用程序可以像往常一样使用JDBC，而p6spy会在幕后记录所有的SQL语句及其执行时间。这对于开发和调试过程中的SQL优化非常有用。

p6spy不仅限于记录SQL日志，它还提供了一些高级功能，如：

p6spy是一个强大的工具，它为MyBatis-Plus用户提供了便捷的SQL分析与打印功能。通过合理配置，你可以在开发和测试阶段有效地监控和优化SQL语句。然而，由于性能损耗，建议在生产环境中谨慎使用。

为了更好地理解如何使用这一功能，可以参考官方提供的示例工程：

首先，需要在项目中引入p6spy依赖。以下是Maven和Gradle两种构建工具的引入方式：

接下来，需要在application.yml或application.properties中进行相应的配置。

p6spy的配置文件spy.properties包含了多个配置项，以下是一些关键配置的示例：

对于Spring Boot项目，可以使用p6spy-spring-boot-starter来简化集成过程。

更多关于p6spy-spring-boot-starter的配置信息，请参考GitHub。

通过以上步骤，你就可以在开发过程中方便地分析和打印SQL语句了。记得根据实际需要调整配置，以达到最佳的使用效果。




**Examples:**

Example 1 (xml):
```typescript
<dependency>    <groupId>p6spy</groupId>    <artifactId>p6spy</artifactId>    <version>3.9.1</version></dependency>
```

Example 2 (json):
```json
implementation 'p6spy:p6spy:3.9.1'
```

Example 3 (lua):
```lua
spring:  datasource:    driver-class-name: com.p6spy.engine.spy.P6SpyDriver    url: jdbc:p6spy:h2:mem:test    # 其他数据库配置...
```

Example 4 (sass):
```sass
# 模块列表，根据版本选择合适的配置modulelist=com.baomidou.mybatisplus.extension.p6spy.MybatisPlusLogFactory,com.p6spy.engine.outage.P6OutageFactory
# 自定义日志格式logMessageFormat=com.baomidou.mybatisplus.extension.p6spy.P6SpyLogger
# 日志输出到控制台appender=com.baomidou.mybatisplus.extension.p6spy.StdoutLogger
# 取消JDBC驱动注册deregisterdrivers=true
# 使用前缀useprefix=true
# 排除的日志类别excludecategories=info,debug,result,commit,resultset
# 日期格式dateformat=yyyy-MM-dd HH:mm:ss
# 实际驱动列表# driverlist=org.h2.Driver
# 开启慢SQL记录outagedetection=true
# 慢SQL记录标准（单位：秒）outagedetectioninterval=2
# 过滤 flw_ 开头的表 SQL 打印filter=trueexclude=flw_*
```

---

## 高级特性 | MyBatis-Plus

**URL:** https://baomidou.com/guides/advanced-features/

**Contents:**
- 高级特性
- 数据审计（对账）
- 数据敏感词过滤
- 数据范围（数据权限）
- 表结构自动维护
- 字段数据绑定（字典回写）
- 虚拟属性绑定
- 字段加密解密
- 字段脱敏
- 多数据源分库分表（读写分离）

Mybatis-Mate 是为 MyBatis-Plus 提供的企业级模块，旨在更敏捷优雅处理数据。

请注意必须注入 IDataScopeProvider 实现类处理数据权限，关于数据传参支持 2 种方式： 1，自定义 mapper 方法通过方法参数传递，在 setWhere 方法 Object[] args 参数中获取 2，利用 ThreadLocal 传递参数，你可以拦截 controller 层或者 service 层设置数据权限处理参数，更多可以 👉参考

使用示例：👉 mybatis-mate-encrypt

注解 FieldEncrypt 实现数据加解密，支持多种加密算法




**Examples:**

Example 1 (elixir):
```elixir
// 1，异步回调，注意 @EnableAsync 开启异步applicationEventPublisher.publishEvent(new DataAuditEvent((t) -> {    List<Change> changes = t.apply(newVersion, oldVersion);    for (Change valueChange : changes) {        ValueChange change = (ValueChange) valueChange;        System.err.println(String.format("%s不匹配，期望值 %s 实际值 %s", change.getPropertyName(), change.getLeft(), change.getRight()));    }}));
// 2，手动调用对比DataAuditor.compare(obj1, obj2);
```

Example 2 (sql):
```sql
// 测试 test 类型数据权限范围，混合分页模式@DataScope(type = "test", value = {        // 关联表 user 别名 u 指定部门字段权限        @DataColumn(alias = "u", name = "department_id"),        // 关联表 user 别名 u 指定手机号字段（自己判断处理）        @DataColumn(alias = "u", name = "mobile")})@Select("select u.* from user u")List<User> selectTestList(IPage<User> page, Long id, @Param("name") String username);
// 测试数据权限，最终执行 SQL 语句SELECT u.* FROM user u WHERE (u.department_id IN ('1', '2', '3', '5')) AND u.mobile LIKE '%1533%' LIMIT 1,10
```

Example 3 (sql):
```sql
@Componentpublic class MysqlDdl implements IDdl {
    /**     * 执行 SQL 脚本方式     */    @Override    public List<String> getSqlFiles() {        return Arrays.asList(                "db/tag-schema.sql",                "D:\\db\\tag-data.sql"        );    }}
// 切换到 mysql 从库，执行 SQL 脚本ShardingKey.change("mysqlt2");ddlScript.run(new StringReader("DELETE FROM user;\n" +        "INSERT INTO user (id, username, password, sex, email) VALUES\n" +        "(20, 'Duo', '123456', 0, 'Duo@baomidou.com');"));
```

Example 4 (csharp):
```csharp
@FieldBind(type = "user_sex", target = "sexText")private Integer sex;// 绑定显示属性，非表字典（排除）@TableField(exist = false)private String sexText;
```

---

## 持久层接口 | MyBatis-Plus

**URL:** https://baomidou.com/guides/data-interface/

**Contents:**
- 持久层接口
- Service Interface
  - save
  - saveOrUpdate
  - remove
  - update
  - get
  - list
  - page
  - count

本文详细介绍了 MyBatis-Plus 进行持久化操作的各种方法，包括插入、更新、删除、查询和分页等。通过本文，您可以了解到 MyBatis-Plus 提供的各种方法是如何进行数据操作的，以及它们对应的 SQL 语句。

IService 是 MyBatis-Plus 提供的一个通用 Service 层接口，它封装了常见的 CRUD 操作，包括插入、删除、查询和分页等。通过继承 IService 接口，可以快速实现对数据库的基本操作，同时保持代码的简洁性和可维护性。

IService 接口中的方法命名遵循了一定的规范，如 get 用于查询单行，remove 用于删除，list 用于查询集合，page 用于分页查询，这样可以避免与 Mapper 层的方法混淆。

功能描述： 插入记录，根据实体对象的字段进行策略性插入。 返回值： boolean，表示插入操作是否成功。 参数说明： 类型参数名描述Tentity实体对象Collection<T>entityList实体对象集合intbatchSize插入批次数量

功能描述： 插入记录，根据实体对象的字段进行策略性插入。 返回值： boolean，表示插入操作是否成功。 参数说明：

生成的 SQL（假设默认批次大小为 3）:

示例（saveBatch 指定批次大小）：

通过上述示例，我们可以看到 save 系列方法是如何在 Service 层进行批量插入操作的，以及它们对应的 SQL 语句。这些方法大大简化了插入操作的代码编写，提高了开发效率。

功能描述： 根据实体对象的主键 ID 进行判断，存在则更新记录，否则插入记录。 返回值： boolean，表示插入或更新操作是否成功。 参数说明： 类型参数名描述Tentity实体对象Wrapper<T>updateWrapper实体对象封装操作类 UpdateWrapperCollection<T>entityList实体对象集合intbatchSize插入批次数量

功能描述： 根据实体对象的主键 ID 进行判断，存在则更新记录，否则插入记录。 返回值： boolean，表示插入或更新操作是否成功。 参数说明：

生成的 SQL（假设 id 为 1 的记录已存在）:

生成的 SQL（假设 id 为 1 的记录不存在）:

示例（saveOrUpdateBatch）：

生成的 SQL（假设 id 为 1 和 2 的记录已存在，id 为 3 的记录不存在）:

示例（saveOrUpdateBatch 指定批次大小）：

生成的 SQL（假设指定批次大小为 2）:

通过上述示例，我们可以看到 saveOrUpdate 系列方法是如何在 Service 层进行批量修改插入操作的，以及它们对应的 SQL 语句。这些方法提供了高效的数据操作方式，可以根据不同的条件进行更新或插入操作。

功能描述： 通过指定条件删除符合条件的记录。 返回值： boolean，表示删除操作是否成功。 参数说明： 类型参数名描述Wrapper<T>queryWrapper实体包装类 QueryWrapperSerializableid主键 IDMap<String, Object>columnMap表字段 map 对象Collection<? extends Serializable>idList主键 ID 列表

功能描述： 通过指定条件删除符合条件的记录。 返回值： boolean，表示删除操作是否成功。 参数说明：

通过上述示例，我们可以看到 remove 系列方法是如何在 Service 层进行删除操作的，以及它们对应的 SQL 语句。这些方法提供了灵活的数据操作方式，可以根据不同的条件进行删除操作。

功能描述： 通过指定条件更新符合条件的记录。 返回值： boolean，表示更新操作是否成功。 参数说明： 类型参数名描述Wrapper<T>updateWrapper实体对象封装操作类 UpdateWrapperTentity实体对象Collection<T>entityList实体对象集合intbatchSize更新批次数量

功能描述： 通过指定条件更新符合条件的记录。 返回值： boolean，表示更新操作是否成功。 参数说明：

示例（update UpdateWrapper 形式）：

示例（update WhereWrapper 形式）：

生成的 SQL（假设默认批次大小为 2）:

示例（updateBatchById 指定批次大小）：

生成的 SQL（假设指定批次大小为 1）:

通过上述示例，我们可以看到 update 系列方法是如何在 Service 层进行更新操作的，以及它们对应的 SQL 语句。这些方法提供了灵活的数据操作方式，可以根据不同的条件进行更新操作。

功能描述： 根据指定条件查询符合条件的记录。 返回值： 查询结果，可能是实体对象、Map 对象或其他类型。 参数说明： 类型参数名描述Serializableid主键 IDWrapper<T>queryWrapper实体对象封装操作类 QueryWrapperbooleanthrowEx有多个 result 是否抛出异常Tentity实体对象Function<? super Object, V>mapper转换函数

功能描述： 根据指定条件查询符合条件的记录。 返回值： 查询结果，可能是实体对象、Map 对象或其他类型。 参数说明：

通过上述示例，我们可以看到 get 系列方法是如何在 Service 层进行查询操作的，以及它们对应的 SQL 语句。这些方法提供了灵活的数据查询方式，可以根据不同的条件进行查询操作。

功能描述： 查询符合条件的记录。 返回值： 查询结果，可能是实体对象、Map 对象或其他类型。 参数说明： 类型参数名描述Wrapper<T>queryWrapper实体对象封装操作类 QueryWrapperCollection<? extends Serializable>idList主键 ID 列表Map<String, Object>columnMap表字段 map 对象Function<? super Object, V>mapper转换函数

功能描述： 查询符合条件的记录。 返回值： 查询结果，可能是实体对象、Map 对象或其他类型。 参数说明：

示例（list QueryWrapper 形式）：

示例（listMaps QueryWrapper 形式）：

示例（listObjs QueryWrapper 形式）：

通过上述示例，我们可以看到 list 系列方法是如何在 Service 层进行查询操作的，以及它们对应的 SQL 语句。这些方法提供了灵活的数据查询方式，可以根据不同的条件进行查询操作。

功能描述： 分页查询符合条件的记录。 返回值： 分页查询结果，包含记录列表和总记录数。 参数说明： 类型参数名描述IPage<T>page翻页对象Wrapper<T>queryWrapper实体对象封装操作类 QueryWrapper

功能描述： 分页查询符合条件的记录。 返回值： 分页查询结果，包含记录列表和总记录数。 参数说明：

示例（page QueryWrapper 形式）：

示例（pageMaps QueryWrapper 形式）：

通过上述示例，我们可以看到 page 系列方法是如何在 Service 层进行分页查询操作的，以及它们对应的 SQL 语句。这些方法提供了灵活的数据查询方式，可以根据不同的条件进行分页查询操作。

功能描述： 查询符合条件的记录总数。 返回值： 符合条件的记录总数。 参数说明： 类型参数名描述Wrapper<T>queryWrapper实体对象封装操作类 QueryWrapper

功能描述： 查询符合条件的记录总数。 返回值： 符合条件的记录总数。 参数说明：

示例（count QueryWrapper 形式）：

通过上述示例，我们可以看到 count 方法是如何在 Service 层进行记录数统计操作的，以及它们对应的 SQL 语句。这些方法提供了灵活的数据统计方式，可以根据不同的条件进行记录数统计。

BaseMapper 是 Mybatis-Plus 提供的一个通用 Mapper 接口，它封装了一系列常用的数据库操作方法，包括增、删、改、查等。通过继承 BaseMapper，开发者可以快速地对数据库进行操作，而无需编写繁琐的 SQL 语句。

功能描述： 插入一条记录。 返回值： int，表示插入操作影响的行数，通常为 1，表示插入成功。 参数说明： 类型参数名描述Tentity实体对象

功能描述： 插入一条记录。 返回值： int，表示插入操作影响的行数，通常为 1，表示插入成功。 参数说明：

通过上述示例，我们可以看到 insert 方法是如何在 Mapper 层进行插入操作的，以及它对应的 SQL 语句。这个方法简化了插入操作的实现，使得开发者无需手动编写 SQL 语句。

功能描述： 删除符合条件的记录。 返回值： int，表示删除操作影响的行数，通常为 1，表示删除成功。 参数说明： 类型参数名描述Wrapper<T>wrapper实体对象封装操作类（可以为 null）Collection<? extends Serializable>idList主键 ID 列表(不能为 null 以及 empty)Serializableid主键 IDMap<String, Object>columnMap表字段 map 对象

功能描述： 删除符合条件的记录。 返回值： int，表示删除操作影响的行数，通常为 1，表示删除成功。 参数说明：

通过上述示例，我们可以看到 delete 系列方法是如何在 Mapper 层进行删除操作的，以及它们对应的 SQL 语句。这些方法提供了灵活的数据删除方式，可以根据不同的条件进行删除操作。

功能描述： 更新符合条件的记录。 返回值： int，表示更新操作影响的行数，通常为 1，表示更新成功。 参数说明： 类型参数名描述Tentity实体对象 (set 条件值,可为 null)Wrapper<T>updateWrapper实体对象封装操作类（可以为 null,里面的 entity 用于生成 where 语句）

功能描述： 更新符合条件的记录。 返回值： int，表示更新操作影响的行数，通常为 1，表示更新成功。 参数说明：

通过上述示例，我们可以看到 update 系列方法是如何在 Mapper 层进行更新操作的，以及它们对应的 SQL 语句。这些方法提供了灵活的数据更新方式，可以根据不同的条件进行更新操作。

功能描述： 查询符合条件的记录。 返回值： 查询结果，可能是实体对象、Map 对象或其他类型。 参数说明： 类型参数名描述Serializableid主键 IDWrapper<T>queryWrapper实体对象封装操作类（可以为 null）Collection<? extends Serializable>idList主键 ID 列表(不能为 null 以及 empty)Map<String, Object>columnMap表字段 map 对象IPage<T>page分页查询条件（可以为 RowBounds.DEFAULT）

功能描述： 查询符合条件的记录。 返回值： 查询结果，可能是实体对象、Map 对象或其他类型。 参数说明：

通过上述示例，我们可以看到 select 系列方法是如何在 Mapper 层进行查询操作的，以及它们对应的 SQL 语句。这些方法提供了灵活的数据查询方式，可以根据不同的条件进行查询操作，包括单条记录查询、批量查询、条件查询、分页查询等。

选装件是 Mybatis-Plus 提供的一些扩展方法，它们位于 com.baomidou.mybatisplus.extension.injector.methods 包下。这些方法需要配合Sql 注入器使用，以扩展 Mapper 接口的功能。

使用这些选装件前，需要确保已经正确配置了 Sql 注入器。更多使用案例和详细信息，可以参考官方案例和源码注释。

源码：alwaysUpdateSomeColumnById 功能：这个方法用于在更新操作时，无论实体对象的某些字段是否有变化，都会强制更新这些字段。这在某些业务场景下非常有用，比如更新时间戳字段，确保每次更新操作都会更新该字段。 使用场景：当你需要在每次更新记录时，都更新某些特定的字段（如更新时间、版本号等），即使这些字段在实体对象中没有变化。

源码：alwaysUpdateSomeColumnById 功能：这个方法用于在更新操作时，无论实体对象的某些字段是否有变化，都会强制更新这些字段。这在某些业务场景下非常有用，比如更新时间戳字段，确保每次更新操作都会更新该字段。 使用场景：当你需要在每次更新记录时，都更新某些特定的字段（如更新时间、版本号等），即使这些字段在实体对象中没有变化。

源码：insertBatchSomeColumn 功能：这个方法用于批量插入实体对象，但只插入实体对象中指定的某些字段。这在需要批量插入数据，但又不希望插入所有字段时非常有用。 使用场景：当你需要批量插入数据，并且希望只插入实体对象中的部分字段，以提高插入效率或保护敏感数据。

源码：insertBatchSomeColumn 功能：这个方法用于批量插入实体对象，但只插入实体对象中指定的某些字段。这在需要批量插入数据，但又不希望插入所有字段时非常有用。 使用场景：当你需要批量插入数据，并且希望只插入实体对象中的部分字段，以提高插入效率或保护敏感数据。

源码：logicDeleteByIdWithFill 功能：这个方法用于逻辑删除记录，并填充实体对象中的某些字段。逻辑删除意味着不是真正从数据库中删除记录，而是通过更新某个字段（如 deleted 字段）来标记记录已被删除。 使用场景：当你需要实现逻辑删除功能，并且希望在删除操作时自动填充实体对象中的某些字段（如删除时间、删除人等）。

源码：logicDeleteByIdWithFill 功能：这个方法用于逻辑删除记录，并填充实体对象中的某些字段。逻辑删除意味着不是真正从数据库中删除记录，而是通过更新某个字段（如 deleted 字段）来标记记录已被删除。 使用场景：当你需要实现逻辑删除功能，并且希望在删除操作时自动填充实体对象中的某些字段（如删除时间、删除人等）。

通过使用这些选装件，可以进一步扩展 Mybatis-Plus 的功能，满足更多样化的业务需求。

Chain 是 Mybatis-Plus 提供的一种链式编程风格，它允许开发者以更加简洁和直观的方式编写数据库操作代码。Chain 分为 query 和 update 两大类，分别用于查询和更新操作。每类又分为普通链式和 lambda 链式两种风格，其中 lambda 链式提供了类型安全的查询条件构造，但不支持 Kotlin。

提供链式查询操作，可以连续调用方法来构建查询条件。

提供链式更新操作，可以连续调用方法来构建更新条件。

通过使用 Chain，开发者可以更加高效地编写数据库操作代码，同时保持代码的清晰和可维护性。

ActiveRecord 模式是一种设计模式，它允许实体类直接与数据库进行交互，实体类既是领域模型又是数据访问对象。在 Mybatis-Plus 中，实体类只需继承 Model 类即可获得强大的 CRUD 操作能力。

使用 ActiveRecord 模式前，需要确保项目中已注入对应实体的 BaseMapper。

通过使用 ActiveRecord 模式，开发者可以更加简洁地编写数据库操作代码，同时保持代码的清晰和可维护性。这种模式尤其适合于简单的 CRUD 操作，可以大大减少重复代码的编写。

SimpleQuery 是 Mybatis-Plus 提供的一个工具类，它对 selectList 查询后的结果进行了封装，使其可以通过 Stream 流的方式进行处理，从而简化了 API 的调用。

SimpleQuery 的一个特点是它的 peeks 参数，这是一个可变参数，类型为 Consumer...，意味着你可以连续添加多个操作，这些操作会在查询结果被处理时依次执行。

SimpleQuery 的使用方式可以参考官方测试用例。

使用 SimpleQuery 前，需要确保项目中已注入对应实体的 BaseMapper。

通过使用 SimpleQuery 工具类，开发者可以更加高效地处理查询结果，同时保持代码的简洁性和可读性。这种工具类尤其适合于需要对查询结果进行复杂处理的场景。

SimpleQuery 的 keyMap 方法提供了一种便捷的方式来查询数据库，并将查询结果封装成一个 Map，其中实体的某个属性作为键（key），实体本身作为值（value）。这个方法还支持在处理查询结果时执行额外的副作用操作，如打印日志或更新缓存。

通过使用 SimpleQuery 的 keyMap 方法，开发者可以更加高效地处理查询结果，并将其封装成易于使用的数据结构，同时还可以执行额外的副作用操作，使代码更加简洁和灵活。

SimpleQuery 的 map 方法提供了一种便捷的方式来查询数据库，并将查询结果封装成一个 Map，其中实体的某个属性作为键（key），另一个属性作为值（value）。这个方法还支持在处理查询结果时执行额外的副作用操作，如打印日志或更新缓存。

通过使用 SimpleQuery 的 map 方法，开发者可以更加高效地处理查询结果，并将其封装成易于使用的数据结构，同时还可以执行额外的副作用操作，使代码更加简洁和灵活。

SimpleQuery 的 group 方法提供了一种便捷的方式来查询数据库，并将查询结果按照实体的某个属性进行分组，封装成一个 Map。这个方法还支持在处理查询结果时执行额外的副作用操作，如打印日志或更新缓存。此外，它还允许你使用 Collector 对分组后的集合进行进一步的处理。

通过使用 SimpleQuery 的 group 方法，开发者可以更加高效地处理查询结果，并将其按照特定属性进行分组，同时还可以执行额外的副作用操作，使代码更加简洁和灵活。

SimpleQuery 的 list 方法提供了一种便捷的方式来查询数据库，并将查询结果封装成一个 List，其中列表的元素是实体的某个属性。这个方法还支持在处理查询结果时执行额外的副作用操作，如打印日志或更新缓存。

通过使用 SimpleQuery 的 list 方法，开发者可以更加高效地处理查询结果，并将其封装成易于使用的数据结构，同时还可以执行额外的副作用操作，使代码更加简洁和灵活。

Db Kit 是 Mybatis-Plus 提供的一个工具类，它允许开发者通过静态调用的方式执行 CRUD 操作，从而避免了在 Spring 环境下可能出现的 Service 循环注入问题，简化了代码，提升了开发效率。

Db Kit 的完整使用方式可以参考官方测试用例。

通过使用 Db Kit，开发者可以更加高效地执行数据库操作，同时保持代码的简洁性和可读性。这种工具类尤其适合于简单的 CRUD 操作，可以大大减少重复代码的编写。




**Examples:**

Example 1 (xml):
```typescript
// 插入一条记录（选择字段，策略插入）boolean save(T entity);// 插入（批量）boolean saveBatch(Collection<T> entityList);// 插入（批量）boolean saveBatch(Collection<T> entityList, int batchSize);
```

Example 2 (java):
```java
// 假设有一个 User 实体对象User user = new User();user.setName("John Doe");user.setEmail("john.doe@example.com");boolean result = userService.save(user); // 调用 save 方法if (result) {    System.out.println("User saved successfully.");} else {    System.out.println("Failed to save user.");}
```

Example 3 (sql):
```sql
INSERT INTO user (name, email) VALUES ('John Doe', 'john.doe@example.com')
```

Example 4 (java):
```java
// 假设有一组 User 实体对象List<User> users = Arrays.asList(    new User("Alice", "alice@example.com"),    new User("Bob", "bob@example.com"),    new User("Charlie", "charlie@example.com"));// 使用默认批次大小进行批量插入boolean result = userService.saveBatch(users); // 调用 saveBatch 方法，默认批次大小if (result) {    System.out.println("Users saved successfully.");} else {    System.out.println("Failed to save users.");}
```

---

## 自定义ID生成器 | MyBatis-Plus

**URL:** https://baomidou.com/guides/id-generator/

**Contents:**
- 自定义ID生成器
- 如何自定义
  - Spring Boot 集成
    - 方式一：声明为Bean供Spring扫描注入
    - 方式二：使用配置类
    - 方式三：通过MybatisPlusPropertiesCustomizer自定义
  - Spring 集成
    - 方式一：XML配置
    - 方式二：注解配置
- 与KeyGenerator的差异

MyBatis-Plus 提供了灵活的自定义ID生成器功能，允许开发者根据业务需求定制ID生成策略。从3.3.0版本开始，默认使用雪花算法结合不含中划线的UUID作为ID生成方式。

MyBatis-Plus自带主键生成策略对比

MyBatis-Plus 提供了多种方式来实现自定义ID生成器，以下是一些示例工程和配置方法。

MyBatis-Plus的IdentifierGenerator主要用于生成数据库表的主键ID，而KeyGenerator是MyBatis框架中的一个接口，用于在执行SQL语句时生成键值，通常用于生成自增主键或者在执行INSERT语句后获取新生成的ID。

IdentifierGenerator更加专注于主键ID的生成，而KeyGenerator则更加通用，可以用于多种键值生成场景。在使用MyBatis-Plus时，通常推荐使用IdentifierGenerator来生成主键ID，因为它与MyBatis-Plus的集成更加紧密，提供了更多的便利性和功能。




**Examples:**

Example 1 (java):
```java
@Componentpublic class CustomIdGenerator implements IdentifierGenerator {    @Override    public Long nextId(Object entity) {        // 使用实体类名作为业务键，或者提取参数生成业务键        String bizKey = entity.getClass().getName();        // 根据业务键调用分布式ID生成服务        long id = ...; // 调用分布式ID生成逻辑        // 返回生成的ID值        return id;    }}
```

Example 2 (elixir):
```elixir
@Beanpublic IdentifierGenerator idGenerator() {    return new CustomIdGenerator();}
```

Example 3 (elixir):
```elixir
@Beanpublic MybatisPlusPropertiesCustomizer plusPropertiesCustomizer() {    return plusProperties -> plusProperties.getGlobalConfig().setIdentifierGenerator(new CustomIdGenerator());}
```

Example 4 (jsx):
```jsx
<bean name="customIdGenerator" class="com.example.CustomIdGenerator"/><bean id="globalConfig" class="com.baomidou.mybatisplus.core.config.GlobalConfig">    <property name="identifierGenerator" ref="customIdGenerator"/></bean>
```

---

## SQL注入器 | MyBatis-Plus

**URL:** https://baomidou.com/guides/sql-injector

**Contents:**
- SQL注入器
- 注入器配置
- 自定义全局方法攻略
  - 步骤 1: 定义SQL
  - 步骤 2: 注册自定义方法
  - 步骤 3: 定义BaseMapper
  - 步骤 4: 配置SqlInjector
    - 在 application.yml 中配置
    - 在 application.properties 中配置
  - 注意事项

MyBatis-Plus 提供了灵活的机制来注入自定义的 SQL 方法，这通过 sqlInjector 全局配置实现。通过实现 ISqlInjector 接口或继承 AbstractSqlInjector 抽象类，你可以注入自定义的通用方法到 MyBatis 容器中。

SQL注入器允许开发者扩展和定制SQL语句的生成，以适应特定的业务逻辑和查询需求。以下是SQL注入器的一些示例使用场景和它能实现的功能：

自定义查询方法：当标准的CRUD操作无法满足复杂的查询需求时，可以通过SQL注入器添加自定义的查询方法。

复杂数据处理：在需要进行复杂的数据处理，如多表联结、子查询、聚合函数等时，SQL注入器可以帮助生成相应的SQL语句。

性能优化：通过自定义SQL语句，可以针对特定的查询场景进行性能优化。

数据权限控制：在需要根据用户权限动态生成SQL语句时，SQL注入器可以用来实现数据权限的控制。

遗留系统迁移：在将遗留系统迁移到MyBatis-Plus时，可能需要保留原有的SQL语句结构，SQL注入器可以帮助实现这一过渡。

注入自定义SQL方法：通过实现ISqlInjector接口，可以注入自定义的SQL方法到MyBatis容器中，这些方法可以是任何复杂的SQL查询。

扩展BaseMapper：可以在继承BaseMapper的基础上，通过SQL注入器添加额外的查询方法，这些方法将自动被MyBatis-Plus识别和使用。

灵活的SQL生成：SQL注入器提供了灵活的SQL生成机制，可以根据业务需求生成各种SQL语句，包括但不限于SELECT、INSERT、UPDATE、DELETE等。

集成第三方数据库功能：如果需要使用数据库的特定功能，如存储过程、触发器等，SQL注入器可以帮助生成调用这些功能的SQL语句。

动态SQL支持：在某些场景下，SQL语句需要根据运行时的条件动态生成，SQL注入器可以支持这种动态SQL的生成。

通过SQL注入器，MyBatis-Plus提供了一个强大的扩展点，使得开发者能够根据项目的具体需求，灵活地定制和优化SQL语句，从而提高应用的性能和适应性。

在MyBatis-Plus中，sqlInjector 配置是一个全局配置项，用于指定一个实现了 ISqlInjector 接口的类，该类负责将自定义的SQL方法注入到MyBatis的Mapper接口中。

默认的注入器实现是 DefaultSqlInjector，你可以参考它来创建自己的注入器。

以下是如何配置 sqlInjector 的示例。

根据提供的参考信息，我们可以看到如何在MyBatis-Plus中实现自定义的全局方法，包括逻辑删除、自动填充以及自定义的insert和insertBatch方法。下面是一个更详细的步骤说明和示例代码：

首先，你需要定义自定义方法的SQL语句。这通常在继承了AbstractMethod的类中完成，例如MysqlInsertAllBatch。

接下来，你需要创建一个类来继承DefaultSqlInjector，并重写getMethodList方法来注册你的自定义方法。

然后，你需要在你的BaseMapper接口中定义自定义的方法。

最后，你需要在配置文件中指定你的自定义SQL注入器。

通过以上步骤，你就可以在MyBatis-Plus中成功地实现自定义的全局方法了。记得在实际使用中，根据你的业务需求调整SQL语句和方法的实现。

参考 自定义 BaseMapper 示例，你可以找到如何创建自定义的 SQL 注入器和如何在项目中使用它们的详细步骤。

通过这种方式，MyBatis-Plus 允许你扩展其功能，以满足特定的业务需求，同时保持代码的整洁和可维护性。




**Examples:**

Example 1 (xml):
```typescript
public interface ISqlInjector {
    /**     * 检查SQL是否已经注入(已经注入过不再注入)     *     * @param builderAssistant mapper 构建助手     * @param mapperClass      mapper 接口的 class 对象     */    void inspectInject(MapperBuilderAssistant builderAssistant, Class<?> mapperClass);}
```

Example 2 (java):
```java
public class MysqlInsertAllBatch extends AbstractMethod {
    /**     * @since 3.5.0     */    public MysqlInsertAllBatch() {        super("mysqlInsertAllBatch");    }
    @Override    public MappedStatement injectMappedStatement(Class<?> mapperClass, Class<?> modelClass, TableInfo tableInfo) {     // 定义SQL语句 (主键+普通字段)  insert into table(....) values(....),(....)        String sql = "INSERT INTO " + tableInfo.getTableName() + "(" + tableInfo.getKeyColumn() + "," +                tableInfo.getFieldList().stream().map(TableFieldInfo::getColumn).collect(Collectors.joining(",")) + ") VALUES ";        String value = "(" + "#{" + ENTITY + DOT + tableInfo.getKeyProperty() + "}" + ","                + tableInfo.getFieldList().stream().map(tableFieldInfo -> "#{" + ENTITY + DOT + tableFieldInfo.getProperty() + "}")                .collect(Collectors.joining(",")) + ")";        String valuesScript = SqlScriptUtils.convertForeach(value, "list", null, ENTITY, COMMA);        SqlSource sqlSource = super.createSqlSource(configuration, "<script>" + sql + valuesScript + "</script>", modelClass);        KeyGenerator keyGenerator = tableInfo.getIdType() == IdType.AUTO ? Jdbc3KeyGenerator.INSTANCE : NoKeyGenerator.INSTANCE;        // 第三个参数必须和baseMapper的自定义方法名一致        return this.addInsertMappedStatement(mapperClass, modelClass, this.methodName, sqlSource, keyGenerator,tableInfo.getKeyProperty(), tableInfo.getKeyColumn());    }}
```

Example 3 (java):
```java
public class MyLogicSqlInjector extends DefaultSqlInjector {
    @Override    public List<AbstractMethod> getMethodList(Class<?> mapperClass) {        List<AbstractMethod> methodList = super.getMethodList(mapperClass);        methodList.add(new DeleteAll());        methodList.add(new MyInsertAll());        methodList.add(new MysqlInsertAllBatch());        return methodList;    }}
```

Example 4 (gdscript):
```gdscript
public interface MyBaseMapper<T> extends BaseMapper<T> {
    Integer deleteAll();
    int myInsertAll(T entity);
    int mysqlInsertAllBatch(@Param("list") List<T> batchList);}
```

---

## 自动填充字段 | MyBatis-Plus

**URL:** https://baomidou.com/guides/auto-fill-field

**Contents:**
- 自动填充字段
- 原理概述
- 使用步骤
  - 1. 定义实体类
  - 2. 实现 MetaObjectHandler
  - 3. 配置自动填充处理器
- 注意事项
- 参数填充示例
- 无法填充示例
- FieldFill 枚举

MyBatis-Plus 提供了一个便捷的自动填充功能，用于在插入或更新数据时自动填充某些字段，如创建时间、更新时间等。以下是如何使用这一功能的详细说明。

自动填充功能通过实现 com.baomidou.mybatisplus.core.handlers.MetaObjectHandler 接口来实现。你需要创建一个类来实现这个接口，并在其中定义插入和更新时的填充逻辑。

在实体类中，你需要使用 @TableField 注解来标记哪些字段需要自动填充，并指定填充的策略。

创建一个类来实现 MetaObjectHandler 接口，并重写 insertFill 和 updateFill 方法。

确保你的 MyMetaObjectHandler 类被 Spring 管理，可以通过 @Component 或 @Bean 注解来实现。

通过以上步骤，你可以轻松地在 MyBatis-Plus 中实现自动填充功能，提高开发效率。




**Examples:**

Example 1 (csharp):
```csharp
public class User {    @TableField(fill = FieldFill.INSERT)    private String createTime;
    @TableField(fill = FieldFill.UPDATE)    private String updateTime;
    // 其他字段...}
```

Example 2 (java):
```java
// java example@Slf4j@Componentpublic class MyMetaObjectHandler implements MetaObjectHandler {
    @Override    public void insertFill(MetaObject metaObject) {        log.info("开始插入填充...");        this.strictInsertFill(metaObject, "createUserId", Long.class, 123456L)        this.strictInsertFill(metaObject, "createTime", LocalDateTime.class, LocalDateTime.now());    }
    @Override    public void updateFill(MetaObject metaObject) {        log.info("开始更新填充...");        this.strictInsertFill(metaObject, "updateUserId", Long.class, 123456L)        this.strictUpdateFill(metaObject, "updateTime", LocalDateTime.class, LocalDateTime.now());    }}
```

Example 3 (lua):
```lua
// kotlin example@Componentclass MyMetaObjectHandler : MetaObjectHandler {
    private val log = LoggerFactory.getLogger(MyMetaObjectHandler::class.java)
    // 注意将kotlin类型转为java类型请使用 xxx::class.javaObjectType，防止部分类型使用xxx::class.java转换为基本类型导致类型不一致无法填充    override fun insertFill(metaObject: MetaObject) {        log.info("开始插入填充...");        this.strictInsertFill(metaObject, "createUserId", Long::class.javaObjectType, 123456L)        this.strictInsertFill(metaObject, "createTime", LocalDateTime::class.javaObjectType, LocalDateTime.now())    }
    override fun updateFill(metaObject: MetaObject) {        log.info("开始更新填充...");        this.strictUpdateFill(metaObject, "updateUserId", Long::class.javaObjectType, 123456L)        this.strictUpdateFill(metaObject, "updateTime", LocalDateTime::class.javaObjectType, LocalDateTime.now())    }
}
```

Example 4 (elixir):
```elixir
// 插入填充示例insertFillByCustomMethod1(H2User h2User);insertFillByCustomMethod8(H2User[] h2Users);insertFillByCustomMethod4(Collection<H2User> h2User);
// 更新填充示例updateFillByCustomMethod2(@Param("coll") Collection<Long> ids, @Param("et") H2User h2User);updateFillByCustomMethod4(@Param("colls") Collection<Long> ids, @Param("et") H2User h2User);
```

---

## SQL注入器 | MyBatis-Plus

**URL:** https://baomidou.com/guides/sql-injector/

**Contents:**
- SQL注入器
- 注入器配置
- 自定义全局方法攻略
  - 步骤 1: 定义SQL
  - 步骤 2: 注册自定义方法
  - 步骤 3: 定义BaseMapper
  - 步骤 4: 配置SqlInjector
    - 在 application.yml 中配置
    - 在 application.properties 中配置
  - 注意事项

MyBatis-Plus 提供了灵活的机制来注入自定义的 SQL 方法，这通过 sqlInjector 全局配置实现。通过实现 ISqlInjector 接口或继承 AbstractSqlInjector 抽象类，你可以注入自定义的通用方法到 MyBatis 容器中。

SQL注入器允许开发者扩展和定制SQL语句的生成，以适应特定的业务逻辑和查询需求。以下是SQL注入器的一些示例使用场景和它能实现的功能：

自定义查询方法：当标准的CRUD操作无法满足复杂的查询需求时，可以通过SQL注入器添加自定义的查询方法。

复杂数据处理：在需要进行复杂的数据处理，如多表联结、子查询、聚合函数等时，SQL注入器可以帮助生成相应的SQL语句。

性能优化：通过自定义SQL语句，可以针对特定的查询场景进行性能优化。

数据权限控制：在需要根据用户权限动态生成SQL语句时，SQL注入器可以用来实现数据权限的控制。

遗留系统迁移：在将遗留系统迁移到MyBatis-Plus时，可能需要保留原有的SQL语句结构，SQL注入器可以帮助实现这一过渡。

注入自定义SQL方法：通过实现ISqlInjector接口，可以注入自定义的SQL方法到MyBatis容器中，这些方法可以是任何复杂的SQL查询。

扩展BaseMapper：可以在继承BaseMapper的基础上，通过SQL注入器添加额外的查询方法，这些方法将自动被MyBatis-Plus识别和使用。

灵活的SQL生成：SQL注入器提供了灵活的SQL生成机制，可以根据业务需求生成各种SQL语句，包括但不限于SELECT、INSERT、UPDATE、DELETE等。

集成第三方数据库功能：如果需要使用数据库的特定功能，如存储过程、触发器等，SQL注入器可以帮助生成调用这些功能的SQL语句。

动态SQL支持：在某些场景下，SQL语句需要根据运行时的条件动态生成，SQL注入器可以支持这种动态SQL的生成。

通过SQL注入器，MyBatis-Plus提供了一个强大的扩展点，使得开发者能够根据项目的具体需求，灵活地定制和优化SQL语句，从而提高应用的性能和适应性。

在MyBatis-Plus中，sqlInjector 配置是一个全局配置项，用于指定一个实现了 ISqlInjector 接口的类，该类负责将自定义的SQL方法注入到MyBatis的Mapper接口中。

默认的注入器实现是 DefaultSqlInjector，你可以参考它来创建自己的注入器。

以下是如何配置 sqlInjector 的示例。

根据提供的参考信息，我们可以看到如何在MyBatis-Plus中实现自定义的全局方法，包括逻辑删除、自动填充以及自定义的insert和insertBatch方法。下面是一个更详细的步骤说明和示例代码：

首先，你需要定义自定义方法的SQL语句。这通常在继承了AbstractMethod的类中完成，例如MysqlInsertAllBatch。

接下来，你需要创建一个类来继承DefaultSqlInjector，并重写getMethodList方法来注册你的自定义方法。

然后，你需要在你的BaseMapper接口中定义自定义的方法。

最后，你需要在配置文件中指定你的自定义SQL注入器。

通过以上步骤，你就可以在MyBatis-Plus中成功地实现自定义的全局方法了。记得在实际使用中，根据你的业务需求调整SQL语句和方法的实现。

参考 自定义 BaseMapper 示例，你可以找到如何创建自定义的 SQL 注入器和如何在项目中使用它们的详细步骤。

通过这种方式，MyBatis-Plus 允许你扩展其功能，以满足特定的业务需求，同时保持代码的整洁和可维护性。




**Examples:**

Example 1 (xml):
```typescript
public interface ISqlInjector {
    /**     * 检查SQL是否已经注入(已经注入过不再注入)     *     * @param builderAssistant mapper 构建助手     * @param mapperClass      mapper 接口的 class 对象     */    void inspectInject(MapperBuilderAssistant builderAssistant, Class<?> mapperClass);}
```

Example 2 (java):
```java
public class MysqlInsertAllBatch extends AbstractMethod {
    /**     * @since 3.5.0     */    public MysqlInsertAllBatch() {        super("mysqlInsertAllBatch");    }
    @Override    public MappedStatement injectMappedStatement(Class<?> mapperClass, Class<?> modelClass, TableInfo tableInfo) {     // 定义SQL语句 (主键+普通字段)  insert into table(....) values(....),(....)        String sql = "INSERT INTO " + tableInfo.getTableName() + "(" + tableInfo.getKeyColumn() + "," +                tableInfo.getFieldList().stream().map(TableFieldInfo::getColumn).collect(Collectors.joining(",")) + ") VALUES ";        String value = "(" + "#{" + ENTITY + DOT + tableInfo.getKeyProperty() + "}" + ","                + tableInfo.getFieldList().stream().map(tableFieldInfo -> "#{" + ENTITY + DOT + tableFieldInfo.getProperty() + "}")                .collect(Collectors.joining(",")) + ")";        String valuesScript = SqlScriptUtils.convertForeach(value, "list", null, ENTITY, COMMA);        SqlSource sqlSource = super.createSqlSource(configuration, "<script>" + sql + valuesScript + "</script>", modelClass);        KeyGenerator keyGenerator = tableInfo.getIdType() == IdType.AUTO ? Jdbc3KeyGenerator.INSTANCE : NoKeyGenerator.INSTANCE;        // 第三个参数必须和baseMapper的自定义方法名一致        return this.addInsertMappedStatement(mapperClass, modelClass, this.methodName, sqlSource, keyGenerator,tableInfo.getKeyProperty(), tableInfo.getKeyColumn());    }}
```

Example 3 (java):
```java
public class MyLogicSqlInjector extends DefaultSqlInjector {
    @Override    public List<AbstractMethod> getMethodList(Class<?> mapperClass) {        List<AbstractMethod> methodList = super.getMethodList(mapperClass);        methodList.add(new DeleteAll());        methodList.add(new MyInsertAll());        methodList.add(new MysqlInsertAllBatch());        return methodList;    }}
```

Example 4 (gdscript):
```gdscript
public interface MyBaseMapper<T> extends BaseMapper<T> {
    Integer deleteAll();
    int myInsertAll(T entity);
    int mysqlInsertAllBatch(@Param("list") List<T> batchList);}
```

---

## 条件构造器 | MyBatis-Plus

**URL:** https://baomidou.com/guides/wrapper/

**Contents:**
- 条件构造器
- 功能详解
  - allEq
    - 使用范围
    - 方法签名
    - 参数说明
    - 示例
  - eq
    - 使用范围
    - 方法签名

MyBatis-Plus 提供了一套强大的条件构造器（Wrapper），用于构建复杂的数据库查询条件。Wrapper 类允许开发者以链式调用的方式构造查询条件，无需编写繁琐的 SQL 语句，从而提高开发效率并减少 SQL 注入的风险。

在 MyBatis-Plus 中，Wrapper 类是构建查询和更新条件的核心工具。以下是主要的 Wrapper 类及其功能：

AbstractWrapper：这是一个抽象基类，提供了所有 Wrapper 类共有的方法和属性。它定义了条件构造的基本逻辑，包括字段（column）、值（value）、操作符（condition）等。所有的 QueryWrapper、UpdateWrapper、LambdaQueryWrapper 和 LambdaUpdateWrapper 都继承自 AbstractWrapper。

QueryWrapper：专门用于构造查询条件，支持基本的等于、不等于、大于、小于等各种常见操作。它允许你以链式调用的方式添加多个查询条件，并且可以组合使用 and 和 or 逻辑。

UpdateWrapper：用于构造更新条件，可以在更新数据时指定条件。与 QueryWrapper 类似，它也支持链式调用和逻辑组合。使用 UpdateWrapper 可以在不创建实体对象的情况下，直接设置更新字段和条件。

LambdaQueryWrapper：这是一个基于 Lambda 表达式的查询条件构造器，它通过 Lambda 表达式来引用实体类的属性，从而避免了硬编码字段名。这种方式提高了代码的可读性和可维护性，尤其是在字段名可能发生变化的情况下。

LambdaUpdateWrapper：类似于 LambdaQueryWrapper，LambdaUpdateWrapper 是基于 Lambda 表达式的更新条件构造器。它允许你使用 Lambda 表达式来指定更新字段和条件，同样避免了硬编码字段名的问题。

MyBatis-Plus 的 Wrapper 类是构建复杂查询和更新条件的关键工具。它允许开发者以链式调用的方式构造 SQL 的 WHERE 子句，提供了极大的灵活性和便利性。

以下是对 Wrapper 功能的提示和注意事项。

条件判断：Wrapper 方法通常接受一个 boolean 类型的参数，用于决定是否将该条件加入到最终的 SQL 中。例如：

默认行为：如果某个方法没有显式提供 boolean 类型的参数，则默认为 true，即条件总是会被加入到 SQL 中。

泛型参数：Wrapper 类是泛型类，其中 Param 通常指的是 Wrapper 的子类实例，如 QueryWrapper、UpdateWrapper 等。

字段引用：在 LambdaWrapper 中，R 代表的是一个函数，用于引用实体类的属性，例如 Entity::getId。而在普通 Wrapper 中，R 代表的是数据库字段名。

字段名注意事项：当 R 具体类型为 String 时，表示的是数据库字段名，而不是实体类数据字段名。如果字段名是数据库关键字，需要使用转义符包裹。

集合参数：如果方法的参数是 Map 或 List，当它们为空时，对应的 SQL 条件不会被加入到最终的 SQL 中。

学习资源：对于不熟悉的函数式编程概念，可以参考学习资源进行学习。

RPC 调用中的 Wrapper：不支持也不赞成在 RPC 调用中传输 Wrapper 对象。Wrapper 对象通常包含大量信息，不适合作为传输对象。正确的做法是定义一个 DTO（数据传输对象）进行传输，然后在被调用方根据 DTO 执行相应的操作。

维护性：避免在 Controller 层使用 Map 接收值，这种做法虽然开发时方便，但会给后续的维护带来困难。

问题反馈：不接受任何关于 RPC 传输 Wrapper 报错相关的 issue 或 pr。

安全性： QueryWrapper UpdateWrapper 字段部分，如有允许 前端传入 SQL 片段 这可能会导致 SQL 注入风险 需要校验，更多查看 预防安全漏洞。

QueryWrapper(LambdaQueryWrapper) 和 UpdateWrapper(LambdaUpdateWrapper) 的父类 用于生成 sql 的 where 条件, entity 属性也用于生成 sql 的 where 条件 注意：entity 生成的 where 条件与 使用各个 api 生成的 where 条件没有任何关联行为

allEq 方法是 MyBatis-Plus 中用于构建查询条件的方法之一，它允许我们通过一个 Map 来设置多个字段的相等条件。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

带过滤器的普通 Wrapper (QueryWrapper)：

带过滤器的 Lambda Wrapper (LambdaQueryWrapper)：

eq 方法是 MyBatis-Plus 中用于构建查询条件的基本方法之一，它用于设置单个字段的相等条件。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

ne 方法是 MyBatis-Plus 中用于构建查询条件的基本方法之一，它用于设置单个字段的不相等条件。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

gt 方法是 MyBatis-Plus 中用于构建查询条件的基本方法之一，它用于设置单个字段的大于条件。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

ge 方法是 MyBatis-Plus 中用于构建查询条件的基本方法之一，它用于设置单个字段的大于等于条件。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

lt 方法是 MyBatis-Plus 中用于构建查询条件的基本方法之一，它用于设置单个字段的小于条件。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

le 方法是 MyBatis-Plus 中用于构建查询条件的基本方法之一，它用于设置单个字段的小于等于条件。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

between 方法是 MyBatis-Plus 中用于构建查询条件的基本方法之一，它用于设置单个字段的 BETWEEN 条件。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

notBetween 方法是 MyBatis-Plus 中用于构建查询条件的另一个基本方法，它用于设置单个字段的 NOT BETWEEN 条件。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

like 方法是 MyBatis-Plus 中用于构建模糊查询条件的基本方法之一，它用于设置单个字段的 LIKE 条件。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

notLike 方法是 MyBatis-Plus 中用于构建模糊查询条件的另一个基本方法，它用于设置单个字段的 NOT LIKE 条件。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

likeLeft 方法是 MyBatis-Plus 中用于构建模糊查询条件的基本方法之一，它用于设置单个字段的右模糊匹配条件。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

通过上述优化，likeLeft 方法的文档更加清晰地展示了其用法、参数说明、示例以及注意事项，使得开发者能够更容易理解和正确使用该方法。

likeRight 方法是 MyBatis-Plus 中用于构建模糊查询条件的基本方法之一，它用于设置单个字段的左模糊匹配条件。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

notLikeLeft 方法是 MyBatis-Plus 中用于构建模糊查询条件的另一个基本方法，它用于设置单个字段的非右模糊匹配条件。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

notLikeRight 方法是 MyBatis-Plus 中用于构建模糊查询条件的另一个基本方法，它用于设置单个字段的非左模糊匹配条件。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

通过上述优化，notLikeRight 方法的文档更加清晰地展示了其用法、参数说明、示例以及注意事项，使得开发者能够更容易理解和正确使用该方法。

isNull 方法是 MyBatis-Plus 中用于构建查询条件的基本方法之一，它用于设置单个字段的 IS NULL 条件。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

in 方法是 MyBatis-Plus 中用于构建查询条件的基本方法之一，它用于设置单个字段的 IN 条件，即字段的值在给定的集合中。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

notIn 方法是 MyBatis-Plus 中用于构建查询条件的基本方法之一，它用于设置单个字段的 NOT IN 条件，即字段的值不在给定的集合中。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

inSql 方法是 MyBatis-Plus 中用于构建查询条件的高级方法之一，它用于设置单个字段的 IN 条件，但与 in 方法不同的是，inSql 允许你直接使用 SQL 语句来生成 IN 子句中的值集合。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

notInSql 方法是 MyBatis-Plus 中用于构建查询条件的高级方法之一，它用于设置单个字段的 NOT IN 条件，但与 notIn 方法不同的是，notInSql 允许你直接使用 SQL 语句来生成 NOT IN 子句中的值集合。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

eqSql 方法是 MyBatis-Plus 中用于构建查询条件的高级方法之一，允许你设置一个字段等于（EQ）某个 SQL 语句的结果。这个方法特别适用于需要将字段值与子查询结果进行比较的场景。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

gtSql 方法是 MyBatis-Plus 中用于构建查询条件的高级方法之一，允许你设置一个字段大于（GT）某个 SQL 语句的结果。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

geSql 方法是 MyBatis-Plus 中用于构建查询条件的高级方法之一，允许你设置一个字段大于等于（GE）某个 SQL 语句的结果。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

ltSql 方法是 MyBatis-Plus 中用于构建查询条件的高级方法之一，允许你设置一个字段小于（LT）某个 SQL 语句的结果。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

leSql 方法是 MyBatis-Plus 中用于构建查询条件的高级方法之一，允许你设置一个字段小于等于（LE）某个 SQL 语句的结果。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

groupBy 方法是 MyBatis-Plus 中用于构建查询条件的高级方法之一，它用于设置查询结果的分组条件。通过指定一个或多个字段，groupBy 方法可以生成 SQL 语句中的 GROUP BY 子句。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

orderByAsc 方法是 MyBatis-Plus 中用于构建查询条件的高级方法之一，它用于设置查询结果的升序排序条件。通过指定一个或多个字段，orderByAsc 方法可以生成 SQL 语句中的 ORDER BY 子句，并指定升序排序。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

orderByDesc 方法是 MyBatis-Plus 中用于构建查询条件的高级方法之一，它用于设置查询结果的降序排序条件。通过指定一个或多个字段，orderByDesc 方法可以生成 SQL 语句中的 ORDER BY 子句，并指定降序排序。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

orderBy 方法是 MyBatis-Plus 中用于构建查询条件的高级方法之一，它用于设置查询结果的排序条件。通过指定一个或多个字段以及排序方向（升序或降序），orderBy 方法可以生成 SQL 语句中的 ORDER BY 子句。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

having 方法是 MyBatis-Plus 中用于构建查询条件的高级方法之一，它用于设置 HAVING 子句，通常与 GROUP BY 一起使用，用于对分组后的数据进行条件筛选。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

func 方法是 MyBatis-Plus 中用于构建查询条件的高级方法之一，它提供了一种在链式调用中根据条件执行不同查询操作的机制。通过传入一个 Consumer 函数式接口，func 方法允许你在不中断链式调用的情况下，根据条件执行不同的查询构建逻辑。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

or 方法是 MyBatis-Plus 中用于构建查询条件的基本方法之一，它用于在查询条件中添加 OR 逻辑。通过调用 or 方法，可以改变后续查询条件的连接方式，从默认的 AND 连接变为 OR 连接。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

and 方法是 MyBatis-Plus 中用于构建查询条件的基本方法之一，它用于在查询条件中添加 AND 逻辑。通过调用 and 方法，可以创建 AND 嵌套条件，即在一个 AND 逻辑块中包含多个查询条件。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

nested 方法是 MyBatis-Plus 中用于构建查询条件的高级方法之一，它用于创建一个独立的查询条件块，不带默认的 AND 或 OR 逻辑。通过调用 nested 方法，可以在查询条件中添加一个嵌套的子句，该子句可以包含多个查询条件，并且可以被外部查询条件通过 AND 或 OR 连接。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

apply 方法是 MyBatis-Plus 中用于构建查询条件的高级方法之一，它允许你直接拼接 SQL 片段到查询条件中。这个方法特别适用于需要使用数据库函数或其他复杂 SQL 构造的场景。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

last 方法是 MyBatis-Plus 中用于构建查询条件的高级方法之一，它允许你直接在查询的最后添加一个 SQL 片段，而不受 MyBatis-Plus 的查询优化规则影响。这个方法应该谨慎使用，因为它可能会绕过 MyBatis-Plus 的查询优化。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

exists 方法是 MyBatis-Plus 中用于构建查询条件的高级方法之一，它用于在查询中添加一个 EXISTS 子查询。通过调用 exists 方法，可以将一个完整的 SQL 子查询作为 EXISTS 条件添加到主查询中。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

notExists 方法是 MyBatis-Plus 中用于构建查询条件的高级方法之一，它用于在查询中添加一个 NOT EXISTS 子查询。通过调用 notExists 方法，可以将一个完整的 SQL 子查询作为 NOT EXISTS 条件添加到主查询中。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

select 方法是 MyBatis-Plus 中用于构建查询条件的高级方法之一，它用于设置查询的字段。通过调用 select 方法，可以指定在查询结果中包含哪些字段，从而实现字段级别的查询定制。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

使用 Predicate 过滤字段的示例：

set 方法是 MyBatis-Plus 中用于构建更新操作的高级方法之一，它用于设置更新语句中的 SET 字段。通过调用 set 方法，可以指定在更新操作中要修改的字段及其新值。

普通 Wrapper (UpdateWrapper)：

Lambda Wrapper (LambdaUpdateWrapper)：

setSql 方法是 MyBatis-Plus 中用于构建更新操作的高级方法之一，它允许你直接设置更新语句中的 SET 部分 SQL。通过调用 setSql 方法，可以将一个自定义的 SQL 片段作为 SET 子句添加到更新语句中。

setIncrBy 方法是 MyBatis-Plus 中用于更新操作的高级方法之一，它允许你指定一个字段，并使其在数据库中的值增加指定的数值。这个方法特别适用于需要对数值字段进行增量操作的场景。

普通 Wrapper (UpdateWrapper)：

Lambda Wrapper (LambdaUpdateWrapper)：

setDecrBy 方法是 MyBatis-Plus 中用于更新操作的高级方法之一，它允许你指定一个字段，并使其在数据库中的值减少指定的数值。这个方法特别适用于需要对数值字段进行减量操作的场景。

普通 Wrapper (UpdateWrapper)：

Lambda Wrapper (LambdaUpdateWrapper)：

lambda 方法是一个便捷的方法，它允许你从 QueryWrapper 或 UpdateWrapper 对象中获取对应的 LambdaQueryWrapper 或 LambdaUpdateWrapper 对象。这样，你就可以使用 Lambda 表达式来构建查询或更新条件，使得代码更加简洁和类型安全。

从 QueryWrapper 获取 LambdaQueryWrapper：

从 UpdateWrapper 获取 LambdaUpdateWrapper：

在 wrapper 中使用 typeHandler 需要特殊处理利用 formatSqlMaybeWithParam 方法

通过使用 MyBatis-Plus 的 Wrapper 条件构造器，开发者可以更加高效地构建复杂的数据库查询条件，同时保持代码的简洁性和安全性。以下是一些注意事项与推荐做法：

MyBatis-Plus 提供了 Wrappers 类，它是一个静态工厂类，用于快速创建 QueryWrapper、UpdateWrapper、LambdaQueryWrapper 和 LambdaUpdateWrapper 的实例。使用 Wrappers 可以减少代码量，提高开发效率。

Wrapper 实例不是线程安全的，因此建议在每次使用时创建新的 Wrapper 实例。这样可以避免多线程环境下的数据竞争和潜在的错误。

通过遵循这些最佳实践，开发者可以更加安全、高效地使用 MyBatis-Plus 的 Wrapper 条件构造器，构建出既安全又易于维护的数据库操作代码。

MyBatis-Plus 提供了强大的 Wrapper 条件构造器，允许开发者自定义 SQL 语句，以满足更复杂的数据库查询需求。为了使用这一功能，请确保你的 mybatis-plus 版本不低于 3.0.7。

以下是一个使用 Wrapper 自定义 SQL 的示例：

在上述示例中，我们定义了一个 selectByCustomSql 方法，它使用了一个自定义的 SQL 语句，并通过 ${ew.customSqlSegment} 引入了 Wrapper 对象生成的 SQL 片段。

要使用自定义 SQL，只需调用上述方法并传入一个 Wrapper 对象：

在这个例子中，selectByCustomSql 方法将执行一个带有 where 条件的查询，该条件由传入的 queryWrapper 对象生成。

通过这种方式，你可以灵活地结合 MyBatis-Plus 的 Wrapper 功能和自定义 SQL，以满足各种复杂的数据库操作需求。

在Kotlin中定义持久化对象时，我们应当遵循一些最佳实践，以确保代码的清晰性和可维护性。以下是一个使用MyBatis-Plus的示例，展示了如何定义一个持久化对象：

注意：上述代码中的@TableId和@TableField注解是为了展示MyBatis-Plus的使用，并非必须。所有成员变量都应定义为可空类型，并赋予初始值null，以便在类似Java中的updateSelective场景中使用。

不推荐使用data class或全参数构造方法，因为这可能导致在创建空对象时需要提供不必要的null值。

Kotlin支持QueryWrapper和UpdateWrapper，但不支持LambdaQueryWrapper和LambdaUpdateWrapper。如果需要使用Lambda风格的Wrapper，可以使用KtQueryWrapper和KtUpdateWrapper。

MyBatis-Plus提供了两种风格的链式调用：普通链式调用和Lambda式链式调用。需要注意的是，Lambda式链式调用不支持Kotlin。

通过遵循这些最佳实践，我们可以确保Kotlin中的持久化对象定义既清晰又易于维护，同时充分利用MyBatis-Plus提供的功能。




**Examples:**

Example 1 (julia):
```julia
queryWrapper.like(StringUtils.isNotBlank(name), Entity::getName, name)            .eq(age != null && age >= 0, Entity::getAge, age);
```

Example 2 (xml):
```typescript
// 设置所有字段的相等条件，如果字段值为null，则根据null2IsNull参数决定是否设置为IS NULLallEq(Map<String, Object> params)allEq(Map<String, Object> params, boolean null2IsNull)allEq(boolean condition, Map<String, Object> params, boolean null2IsNull)
// 设置所有字段的相等条件，通过filter过滤器决定哪些字段应该被包含，如果字段值为null，则根据null2IsNull参数决定是否设置为IS NULLallEq(BiPredicate<String, Object> filter, Map<String, Object> params)allEq(BiPredicate<String, Object> filter, Map<String, Object> params, boolean null2IsNull)allEq(boolean condition, BiPredicate<String, Object> filter, Map<String, Object> params, boolean null2IsNull)
```

Example 3 (xml):
```typescript
QueryWrapper<User> queryWrapper = new QueryWrapper<>();queryWrapper.allEq(Map.of("id", 1, "name", "老王", "age", null));
```

Example 4 (gradle):
```typescript
LambdaQueryWrapper<User> lambdaQueryWrapper = new LambdaQueryWrapper<>();lambdaQueryWrapper.allEq(Map.of("id", 1, "name", "老王", "age", null));
```

---

## 自动维护DDL | MyBatis-Plus

**URL:** https://baomidou.com/guides/auto-ddl/

**Contents:**
- 自动维护DDL
- 功能概述
- 注意事项
- 代码示例
- 自定义运行器

在MyBatis-Plus的3.5.3+版本中，引入了一项强大的功能：数据库DDL（数据定义语言）表结构的自动维护。这一功能通过执行SQL脚本来实现数据库模式的初始化和升级，与传统的flyway工具相比，它不仅支持分表库，还能够控制代码执行SQL脚本的过程。

以下是一个使用MyBatis-Plus自动维护DDL的Java组件示例：

在这个示例中，我们定义了一个MysqlDdl组件，它实现了IDdl接口，并提供了要执行的SQL脚本文件列表。通过调用ShardingKey.change方法，我们可以切换到mysql的从库，并使用ddlScript.run方法执行特定的SQL脚本。

通过这种方式，MyBatis-Plus提供了一个高效且自动化的方式来管理数据库的DDL操作，极大地简化了数据库结构的管理和维护工作。

如果集成了MyBatis-Plus的starter的话，会自动实例化一个 DdlApplicationRunner 实例来执行 DDL 脚本。

执行方式为自动提交事务，且忽略错误继续执行（其他脚本参数见如下）。

如果需要自定义控制，请自行注入一个DdlApplicationRunner实例至容器。




**Examples:**

Example 1 (sql):
```sql
@Componentpublic class MysqlDdl implements IDdl {
    /**     * 获取要执行的SQL脚本文件列表     */    @Override    public List<String> getSqlFiles() {        return Arrays.asList(                "db/tag-schema.sql",                // 从`3.5.3.2`版本开始，支持执行存储过程。在文件名后追加`#$$`，其中`$$`是自定义的完整SQL分隔符。                // 存储过程脚本以`END`结尾，并追加分隔符`END;$$`表示脚本结束。                "db/procedure.sql#$$",                "D:\\db\\tag-data.sql"        );    }}
// 切换到mysql从库，执行SQL脚本 (开源版本无此功能)ShardingKey.change("mysqlt2");ddlScript.run(new StringReader("DELETE FROM user;\n" +        "INSERT INTO user (id, username, password, sex, email) VALUES\n" +        "(20, 'Duo', '123456', 0, 'Duo@baomidou.com');"));
```

Example 2 (lua):
```lua
@Bean    public DdlApplicationRunner ddlApplicationRunner(List<IDdl> ddlList) {          DdlApplicationRunner ddlApplicationRunner = new DdlApplicationRunner(ddlList);        // 下面属性自 3.5.11 开始 ...        // 设置是否自动提交 默认: true        ddlApplicationRunner.setAutoCommit(false);        // 设置脚本遇到错误的处理方式 默认: 忽略错误,打印异常 (如果设置为抛出异常,那会终止下一个sql文件处理)        ddlApplicationRunner.setDdlScriptErrorHandler(DdlScriptErrorHandler.ThrowsErrorHandler.INSTANCE);        //是否抛出异常中断下个处理器处理 默认: false        ddlApplicationRunner.setThrowException(true);        ddlApplicationRunner.setScriptRunnerConsumer(scriptRunner -> {            scriptRunner.setLogWriter(null);   // 关闭执行日志打印 默认: System.out            scriptRunner.setErrorLogWriter(null); // 关闭错误日志打印  默认:System.err            scriptRunner.setStopOnError(true); // 遇到异常是否停止            scriptRunner.setRemoveCRs(false); //  是否替换\r\n 为 \n 默认: false        });        return ddlApplicationRunner;    }
```

---

## Mybatis X 插件 | MyBatis-Plus

**URL:** https://baomidou.com/guides/mybatis-x/

**Contents:**
- Mybatis X 插件
  - 安装指南
- 核心功能
  - XML 映射跳转
  - 代码生成
  - 重置模板
  - JPA 风格提示
- 常见问题解答
  - JPA 提示功能无法使用？
  - 生成的表名与预期不符？

MybatisX 是一款专为 IntelliJ IDEA 设计的快速开发插件，旨在提升 MyBatis 与 MyBatis-Plus 框架的开发效率。

如果您觉得 MybatisX 插件对您有帮助，请在插件页面给予五分好评，以支持开发者持续改进。

也欢迎大家参与 MyBatisX 插件的贡献，源码地址：MybatisX 源码

MybatisX 提供了便捷的 XML 映射文件与 Java 接口之间的跳转功能，让开发者能够快速地在两者之间切换，提高开发效率。

通过 MybatisX，您可以轻松地根据数据库表结构生成对应的 Java 实体类、Mapper 接口及 XML 映射文件。

MybatisX 允许您重置代码生成模板，以恢复到默认设置或自定义模板内容。

MybatisX 支持 JPA 风格的代码提示，包括新增、查询、修改和删除操作的自动代码生成。

JPA 提示功能依赖于 Mapper 接口与实体类之间的关联。确保您的 Mapper 满足以下任一条件：

MybatisX 提供了灵活的模板配置选项，允许开发者根据需要自定义代码生成模板。

在 Scratches and Consoles -> Extensions -> MybatisX 目录下，您可以找到默认提供的模板，如 default-all、default、mybatis-plus2、mybatis-plus3 等。

如需重置模板到默认设置，右键点击 MybatisX 目录，选择 Restore Default Extensions。

MybatisX 允许您根据项目需求自定义模板内容，包括实体类、表名、字段信息等。

通过 MybatisX 插件，您可以大幅提升 MyBatis 与 MyBatis-Plus 框架的开发效率，同时享受便捷的代码生成和模板自定义功能。




---

## 批量操作 | MyBatis-Plus

**URL:** https://baomidou.com/guides/batch-operation/

**Contents:**
- 批量操作
- 功能概览
- 类结构说明
  - MybatisBatch<?>
  - MybatisBatch.Method<?>
  - BatchMethod<?>
- 使用步骤
- 返回值说明
- 使用示例
  - execute方法

批量操作是一种高效处理大量数据的技术，它允许开发者一次性执行多个数据库操作，从而减少与数据库的交互次数，提高数据处理的效率和性能。在MyBatis-Plus中，批量操作主要用于以下几个方面：

实际为BatchMethod，简化框架内部操作方法调用。

返回类型：List<BatchResult>

返回内容：每次执行MappedStatement + SQL的操作结果分组。

注意：例如批量根据ID更新，若10条数据中5条更新一个字段，5条更新两个字段，则返回值为容量为2的List，分别存储5条记录的更新情况。

框架提供MybatisBatchUtils进行静态方法调用。

适用于insert, update, delete操作。

注意：跨sqlSession下需注意缓存和数据感知问题。

如果对导入表有更高的性能要求，可以采用执行 SQL LOAD csv 的方式，如下为 MySQL 的示例：




**Examples:**

Example 1 (xml):
```typescript
List<H2User> userList = Arrays.asList(new H2User(2000L, "测试"), new H2User(2001L, "测试"));MybatisBatch<H2User> mybatisBatch = new MybatisBatch<>(sqlSessionFactory, userList);MybatisBatch.Method<H2User> method = new MybatisBatch.Method<>(H2UserMapper.class);mybatisBatch.execute(method.insert());
```

Example 2 (perl):
```perl
List<Long> ids = Arrays.asList(120000L, 120001L);MybatisBatch<Long> mybatisBatch = new MybatisBatch<>(sqlSessionFactory, ids);MybatisBatch.Method<H2User> method = new MybatisBatch.Method<>(H2UserMapper.class);mybatisBatch.execute(method.insert(id -> {    H2User h2User = new H2User();    h2User.setTestId(id);    return h2User;}));
```

Example 3 (elixir):
```elixir
// mapper方法定义@Insert("insert into h2user(name,version) values( #{name}, #{version})")int myInsertWithoutParam(H2User user1);
// 准备数据List<H2User> h2UserList = new ArrayList<>();for (int i = 0; i < 1000; i++) {    h2UserList.add(new H2User("myInsertWithoutParam" + i));}
MybatisBatch<H2User> mybatisBatch = new MybatisBatch<>(sqlSessionFactory, h2UserList);MybatisBatch.Method<H2User> method = new MybatisBatch.Method<>(H2UserMapper.class);mybatisBatch.execute(method.get("myInsertWithoutParam"));
```

Example 4 (elixir):
```elixir
// 带注解的mapper方法定义@Insert("insert into h2user(name,version) values( #{user1.name}, #{user1.version})")int myInsertWithParam(@Param("user1") H2User user1);
// 准备数据List<H2User> h2UserList = new ArrayList<>();for (int i = 0; i < 1000; i++) {    h2UserList.add(new H2User("myInsertWithParam" + i));}
MybatisBatch<H2User> mybatisBatch = new MybatisBatch<>(sqlSessionFactory, h2UserList);MybatisBatch.Method<H2User> method = new MybatisBatch.Method<>(H2UserMapper.class);mybatisBatch.execute(method.get("myInsertWithParam", (user) -> {    Map<String, Object> map = new HashMap<>();    map.put("user1", user);    return map;}));
```

---

## 字段类型处理器 | MyBatis-Plus

**URL:** https://baomidou.com/guides/type-handler/

**Contents:**
- 字段类型处理器
- JSON 字段类型处理器
  - 配置
  - XML 配置对应写法
  - Wrapper 查询中的 TypeHandler 使用
- 自定义类型处理器
  - 创建自定义类型处理器
  - 使用自定义类型处理器

在 MyBatis 中，类型处理器（TypeHandler）扮演着 JavaType 与 JdbcType 之间转换的桥梁角色。它们用于在执行 SQL 语句时，将 Java 对象的值设置到 PreparedStatement 中，或者从 ResultSet 或 CallableStatement 中取出值。

MyBatis-Plus 给大家提供了提供了一些内置的类型处理器，可以通过 TableField 注解快速注入到 MyBatis 容器中，从而简化开发过程。

示例工程：👉 mybatis-plus-sample-typehandler

MyBatis-Plus 内置了多种 JSON 类型处理器，包括 AbstractJsonTypeHandler 及其子类 Fastjson2TypeHandler、FastjsonTypeHandler、GsonTypeHandler、JacksonTypeHandler 等。这些处理器可以将 JSON 字符串与 Java 对象相互转换。

在 XML 映射文件中，可以使用 <result> 元素来指定字段的类型处理器。

从 MyBatis-Plus 3.5.3.2 版本开始，可以在 Wrapper 查询中直接使用 TypeHandler。

通过上述示例，你可以看到 MyBatis-Plus 提供了灵活且强大的类型处理器支持，使得在处理复杂数据类型时更加便捷。在使用时，请确保选择了正确的 JSON 处理器，并引入了相应的 JSON 解析库依赖。

在 MyBatis-Plus 中，除了使用内置的类型处理器外，开发者还可以根据需要自定义类型处理器。

例如，当使用 PostgreSQL 数据库时，可能会遇到 JSONB 类型的字段，这时可以创建一个自定义的类型处理器来处理 JSONB 数据。

以下是一个自定义的 JSONB 类型处理器的示例：

示例工程：👉 mybatis-plus-sample-jsonb

在实体类中，通过 TableField 注解指定自定义的类型处理器：

通过上述步骤，你可以在 MyBatis-Plus 中使用自定义的 JSONB 类型处理器来处理 PostgreSQL 数据库中的 JSONB 类型字段。自定义类型处理器提供了极大的灵活性，使得开发者可以根据具体的数据库特性和业务需求来定制数据处理逻辑。




**Examples:**

Example 1 (csharp):
```csharp
@Data@Accessors(chain = true)@TableName(autoResultMap = true)public class User {    private Long id;
    ...
    /**     * 必须开启映射注解     *     * @TableName(autoResultMap = true)     *     * 选择对应的 JSON 处理器，并确保存在对应的 JSON 解析依赖包     */    @TableField(typeHandler = JacksonTypeHandler.class)    // 或者使用 FastjsonTypeHandler    // @TableField(typeHandler = FastjsonTypeHandler.class)    private OtherInfo otherInfo;}
```

Example 2 (sql):
```sql
<!-- 单个字段的类型处理器配置 --><result column="other_info" jdbcType="VARCHAR" property="otherInfo" typeHandler="com.baomidou.mybatisplus.extension.handlers.JacksonTypeHandler" />
<!-- 多个字段中某个字段的类型处理器配置 --><resultMap id="departmentResultMap" type="com.baomidou...DepartmentVO">    <result property="director" column="director" typeHandler="com.baomidou.mybatisplus.extension.handlers.JacksonTypeHandler" /></resultMap><select id="selectPageVO" resultMap="departmentResultMap">   select id,name,director from department ...</select>
```

Example 3 (xml):
```typescript
Wrappers.<H2User>lambdaQuery()    .apply("name={0,typeHandler=" + H2userNameJsonTypeHandler.class.getCanonicalName() + "}", "{\"id\":101,\"name\":\"Tomcat\"}"))
```

Example 4 (java):
```java
import com.baomidou.mybatisplus.extension.handlers.JacksonTypeHandler;import org.apache.ibatis.type.JdbcType;import org.apache.ibatis.type.MappedJdbcTypes;import org.apache.ibatis.type.MappedTypes;import org.postgresql.util.PGobject;
import java.sql.CallableStatement;import java.sql.PreparedStatement;import java.sql.ResultSet;import java.sql.SQLException;
@MappedTypes({Object.class})@MappedJdbcTypes(JdbcType.VARCHAR)public class JsonbTypeHandler<T> extends JacksonTypeHandler<T> {
    private final Class<T> clazz;
    public JsonbTypeHandler(Class<T> clazz) {        if (clazz == null) {            throw new IllegalArgumentException("Type argument cannot be null");        }        this.clazz = clazz;    }
    // 自3.5.6版本开始支持泛型,需要加上此构造.    public JsonbTypeHandler(Class<?> type, Field field) {        super(type, field);    }
    @Override    public void setNonNullParameter(PreparedStatement ps, int i, T parameter, JdbcType jdbcType) throws SQLException {        PGobject jsonbObject = new PGobject();        jsonbObject.setType("jsonb");        jsonObject.setValue(toJson(parameter));        ps.setObject(i, jsonbObject);    }}
```

---

## 数据安全保护 | MyBatis-Plus

**URL:** https://baomidou.com/guides/security/

**Contents:**
- 数据安全保护
- 配置安全
  - YML 配置加密
  - 密钥加密
  - 如何使用
- 数据安全
- SQL 注入安全保护
  - 自动检查
  - 手动校验

MyBatis-Plus 提供了数据安全保护功能，旨在防止因开发人员流动而导致的敏感信息泄露。从3.3.2版本开始，MyBatis-Plus 支持通过加密配置和数据安全措施来增强数据库的安全性。

MyBatis-Plus 允许你使用加密后的字符串来配置数据库连接信息。在 YML 配置文件中，以 mpw: 开头的配置项将被视为加密内容。

使用 AES 算法生成随机密钥，并对敏感数据进行加密。

自3.5.10开始支持系统属性与环境变量传递密钥.

MyBatis-Plus 提供了字段加密解密和字段脱敏功能，以保护存储在数据库中的敏感数据。

MyBatis-Plus 提供了自动和手动两种方式来检查 SQL 注入风险。

使用 Wrappers.query() 方法时，可以通过 .checkSqlInjection() 开启自动检查。

使用 SqlInjectionUtils.check() 方法进行手动校验。

最好的预防方式仍旧是不允许任何SQL片段由前端传到后台，我们强烈建议不要开放给前端太多的动态 SQL，这样最安全。

通过上述措施，MyBatis-Plus 帮助你构建了一个更加安全的数据库环境，保护了敏感数据不被泄露。




**Examples:**

Example 1 (sass):
```sass
spring:  datasource:    url: mpw:qRhvCwF4GOqjessEB3G+a5okP+uXXr96wcucn2Pev6Bf1oEMZ1gVpPPhdDmjQqoM    password: mpw:Hzy5iliJbwDHhjLs1L0j6w==    username: mpw:Xb+EgsyuYRXw7U7sBJjBpA==
```

Example 2 (unknown):
```unknown
// 生成16位随机AES密钥String randomKey = AES.generateRandomKey();
// 使用随机密钥加密数据String encryptedData = AES.encrypt(data, randomKey);
```

Example 3 (sass):
```sass
// Jar 启动参数示例（在IDEA中设置Program arguments，或在服务器上设置为启动环境变量）--mpw.key=d1104d7c3b616f0b
```

Example 4 (unknown):
```unknown
Wrappers.query()// 开启自动检查 SQL 注入.checkSqlInjection().orderByDesc("任意前端传入字段，我们推荐最好是白名单处理，因为可能存在检查覆盖不全情况")
```

---

## 代码生成器 | MyBatis-Plus

**URL:** https://baomidou.com/guides/new-code-generator/

**Contents:**
- 代码生成器
- 安装
- 生成方式
- 使用
  - 快速生成
  - 交互式生成
- 配置
- 资源

全新的 MyBatis-Plus 代码生成器，通过 builder 模式可以快速生成你想要的代码，快速且优雅，跟随下面的代码一睹为快。

全新的代码生成器添加于 3.5.1 版本，且对历史版本不兼容！如果您用的是 3.5.1 以下的版本，请参考 代码生成器 进行配置与使用。

由于代码生成器用到了模板引擎，请自行引入您喜好的模板引擎。MyBatis-Plus Generator 支持如下模板引擎：

如果您还想使用或适配其他模板引擎，可自行继承 AbstractTemplateEngine 并参考其他模板引擎实现自定义。

如果是已知数据库（无版本兼容问题），请继续按照原有的SQL查询方式继续使用，示例代码如下：

当字段长度为 1 时，无法转换成 Boolean 字段，建议在指定数据库连接时添加 &tinyInt1isBit=true。

当字段长度大于 1 时，默认转换成 Byte，如果想继续转换成 Integer，可使用如下代码：

在 CodeGenerator 中的 main 方法中直接添加生成器代码，并进行相关配置，然后直接运行即可生成代码。

交互式生成在运行之后，会提示您输入相应的内容，等待配置输入完整之后就自动生成相关代码。

如果您需要更多例子可查看 test 包下面的 samples。




**Examples:**

Example 1 (perl):
```perl
FastAutoGenerator.create("url", "username", "password")        .globalConfig(builder -> builder                .author("Baomidou")                .outputDir(Paths.get(System.getProperty("user.dir")) + "/src/main/java")                .commentDate("yyyy-MM-dd")        )        .packageConfig(builder -> builder                .parent("com.baomidou.mybatisplus")                .entity("entity")                .mapper("mapper")                .service("service")                .serviceImpl("service.impl")                .xml("mapper.xml")        )        .strategyConfig(builder -> builder                .entityBuilder()                .enableLombok()        )        .templateEngine(new FreemarkerTemplateEngine())        .execute();
```

Example 2 (xml):
```typescript
<dependency>    <groupId>com.baomidou</groupId>    <artifactId>mybatis-plus-generator</artifactId>    <version>3.5.15</version></dependency>
```

Example 3 (json):
```json
implementation 'com.baomidou:mybatis-plus-generator:3.5.15'
```

Example 4 (lua):
```lua
// MYSQL 示例 切换至SQL查询方式,需要指定好 dbQuery 与 typeConvert 来生成FastAutoGenerator.create("url", "username", "password")                .dataSourceConfig(builder ->                        builder.databaseQueryClass(SQLQuery.class)                                .typeConvert(new MySqlTypeConvert())                                .dbQuery(new MySqlQuery())                )                // Other Config ...
```

---

## 条件构造器 | MyBatis-Plus

**URL:** https://baomidou.com/guides/wrapper

**Contents:**
- 条件构造器
- 功能详解
  - allEq
    - 使用范围
    - 方法签名
    - 参数说明
    - 示例
  - eq
    - 使用范围
    - 方法签名

MyBatis-Plus 提供了一套强大的条件构造器（Wrapper），用于构建复杂的数据库查询条件。Wrapper 类允许开发者以链式调用的方式构造查询条件，无需编写繁琐的 SQL 语句，从而提高开发效率并减少 SQL 注入的风险。

在 MyBatis-Plus 中，Wrapper 类是构建查询和更新条件的核心工具。以下是主要的 Wrapper 类及其功能：

AbstractWrapper：这是一个抽象基类，提供了所有 Wrapper 类共有的方法和属性。它定义了条件构造的基本逻辑，包括字段（column）、值（value）、操作符（condition）等。所有的 QueryWrapper、UpdateWrapper、LambdaQueryWrapper 和 LambdaUpdateWrapper 都继承自 AbstractWrapper。

QueryWrapper：专门用于构造查询条件，支持基本的等于、不等于、大于、小于等各种常见操作。它允许你以链式调用的方式添加多个查询条件，并且可以组合使用 and 和 or 逻辑。

UpdateWrapper：用于构造更新条件，可以在更新数据时指定条件。与 QueryWrapper 类似，它也支持链式调用和逻辑组合。使用 UpdateWrapper 可以在不创建实体对象的情况下，直接设置更新字段和条件。

LambdaQueryWrapper：这是一个基于 Lambda 表达式的查询条件构造器，它通过 Lambda 表达式来引用实体类的属性，从而避免了硬编码字段名。这种方式提高了代码的可读性和可维护性，尤其是在字段名可能发生变化的情况下。

LambdaUpdateWrapper：类似于 LambdaQueryWrapper，LambdaUpdateWrapper 是基于 Lambda 表达式的更新条件构造器。它允许你使用 Lambda 表达式来指定更新字段和条件，同样避免了硬编码字段名的问题。

MyBatis-Plus 的 Wrapper 类是构建复杂查询和更新条件的关键工具。它允许开发者以链式调用的方式构造 SQL 的 WHERE 子句，提供了极大的灵活性和便利性。

以下是对 Wrapper 功能的提示和注意事项。

条件判断：Wrapper 方法通常接受一个 boolean 类型的参数，用于决定是否将该条件加入到最终的 SQL 中。例如：

默认行为：如果某个方法没有显式提供 boolean 类型的参数，则默认为 true，即条件总是会被加入到 SQL 中。

泛型参数：Wrapper 类是泛型类，其中 Param 通常指的是 Wrapper 的子类实例，如 QueryWrapper、UpdateWrapper 等。

字段引用：在 LambdaWrapper 中，R 代表的是一个函数，用于引用实体类的属性，例如 Entity::getId。而在普通 Wrapper 中，R 代表的是数据库字段名。

字段名注意事项：当 R 具体类型为 String 时，表示的是数据库字段名，而不是实体类数据字段名。如果字段名是数据库关键字，需要使用转义符包裹。

集合参数：如果方法的参数是 Map 或 List，当它们为空时，对应的 SQL 条件不会被加入到最终的 SQL 中。

学习资源：对于不熟悉的函数式编程概念，可以参考学习资源进行学习。

RPC 调用中的 Wrapper：不支持也不赞成在 RPC 调用中传输 Wrapper 对象。Wrapper 对象通常包含大量信息，不适合作为传输对象。正确的做法是定义一个 DTO（数据传输对象）进行传输，然后在被调用方根据 DTO 执行相应的操作。

维护性：避免在 Controller 层使用 Map 接收值，这种做法虽然开发时方便，但会给后续的维护带来困难。

问题反馈：不接受任何关于 RPC 传输 Wrapper 报错相关的 issue 或 pr。

安全性： QueryWrapper UpdateWrapper 字段部分，如有允许 前端传入 SQL 片段 这可能会导致 SQL 注入风险 需要校验，更多查看 预防安全漏洞。

QueryWrapper(LambdaQueryWrapper) 和 UpdateWrapper(LambdaUpdateWrapper) 的父类 用于生成 sql 的 where 条件, entity 属性也用于生成 sql 的 where 条件 注意：entity 生成的 where 条件与 使用各个 api 生成的 where 条件没有任何关联行为

allEq 方法是 MyBatis-Plus 中用于构建查询条件的方法之一，它允许我们通过一个 Map 来设置多个字段的相等条件。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

带过滤器的普通 Wrapper (QueryWrapper)：

带过滤器的 Lambda Wrapper (LambdaQueryWrapper)：

eq 方法是 MyBatis-Plus 中用于构建查询条件的基本方法之一，它用于设置单个字段的相等条件。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

ne 方法是 MyBatis-Plus 中用于构建查询条件的基本方法之一，它用于设置单个字段的不相等条件。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

gt 方法是 MyBatis-Plus 中用于构建查询条件的基本方法之一，它用于设置单个字段的大于条件。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

ge 方法是 MyBatis-Plus 中用于构建查询条件的基本方法之一，它用于设置单个字段的大于等于条件。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

lt 方法是 MyBatis-Plus 中用于构建查询条件的基本方法之一，它用于设置单个字段的小于条件。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

le 方法是 MyBatis-Plus 中用于构建查询条件的基本方法之一，它用于设置单个字段的小于等于条件。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

between 方法是 MyBatis-Plus 中用于构建查询条件的基本方法之一，它用于设置单个字段的 BETWEEN 条件。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

notBetween 方法是 MyBatis-Plus 中用于构建查询条件的另一个基本方法，它用于设置单个字段的 NOT BETWEEN 条件。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

like 方法是 MyBatis-Plus 中用于构建模糊查询条件的基本方法之一，它用于设置单个字段的 LIKE 条件。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

notLike 方法是 MyBatis-Plus 中用于构建模糊查询条件的另一个基本方法，它用于设置单个字段的 NOT LIKE 条件。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

likeLeft 方法是 MyBatis-Plus 中用于构建模糊查询条件的基本方法之一，它用于设置单个字段的右模糊匹配条件。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

通过上述优化，likeLeft 方法的文档更加清晰地展示了其用法、参数说明、示例以及注意事项，使得开发者能够更容易理解和正确使用该方法。

likeRight 方法是 MyBatis-Plus 中用于构建模糊查询条件的基本方法之一，它用于设置单个字段的左模糊匹配条件。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

notLikeLeft 方法是 MyBatis-Plus 中用于构建模糊查询条件的另一个基本方法，它用于设置单个字段的非右模糊匹配条件。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

notLikeRight 方法是 MyBatis-Plus 中用于构建模糊查询条件的另一个基本方法，它用于设置单个字段的非左模糊匹配条件。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

通过上述优化，notLikeRight 方法的文档更加清晰地展示了其用法、参数说明、示例以及注意事项，使得开发者能够更容易理解和正确使用该方法。

isNull 方法是 MyBatis-Plus 中用于构建查询条件的基本方法之一，它用于设置单个字段的 IS NULL 条件。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

in 方法是 MyBatis-Plus 中用于构建查询条件的基本方法之一，它用于设置单个字段的 IN 条件，即字段的值在给定的集合中。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

notIn 方法是 MyBatis-Plus 中用于构建查询条件的基本方法之一，它用于设置单个字段的 NOT IN 条件，即字段的值不在给定的集合中。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

inSql 方法是 MyBatis-Plus 中用于构建查询条件的高级方法之一，它用于设置单个字段的 IN 条件，但与 in 方法不同的是，inSql 允许你直接使用 SQL 语句来生成 IN 子句中的值集合。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

notInSql 方法是 MyBatis-Plus 中用于构建查询条件的高级方法之一，它用于设置单个字段的 NOT IN 条件，但与 notIn 方法不同的是，notInSql 允许你直接使用 SQL 语句来生成 NOT IN 子句中的值集合。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

eqSql 方法是 MyBatis-Plus 中用于构建查询条件的高级方法之一，允许你设置一个字段等于（EQ）某个 SQL 语句的结果。这个方法特别适用于需要将字段值与子查询结果进行比较的场景。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

gtSql 方法是 MyBatis-Plus 中用于构建查询条件的高级方法之一，允许你设置一个字段大于（GT）某个 SQL 语句的结果。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

geSql 方法是 MyBatis-Plus 中用于构建查询条件的高级方法之一，允许你设置一个字段大于等于（GE）某个 SQL 语句的结果。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

ltSql 方法是 MyBatis-Plus 中用于构建查询条件的高级方法之一，允许你设置一个字段小于（LT）某个 SQL 语句的结果。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

leSql 方法是 MyBatis-Plus 中用于构建查询条件的高级方法之一，允许你设置一个字段小于等于（LE）某个 SQL 语句的结果。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

groupBy 方法是 MyBatis-Plus 中用于构建查询条件的高级方法之一，它用于设置查询结果的分组条件。通过指定一个或多个字段，groupBy 方法可以生成 SQL 语句中的 GROUP BY 子句。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

orderByAsc 方法是 MyBatis-Plus 中用于构建查询条件的高级方法之一，它用于设置查询结果的升序排序条件。通过指定一个或多个字段，orderByAsc 方法可以生成 SQL 语句中的 ORDER BY 子句，并指定升序排序。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

orderByDesc 方法是 MyBatis-Plus 中用于构建查询条件的高级方法之一，它用于设置查询结果的降序排序条件。通过指定一个或多个字段，orderByDesc 方法可以生成 SQL 语句中的 ORDER BY 子句，并指定降序排序。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

orderBy 方法是 MyBatis-Plus 中用于构建查询条件的高级方法之一，它用于设置查询结果的排序条件。通过指定一个或多个字段以及排序方向（升序或降序），orderBy 方法可以生成 SQL 语句中的 ORDER BY 子句。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

having 方法是 MyBatis-Plus 中用于构建查询条件的高级方法之一，它用于设置 HAVING 子句，通常与 GROUP BY 一起使用，用于对分组后的数据进行条件筛选。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

func 方法是 MyBatis-Plus 中用于构建查询条件的高级方法之一，它提供了一种在链式调用中根据条件执行不同查询操作的机制。通过传入一个 Consumer 函数式接口，func 方法允许你在不中断链式调用的情况下，根据条件执行不同的查询构建逻辑。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

or 方法是 MyBatis-Plus 中用于构建查询条件的基本方法之一，它用于在查询条件中添加 OR 逻辑。通过调用 or 方法，可以改变后续查询条件的连接方式，从默认的 AND 连接变为 OR 连接。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

and 方法是 MyBatis-Plus 中用于构建查询条件的基本方法之一，它用于在查询条件中添加 AND 逻辑。通过调用 and 方法，可以创建 AND 嵌套条件，即在一个 AND 逻辑块中包含多个查询条件。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

nested 方法是 MyBatis-Plus 中用于构建查询条件的高级方法之一，它用于创建一个独立的查询条件块，不带默认的 AND 或 OR 逻辑。通过调用 nested 方法，可以在查询条件中添加一个嵌套的子句，该子句可以包含多个查询条件，并且可以被外部查询条件通过 AND 或 OR 连接。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

apply 方法是 MyBatis-Plus 中用于构建查询条件的高级方法之一，它允许你直接拼接 SQL 片段到查询条件中。这个方法特别适用于需要使用数据库函数或其他复杂 SQL 构造的场景。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

last 方法是 MyBatis-Plus 中用于构建查询条件的高级方法之一，它允许你直接在查询的最后添加一个 SQL 片段，而不受 MyBatis-Plus 的查询优化规则影响。这个方法应该谨慎使用，因为它可能会绕过 MyBatis-Plus 的查询优化。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

exists 方法是 MyBatis-Plus 中用于构建查询条件的高级方法之一，它用于在查询中添加一个 EXISTS 子查询。通过调用 exists 方法，可以将一个完整的 SQL 子查询作为 EXISTS 条件添加到主查询中。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

notExists 方法是 MyBatis-Plus 中用于构建查询条件的高级方法之一，它用于在查询中添加一个 NOT EXISTS 子查询。通过调用 notExists 方法，可以将一个完整的 SQL 子查询作为 NOT EXISTS 条件添加到主查询中。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

select 方法是 MyBatis-Plus 中用于构建查询条件的高级方法之一，它用于设置查询的字段。通过调用 select 方法，可以指定在查询结果中包含哪些字段，从而实现字段级别的查询定制。

普通 Wrapper (QueryWrapper)：

Lambda Wrapper (LambdaQueryWrapper)：

使用 Predicate 过滤字段的示例：

set 方法是 MyBatis-Plus 中用于构建更新操作的高级方法之一，它用于设置更新语句中的 SET 字段。通过调用 set 方法，可以指定在更新操作中要修改的字段及其新值。

普通 Wrapper (UpdateWrapper)：

Lambda Wrapper (LambdaUpdateWrapper)：

setSql 方法是 MyBatis-Plus 中用于构建更新操作的高级方法之一，它允许你直接设置更新语句中的 SET 部分 SQL。通过调用 setSql 方法，可以将一个自定义的 SQL 片段作为 SET 子句添加到更新语句中。

setIncrBy 方法是 MyBatis-Plus 中用于更新操作的高级方法之一，它允许你指定一个字段，并使其在数据库中的值增加指定的数值。这个方法特别适用于需要对数值字段进行增量操作的场景。

普通 Wrapper (UpdateWrapper)：

Lambda Wrapper (LambdaUpdateWrapper)：

setDecrBy 方法是 MyBatis-Plus 中用于更新操作的高级方法之一，它允许你指定一个字段，并使其在数据库中的值减少指定的数值。这个方法特别适用于需要对数值字段进行减量操作的场景。

普通 Wrapper (UpdateWrapper)：

Lambda Wrapper (LambdaUpdateWrapper)：

lambda 方法是一个便捷的方法，它允许你从 QueryWrapper 或 UpdateWrapper 对象中获取对应的 LambdaQueryWrapper 或 LambdaUpdateWrapper 对象。这样，你就可以使用 Lambda 表达式来构建查询或更新条件，使得代码更加简洁和类型安全。

从 QueryWrapper 获取 LambdaQueryWrapper：

从 UpdateWrapper 获取 LambdaUpdateWrapper：

在 wrapper 中使用 typeHandler 需要特殊处理利用 formatSqlMaybeWithParam 方法

通过使用 MyBatis-Plus 的 Wrapper 条件构造器，开发者可以更加高效地构建复杂的数据库查询条件，同时保持代码的简洁性和安全性。以下是一些注意事项与推荐做法：

MyBatis-Plus 提供了 Wrappers 类，它是一个静态工厂类，用于快速创建 QueryWrapper、UpdateWrapper、LambdaQueryWrapper 和 LambdaUpdateWrapper 的实例。使用 Wrappers 可以减少代码量，提高开发效率。

Wrapper 实例不是线程安全的，因此建议在每次使用时创建新的 Wrapper 实例。这样可以避免多线程环境下的数据竞争和潜在的错误。

通过遵循这些最佳实践，开发者可以更加安全、高效地使用 MyBatis-Plus 的 Wrapper 条件构造器，构建出既安全又易于维护的数据库操作代码。

MyBatis-Plus 提供了强大的 Wrapper 条件构造器，允许开发者自定义 SQL 语句，以满足更复杂的数据库查询需求。为了使用这一功能，请确保你的 mybatis-plus 版本不低于 3.0.7。

以下是一个使用 Wrapper 自定义 SQL 的示例：

在上述示例中，我们定义了一个 selectByCustomSql 方法，它使用了一个自定义的 SQL 语句，并通过 ${ew.customSqlSegment} 引入了 Wrapper 对象生成的 SQL 片段。

要使用自定义 SQL，只需调用上述方法并传入一个 Wrapper 对象：

在这个例子中，selectByCustomSql 方法将执行一个带有 where 条件的查询，该条件由传入的 queryWrapper 对象生成。

通过这种方式，你可以灵活地结合 MyBatis-Plus 的 Wrapper 功能和自定义 SQL，以满足各种复杂的数据库操作需求。

在Kotlin中定义持久化对象时，我们应当遵循一些最佳实践，以确保代码的清晰性和可维护性。以下是一个使用MyBatis-Plus的示例，展示了如何定义一个持久化对象：

注意：上述代码中的@TableId和@TableField注解是为了展示MyBatis-Plus的使用，并非必须。所有成员变量都应定义为可空类型，并赋予初始值null，以便在类似Java中的updateSelective场景中使用。

不推荐使用data class或全参数构造方法，因为这可能导致在创建空对象时需要提供不必要的null值。

Kotlin支持QueryWrapper和UpdateWrapper，但不支持LambdaQueryWrapper和LambdaUpdateWrapper。如果需要使用Lambda风格的Wrapper，可以使用KtQueryWrapper和KtUpdateWrapper。

MyBatis-Plus提供了两种风格的链式调用：普通链式调用和Lambda式链式调用。需要注意的是，Lambda式链式调用不支持Kotlin。

通过遵循这些最佳实践，我们可以确保Kotlin中的持久化对象定义既清晰又易于维护，同时充分利用MyBatis-Plus提供的功能。




**Examples:**

Example 1 (julia):
```julia
queryWrapper.like(StringUtils.isNotBlank(name), Entity::getName, name)            .eq(age != null && age >= 0, Entity::getAge, age);
```

Example 2 (xml):
```typescript
// 设置所有字段的相等条件，如果字段值为null，则根据null2IsNull参数决定是否设置为IS NULLallEq(Map<String, Object> params)allEq(Map<String, Object> params, boolean null2IsNull)allEq(boolean condition, Map<String, Object> params, boolean null2IsNull)
// 设置所有字段的相等条件，通过filter过滤器决定哪些字段应该被包含，如果字段值为null，则根据null2IsNull参数决定是否设置为IS NULLallEq(BiPredicate<String, Object> filter, Map<String, Object> params)allEq(BiPredicate<String, Object> filter, Map<String, Object> params, boolean null2IsNull)allEq(boolean condition, BiPredicate<String, Object> filter, Map<String, Object> params, boolean null2IsNull)
```

Example 3 (xml):
```typescript
QueryWrapper<User> queryWrapper = new QueryWrapper<>();queryWrapper.allEq(Map.of("id", 1, "name", "老王", "age", null));
```

Example 4 (gradle):
```typescript
LambdaQueryWrapper<User> lambdaQueryWrapper = new LambdaQueryWrapper<>();lambdaQueryWrapper.allEq(Map.of("id", 1, "name", "老王", "age", null));
```

---

## 主键生成策略 | MyBatis-Plus

**URL:** https://baomidou.com/guides/key-generator/

**Contents:**
- 主键生成策略
- 主键生成策略概述
- 示例
- Spring Boot 配置
  - 方式一：使用配置类
  - 方式二：通过 MybatisPlusPropertiesCustomizer 自定义
- Spring 配置
  - 方式一: XML 配置
  - 方式二：注解配置

在 MyBatis-Plus 中，主键生成策略是一个重要的概念，它决定了如何为数据库表中的记录生成唯一的主键值。以下是关于主键生成策略的详细说明和配置方法。

主键生成策略必须使用 INPUT 类型，这意味着主键值需要由用户在插入数据时提供。MyBatis-Plus 支持在父类中定义 @KeySequence 注解，子类可以继承使用。

从版本 3.3.0 开始，MyBatis-Plus 会自动识别主键类型，因此不再需要手动指定主键类型。

MyBatis-Plus 内置支持多种数据库的主键生成策略，包括：

如果内置的主键生成策略不能满足需求，可以通过实现 IKeyGenerator 接口来扩展自定义的主键生成策略。

下面是一个使用 @KeySequence 注解的实体类示例：

在这个示例中，YourEntity 类使用了 @KeySequence 注解来指定 Oracle 数据库中的序列 SEQ_ORACLE_STRING_KEY 来生成主键值，主键类型为 String。

在 Spring Boot 应用中，可以通过配置类来设置主键生成策略：

也可以通过 MybatisPlusPropertiesCustomizer 来自定义主键生成策略：

在传统的 Spring 应用中，可以通过 XML 配置来设置主键生成策略：

以上配置方法可以根据实际项目需求选择合适的方式来设置主键生成策略。




**Examples:**

Example 1 (csharp):
```csharp
@KeySequence(value = "SEQ_ORACLE_STRING_KEY", clazz = String.class)public class YourEntity {
    @TableId(value = "ID_STR", type = IdType.INPUT)    private String idStr;
    // 其他字段和方法...}
```

Example 2 (elixir):
```elixir
@Beanpublic IKeyGenerator keyGenerator() {    return new H2KeyGenerator();}
```

Example 3 (elixir):
```elixir
@Beanpublic MybatisPlusPropertiesCustomizer plusPropertiesCustomizer() {    return plusProperties -> plusProperties.getGlobalConfig().getDbConfig().setKeyGenerator(new H2KeyGenerator());}
```

Example 4 (jsx):
```jsx
<bean id="globalConfig" class="com.baomidou.mybatisplus.core.config.GlobalConfig">   <property name="dbConfig" ref="dbConfig"/></bean>
<bean id="dbConfig" class="com.baomidou.mybatisplus.core.config.GlobalConfig.DbConfig">   <property name="keyGenerator" ref="keyGenerator"/></bean>
<bean id="keyGenerator" class="com.baomidou.mybatisplus.extension.incrementer.H2KeyGenerator"/>
```

---
