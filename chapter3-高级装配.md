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