1. 如何在开发环境中使用嵌入式数据库Hypersonic，并自动执行schema.sql与导入测试数据?
   ```java
   @Bean(destroyMethod="shutdown")
   public DataSource dataSource(){
       return new EmbeddedDatabaseBuilder()
            .addScript("classpath:schema.sql")
            .addScript("classpath:test-data.sql")
            .build();
   }
   ```

2. 如何加载jndi数据源
   ```java
   @Bean
   public DataSource dataSource(){
       JndiObjectFactoryBean jndiObjectFactoryBean = 
           new JndiObjectFactoryBean();
       jndiObjectFactoryBean.setJndiName("jndi/myDS");
       jndiObjectFactoryBean.setResourceRef(true);
       jndiObjectFactoryBean.setProxyInterface(javax.sql.DataSource.class);
       return (DataSource) jndiObjectFactoryBean.getObject();
   }
   ```

3. 使用Spring提供的profile功能相比于maven的profiles的好处是?
   maven的profiles功能需要为每种环境分别构建应用。这会在环境迁移，尤其是`QA => 生产环境`的迁移过程中引入不稳定性。
   而spring的profile致力于在运行时期(runtime)而不是构建期来确定具体bean的创建与否，因此一个部署单元可以适用于所有的环境。

4. profile bean是什么? 如何使用?
   可以将不同的bean的定义整理到一个或多个profile中，在将应用部署到每个环境时，确保对应的profile处于激活状态。
   在Java配置中，可以使用`@Profile`注解指定某个bean属于哪一个profile，如:
****
   (1)`@Profile`注解修饰类级别，这意味着这个Spring配置类中的bean只有在dev profile激活时才会创建。如果
      `dev` profile没有被激活，则该配置类中所有带有`@Bean`注解的方法都会被忽略。
   ```java
   @Configuration
   @Profile("dev")
   public class DevelopmentProfileConfig {
       @Bean
       public DataSource dataSource(){
           ...
       }
   }
   ```
   (2)`@Profile`注解修饰方法级别，与`@Bean`注解一同使用:
   ```java
   @Bean
   @Profile("dev")
   public DataSource embeddedDataSource(){
       ...
   }

   @Bean
   @Profile("prod")
   public DataSource jndiDataSource(){
       ...
   }
   ```
   (3)没有被`@Profile`注解修饰的bean始终都会被创建

5. 如何确定哪个profile处于激活状态?
   这依赖于`spring.profiles.active`与`spring.profiles.default`。
   如果设置了`spring.profiles.active`那么它的值就会被用来确定哪个profile是激活的。
   如果没有设置`spring.profile.active`那么spring将会查找`spring.profiles.default`的值。
   如果两者都没有设置，那么spring就只会创建没有被定义在profile中的bean。
   另外，spring支持**同时激活多个profile**

6. `@Conditional`注解有什么用?
   `@Conditional`注解可以被用到带有`@Bean`注解的方法上，如果给定条件计算结果为true(该条件与
   `@Conditional`绑定)，则创建这个bean，否则这个bean会被忽略。

7. `Condition`接口包含什么方法? 参数可以提供哪些信息?
   ```java
   public boolean matches(ConditionContext context, AnnotatedTypeMetadata metadata){ ... }
   ```
   通过ContextCondition, 可以获得如下信息:
   (1) BeanDefinitionRegistry => 获取bean定义
   (2) ConfigurableListableBeanFactory => 获取bean
   (3) Environment => 获取环境变量
   (4) ResourceLoader => 获取加载的资源
   (5) ClassLoader => 获取加载的类
   ```java
   public interface ConditionContext {
       BeanDefinitionRegistry getRegistry();
       ConfigurableListableBeanFactory getBeanFactory();
       Environment getEnvironment();
       ResourceLoader getResourceLoader();
       ClassLoader getClassLoader();
   }
   ```
   ```java
   public interface AnnotatedTypeMetadata {
       boolean isAnnotated(String annotationType);
       Map<String, Object> getAnnotationAttributes(String annotationType);
       Map<String, Object> getAnnotationAttributes(String annotationType, boolean classValuesAsString);
       MultiValueMap<String, Object> getAllAnnotationAttributes(String annotationType);
       MultiValueMap<String, Object> getAllAnnotationAttributes(String annotationType, boolean classValueAsString);
   }
   ```
