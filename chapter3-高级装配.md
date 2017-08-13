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