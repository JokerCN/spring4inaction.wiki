1. 在装配Bean时，如何将一个构造器参数初始化为null?
   ```xml
   <constructor-arg><null/></constructor-arg>
   ```
2. 如何提供一个列表给构造器参数，如`public BlankDisc(List<String> tracks){...}`?
   ```xml
   <constructor-arg>
       <list>
           <value>...</value>
           <value>...</value>
           ...
       </list>
   </constructor-arg>
   ```
   类似的还有`<set>...</set>` => `Set<String>`
3. 怎么选择使用构造器注入还是属性注入?
   推荐对于强依赖使用构造器注入，而对可选性的依赖使用属性注入。
4. 如何启用p-命名空间? p-命名空间中属性遵循什么命名约定?
   ```xml
   <beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:p="http://www.springframework.org/schema/p"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
         http://www.springframework.org/schema/beans/spring-beans.xsd">
       ...
   </beans>
   ```
   ```
   p:<attribute-name>-ref="<bean-id>"
   ```
    (如果是字面量)
   ```
   p:<attribute-name>=<value>
   ```
5. spring-xml配置文件中，`<bean>`元素的子元素`<property>`的声明规范?
   ```xml
   <bean ...>
       <property name="<property-name>" value="<value>" ref="<bean-id>" />
       ...
   </bean>
   ```
6. 如何启用util-命名空间? 如何使用util-命名空间?
   ```xml
   <beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:p="http://www.springframework.org/schema/p"
       xmlns:util="http://www.springframework.org/schema/util"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
         http://www.springframework.org/schema/beans/spring-beans.xsd
         http://www.springframework.org/schema/util
         http://www.springframework.org/schema/util/spring-util.xsd">
       ...
   </beans>
   ```
   使用<util:list>
   ```xml
   <util-list id="list">
        <value>"..."</value>
        ...
   </util-list>
   ```
   ```xml
   <bean id="..."
         class="..."
    p:<list-attribute-name>-ref="list" 
    ... />
   ```
   |util-命名空间中的元素|
   |-------------------|
   |`<util:constant>`|
   |`<util:list>`|
   |`<util:map>`|
   |`<util:properties>`|
   |`<util:property-path>`|
   |`<util:set>`|
7. 如何使用@ImportResource注解?
   在Java配置类中要加载XML中的spring配置，可使用@ImportResource注解，如:
   ```java
   @ImportResource("classpath:<configuration-file-name>.xml")
   ```
8. 如何在spring的XML配置文件中引入另一个XML配置文件?
   ```xml
   <import resource="<configuration-file-name>.xml" />
   ```
9. 如何在spring的XML配置文件中引入一个Java配置类中的配置?
   可以使用`<bean>`元素
   ```xml
   <bean class="<java-config-class-name>">
   ```