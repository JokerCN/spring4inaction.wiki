1. 要提高数据访问代码的性能，唯一能做的最重要的事情就是最小化对数据库的请求量。然后使用缓存。
2. 检索初始实例时需要在开始导航对象网络之前就弄清楚计划访问该对象网络的哪一部分，如果检索的数据过多，则是在浪费应用层的内存。大量的笛卡尔积结果集也可能会导致SQL数据库的不可用。
3. 如何配置持久化单元?
   持久化单元(Persistent Unit)的标准配置文件应位于`META-INF/persistence.xml`，其格式为:
   ```xml
   <persistence version="2.1"
                xmlns="http://xmlns.jcp.org/xml/ns/persistence"
                xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
                xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/persistence
                                   http://xmlns.jcp.org/xml/ns/persistence_2_1.xsd">

         <persistence-unit name="...">
                <class>...</class>
                <exclude-unlisted-classes>true</exclude-unlisted-classes>
                <properties>
                       <property name="..." value="..." />
                       <property name="hibernate.format_sql" value="true" />
                       <property name="hibernate.use_sql_comments" value="true" />
                </properties>
         </persistence-unit>
   </persistence>
   ```
4. 手动集成spring jpa hibernate druid
```java
package tech.tongyu.yyw.chapter11;

import com.alibaba.druid.pool.DruidDataSource;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.beans.factory.config.BeanPostProcessor;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.PropertySource;
import org.springframework.dao.annotation.PersistenceExceptionTranslationPostProcessor;
import org.springframework.data.jpa.repository.config.EnableJpaRepositories;
import org.springframework.orm.jpa.JpaTransactionManager;
import org.springframework.orm.jpa.JpaVendorAdapter;
import org.springframework.orm.jpa.LocalContainerEntityManagerFactoryBean;
import org.springframework.orm.jpa.support.PersistenceAnnotationBeanPostProcessor;
import org.springframework.orm.jpa.vendor.Database;
import org.springframework.orm.jpa.vendor.HibernateJpaVendorAdapter;
import org.springframework.transaction.PlatformTransactionManager;
import org.springframework.transaction.annotation.EnableTransactionManagement;

import javax.persistence.EntityManagerFactory;
import javax.sql.DataSource;

@Configuration
@PropertySource("classpath:META-INF/spring/chapter11/datasource.properties")
@EnableJpaRepositories
@EnableTransactionManagement
@ComponentScan(basePackageClasses = PersistenceConfig.class)
public class PersistenceConfig {

	@Bean
	public LocalContainerEntityManagerFactoryBean entityManagerFactory(DataSource dataSource, JpaVendorAdapter jpaVendorAdapter){
		LocalContainerEntityManagerFactoryBean bean = new LocalContainerEntityManagerFactoryBean();
		bean.setDataSource(dataSource);
		bean.setJpaVendorAdapter(jpaVendorAdapter);
		bean.setPackagesToScan("tech.tongyu.yyw.chapter11.domain");
		return bean;
	}

	@Bean
	public DataSource dataSource(
			@Value("${datasource.jdbc.url}") String url,
			@Value("${datasource.jdbc.username}") String username,
			@Value("${datasource.jdbc.password}") String password,
			@Value("${datasource.jdbc.initialSize}") Integer initialSize,
			@Value("${datasource.jdbc.maxActive}") Integer maxActive,
			@Value("${datasource.jdbc.maxWait}") Integer maxWait,
			@Value("${datasource.jdbc.timeBetweenEvictionRunsMillis}") Integer timeBetweenEvictionRunsMillis,
			@Value("${datasource.jdbc.minEvictableIdleTimeMillis}") Integer minEvictableIdleTimeMillis,
			@Value("${datasource.jdbc.validationQuery}") String validationQuery,
			@Value("${datasource.jdbc.testWhileIdle}") Boolean testWhileIdle,
			@Value("${datasource.jdbc.testOnBorrow}") Boolean testOnBorrow,
			@Value("${datasource.jdbc.testOnReturn}") Boolean testOnReturn,
			@Value("${datasource.jdbc.poolPreparedStatements}") Boolean poolPreparedStatements,
			@Value("${datasource.jdbc.maxPoolPreparedStatementPerConnectionSize}") Integer maxPoolPreparedStatementPerConnectionSize,
			@Value("${datasource.jdbc.filters}") String filters
	) throws Exception{
		DruidDataSource dataSource =  new DruidDataSource();
		dataSource.setUrl(url);
		dataSource.setUsername(username);
		dataSource.setPassword(password);
		dataSource.setInitialSize(initialSize);
		dataSource.setMaxActive(maxActive);
		dataSource.setMaxWait(maxWait);
		dataSource.setTimeBetweenEvictionRunsMillis(timeBetweenEvictionRunsMillis);
		dataSource.setMinEvictableIdleTimeMillis(minEvictableIdleTimeMillis);
		dataSource.setValidationQuery(validationQuery);
		dataSource.setTestWhileIdle(testWhileIdle);
		dataSource.setTestOnBorrow(testOnBorrow);
		dataSource.setTestOnReturn(testOnReturn);
		dataSource.setPoolPreparedStatements(poolPreparedStatements);
		dataSource.setMaxPoolPreparedStatementPerConnectionSize(maxPoolPreparedStatementPerConnectionSize);
		dataSource.setFilters(filters);
		return dataSource;
	}

	/*@Bean
	public DataSource dataSource(){
		BasicDataSource ds = new BasicDataSource();
		ds.setDriverClassName("org.postgresql.Driver");
		ds.setUrl("jdbc:postgresql://localhost:5432/bct");
		ds.setUsername("postgres");
		ds.setPassword("or1oles1nG");
		ds.setInitialSize(5);
		ds.setMaxTotal(10);
		return ds;
	}*/


	@Bean
	public JpaVendorAdapter jpaVendorAdapter(){
		HibernateJpaVendorAdapter adapter = new HibernateJpaVendorAdapter();
		adapter.setDatabase(Database.POSTGRESQL);
		adapter.setShowSql(true);
		adapter.setGenerateDdl(true);
		adapter.setDatabasePlatform("org.hibernate.dialect.PostgreSQL94Dialect");
		return adapter;
	}

	@Bean // 用于注入@PersistentContext 或 @PersistentUnit
	public PersistenceAnnotationBeanPostProcessor persistenceAnnotationBeanPostProcessor(){
		return new PersistenceAnnotationBeanPostProcessor();
	}

	@Bean
	public BeanPostProcessor persistenceTranslation(){
		return new PersistenceExceptionTranslationPostProcessor();
	}

	@Bean
	public PlatformTransactionManager transactionManager(EntityManagerFactory entityManagerFactory){
		return new JpaTransactionManager(entityManagerFactory);
	}

}
```

