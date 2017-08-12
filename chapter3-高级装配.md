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