8. Spring何时抛出`NoUniqueBeanDefinitionException`?
   当Spring进行自动装配时，发现有多个可选值，此时Spring无法在多个可选值中做出选择，会抛出`NoUniqueBeanDefinitionException`。

9. 如何解决装配时的歧义性问题?
   (1) 可以将可选bean中的某一个设为首选(primary)bean
   ```java
   @Component
   @Primary
   public class IceCream implements Dessert { ... }
   ```
   或者在Java配置类中配置bean时，采用如下方式:
   ```java
   @Bean
   @Primary
   public Dessert IceCream() {
       return new IceCream();
   }
   ```
   在XML配置中，可以:
   ```xml
   <bean id="iceCream"
         class = "...IceCream"
         primary = "true" />
   ```
   当标志了多个首选bean，Spring也会抛出异常。
   (2) 可使用限定符(Qualifier)来帮助Spring将可选的bean的范围缩小到只有一个bean
   ```java
   @Autowired
   @Qualifier("iceCream")
   public void setDessert(Dessert dessert) {
       this.dessert = dessert;
   }
   ```
   bean都有一个限定符，如果没有显式的指定，bean的限定符会与bean的ID相同。
   可以为bean设置独立于其ID的限定符，即在bean声明上添加`@Qualifier`注解。
   ```java
   @Component
   @Qualifier("cold")
   public class IceCream implements Dessert { ... }
   ```
   ```java
   @Bean
   @Qualifier("cold")
   public Dessert iceCream() {
       return new IceCream();
   }
   ```
10. 为什么需要自定义的限定符注解? 如何使用?
   当根据类的特性对其生成的bean的限定符命名时，可能会遇到有多个bean具有相同特性，也因此
   需要有相同的限定符。此时单个限定符已经无法满足Spring自动装配时需要消除歧义性的需求，
   然而Java本身并不支持在同一修饰对象上的多个相同注解的重复使用。因此，可以引入自定义的限定符注解。
   ```java
   @Component
   @Cold // => @Qualifier("cold")
   @Creamy // => @Qualifier("creamy")
   public class IceCream implements Dessert { ... }
   ```
   ```java
   @Target({ElementType.CONSTRUCTOR, ElementType.FIELD,
            ElementType.METHOD, ElementType.TYPE, ElementType.PARAMETER})
   @Retention(RetentionPolicy.RUNTIME)
   @Qualifier("creamy")
   public @interface Creamy { } // @Cold 的定义类似
   ```
   `@Fruity`与`@Qualifier("fruity")`可以混用。

11. bean的作用域

    |bean的作用域|
    |-----------|
    |单例(Singleton): 默认作用域|
    |原型(Prototype)|
    |会话(Session)|
    |请求(Request)|

    可以使用@Scope来设置作用域，如:
    ```java
    @Component // => 组件扫描式
    @Scope(ConfigurableBeanFactory.SCOPE_PROTOTYPE)
    ...

    @Bean // => 手动声明式
    @Scope("prototype") // => 不建议使用
    ```
    ```xml
    <bean id="..."
          class = "..."
          scope="prototype" />
    ```
    关于prototype作用域: 不论使用哪种方式来声明原型作用域，每次注入或从Spring Context中检索该bean的时候，都会创建新的实例。

12. 如何使用会话与请求作用域?
    ```java
    @Component
    @Scope(
        value = WebApplicationContext.SCOPE_SESSION, // => session
        proxyMode = ScopedProxyMode.INTERFACES)
    ...
    ```
    session作用域的声明会让Spring为Web应用中的每个会话创建一个实例，在当前会话相关的操作中，这个bean实际上相当于是单例的。
    @Scope的proxyMode属性用于解决会话或请求作用域的bean注入到单例bean中所遇到的问题: 会话或请求作用域的bean依赖于每个会话
    或请求存在，而单例bean的创建却是在应用启动时的(此时单例bean所依赖的session scope或者request scope的bean并不存在)。
    
    因此需要Spring在创建单例bean时，并注入一个实现了所依赖的会话或请求作用域bean接口的代理，并当单例类调用依赖于会话或请求作用域
    bean的方法时，在代理类中获取当前session或request相关的bean，并将调用委托至这个bean。

    由于牵涉到代理，proxyMode的可选类型有两个: ScopedProxyMode.INTERFACES => Java动态代理 以及 ScopedProxyMode.TARGET_CLASS 
    => CGLib

    ```xml
    <bean id="..."
          class="..."
          scope="session">
        <aop:scoped-proxy proxy-target-class="false" /> <!-- 使用动态代理，即基于接口的代理 -->
        <!-- <aop:scoped-proxy /> 默认情况下会使用CGLib模式 -->
    </bean>
    ```
    记得要使用aop-命名空间，需要引入:
    ```xml
    <beans xmlns="http://www.springframework.org/schema/beans"
           xmlns:aop="http://www.springframework.org/schema/aop"
           xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
           xsi:schemaLocation="http://www.springframework.org/schema/beans
                 http://www.springframework.org/schema/beans/spring-beans.xsd
                 http://www.springframework.org/schema/aop
                 http://www.springframework.org/schema/aop/spring-aop.xsd">
         <!-- ... -->
   </beans>
   ```

11. Spring如何使用外部配置文件?
    注解方式可以使用`@PropertySource`, 如:
    ```java
    @Configuration
    @PropertySource("classpath:/**/*.properties")
    public class ExpressiveConfig {
        
        @Autowired
        Environment env; //env.getProperty("property_name")
    }
    ```
    `@PropertySource`中引用的`.properties`文件会被加载到`Environment`中。

12. 如何使用属性占位符?
    在Spring装配中，占位符使用`${ ... }`包装属性名。
    在xml中:
    ```xml
    <bean id="..."
           class="..."
           c:0="${...}"
           c:1="${...}" />
    ```
    如果考虑要使用组件扫描的方式，可以使用`@Value`注解，如:
    ```java
    public BlandDisc(
        @Value("${disc.title}") String title,
        @Value("${disc.artiest}") String artist){
        this.title = title;
        this.artist = artist;
    }
    ```
    为了使用占位符，必须要配置一个占位符解析器，一般为:
    PropertyPlaceholderConfigurer 或
    PropertySourcesPlaceholderConfigurer(推荐)
    ```java
    @Bean
    public static PropertySourcesPlaceholderConfigurer placeholderConfigurer(){
        return new PropertySourcesPlaceholderConfigurer();
    }
    ```
    why? => 为什么要加static修饰符?
    ```xml
    <!-- 如果使用xml配置，则可以使用context-命名空间中的context:property-placeholder -->
    <context:property-placeholder />
    ```

13. 根据以下代码，判断bean的id
    ```java
    @Bean
    public Circle getCircle(){
        return new StandardCircle();
    }
    ```
    ```java
    public class StandardCircle implements Circle {

        public StandardCircle() {}

        @Override
        public double getRadius() {
            return 1.;
        }
    }
    ```
    bean的id应为getCircle，即当@Bean中为指定名字时，bean的id取生成方法的名字。
    ```java
    @Component // => 在配置类中使用ComponentScan扫描以自动装配的情况下，此处的bean的ID，为standardCircle
    public class StandardCircle implements Circle { ... }
    ```