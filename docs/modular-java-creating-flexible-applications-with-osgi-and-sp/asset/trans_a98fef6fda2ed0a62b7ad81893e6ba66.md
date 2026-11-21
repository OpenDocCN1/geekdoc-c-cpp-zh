
### <value>
要注入到属性中的值。

### <props>
定义一个属性（java.util.Properties）集合。类似于 Spring 的 `<props>` 元素。

可包含：`<prop>`

### 
定义对 `<component>` 的引用。类似于 Spring 的 `` 元素。

属性：

- **组件**：被引用的 `<component>` 的 ID。

### <reference>
创建对已发布 OSGi 服务的引用。类似于 Spring-DM 的 `<osgi:reference>` 元素。

属性：

- **可用性**：指定引用服务的预期可用性。
  - 有效值：required, optional。
  - 默认值：required。

- **组件名称**：如果服务由 Blueprint Service 发布，则使用组件名称作为属性来创建筛选器以选择服务的便捷快捷方式。

- **过滤器**：定义用于在服务注册表中选择匹配服务列表的 OSGi 筛选器表达式。

- **接口**：所获得服务必须支持的服务接口。

- **超时**：等待引用服务可用的超时时间。

### <ref-list>
定义引用服务的列表集合。类似于 Spring-DM 的 `<osgi:list>` 元素。

可包含：`<comparator>`。

属性：

- **可用性**：指定引用服务的预期可用性。
  - 有效值：required, optional。
  - 默认值：required。

- **比较器引用**：对实现 java.util.Comparator 的 `<component>` 的引用。用于对集合进行排序。

- **组件名称**：如果服务由 Blueprint Service 发布，则使用组件名称作为属性来创建筛选器以选择服务的便捷快捷方式。

- **过滤器**：定义用于在服务注册表中选择匹配服务列表的 OSGi 筛选器表达式。

- **接口**：所获得服务必须支持的服务接口。

### <ref-set>
定义引用服务的列表集合。类似于 Spring-DM 的 `<osgi:list>` 元素。

可包含：`<comparator>`。

属性：

- **可用性**：指定引用服务的预期可用性。
  - 有效值：required, optional。
  - 默认值：required。

- **比较器引用**：对实现 java.util.Comparator 的 `<component>` 的引用。用于对集合进行排序。

- **组件名称**：如果服务由 Blueprint Service 发布，则使用组件名称作为属性来创建筛选器以选择服务的便捷快捷方式。

- **过滤器**：定义用于在服务注册表中选择匹配服务列表的 OSGi 筛选器表达式。

- **接口**：所获得服务必须支持的服务接口。

### <service>
将 `<component>` 作为服务发布到 OSGi 服务注册表中。

包含于：`<components>`。类似于 Spring-DM 的 `<osgi:service>` 元素。

属性：

- **自动导出**：启用容器以自动确定此服务将宣传的服务接口集。如果设置为 interfaces，则该服务将在其实现的所有接口下宣传。如果设置为 class-hierarchy，则该服务将在服务实现的类层次结构中的所有类下宣传。如果设置为 all-classes，则将同时使用接口和服务类层次结构中的类。
  - 有效值：all-classes, class-hierarchy, disabled, 和 interfaces。
  - 默认值：disabled。

- **依赖于**：标识在将服务发布到服务注册表之前必须先创建的 `<component>`。

- **接口**：服务在发布到服务注册表时应在其下宣传的接口。

- **排名**：指定宣传服务时使用的服务排名。
  - 默认值：0。

- **引用**：对实现该服务的 `<component>` 的引用。

### <set>
定义一个 set 组件。类似于 Spring 的 `<set>` 元素。

可包含：`<component>`、``、`<idref>`、`<value>`、`<null>`、`<list>`、`<set>`、`<map>`、`<props>`、`<ref-list>`、`<ref-set>`、`<reference>`、`<service>`。

### <type-converters>
将一个或多个嵌入的 `<component>` 声明为类型转换器。类型转换器允许使用更简单的 String 表示形式来配置复杂属性。这类似于 Spring 通过 java.beans.PropertyEditor 支持属性编辑器的方式。但是，在 OSGi 的 blueprint 服务中，类型转换器必须实现 org.osgi.module.context.convert.Converter。

包含于：`<components>`。

可包含：`<component>`、`<entry>`、`<list>`、``、`<set>`。

### <value>
定义要注入到属性或构造函数参数中的值。类似于 Spring 的 `<value>` 元素。

包含于：`<constructor-arg>`、`<property>`。

属性：

- **类型**：规定值的类型。

## C.3 OSGi Blueprint Services (RFC-124) Compendium 元素

与 Spring-DM compendium 命名空间一样，OSGi Blueprint Service 的 compendium 命名空间提供用于协调组件配置与 OSGi 配置管理服务的元素。

要使用 Blueprint Service compendium 命名空间，请将其包含在 Blueprint Service 上下文定义 XML 的 `<components>` 元素中：

```xml
<components xmlns="http://www.osgi.org/xmlns/blueprint/v1.0.0"
            xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
            xmlns:osgix="http://www.osgi.org/xmlns/blueprint/compendium/v1.0.0"
            xsi:schemaLocation="http://www.osgi.org/xmlns/blueprint/v1.0.0
            http://www.osgi.org/xmlns/blueprint/v1.0.0/blueprint.xsd
            http://www.osgi.org/xmlns/blueprint/compendium/v1.0.0
            http://www.osgi.org/xmlns/blueprint/compendium/v1.0.0/
            blueprint-compendium.xsd">
...
</components>
```

用于使用来自 OSGi 配置管理服务的值来配置导出服务的 service-properties。

包含于：`<service-properties>`。

属性：

- **持久性 ID**：应从 OSGi 配置管理服务中提取值的持久性 ID。

- **更新**：指定如果 Configuration Admin Service 中的属性发生更改，是否会更新属性。
  - 有效值：true, false。
  - 默认值：false。

### <default-properties>
这是一组默认属性，用于应用于 `<property-placeholder>` 中。

包含于：`<property-placeholder>`。

可包含：`<prop>`（来自 Blueprint Service 命名空间）。

属性：

- **持久性 ID**：`<component>` 的配置在 Configuration Admin Service 中存储的持久性 ID。

- **更新**：指定如果 Configuration Admin Service 中的属性发生更改，是否会更新属性。
  - 有效值：true, false。
  - 默认值：false。

### <managed-component>
在 `<managed-component-factory>` 下管理的组件。

属性：

- **类**：组件的完全限定类名。

- **销毁方法**：当此组件从上下文中移除时要调用的方法。

- **工厂组件**：与 factory-method 连用，用于标识提供工厂方法的另一个组件。

- **工厂方法**：用于创建 bean 的工厂方法，以替代构造函数。工厂方法要么是 factory-component 属性引用的组件上的方法，要么（如果未指定 factory-component）是此组件类上的静态方法。

- **初始化方法**：容器在组件创建后要调用的初始化方法。

### <managed-properties>
定义一个组件，该组件将使用给定持久性 ID 的 OSGi 配置管理服务中的属性按名称自动装配。

包含于：`<component>`。

属性：

- **持久性 ID**：`<component>` 的配置在 Configuration Admin Service 中存储的持久性 ID。

- **更新方法**：当 Configuration Admin Service 中的值更新时，要在组件上调用的方法。与 bean 管理的更新策略连用。

- **更新策略**：当后备配置发生更改时，用于更新 `<component>` 属性的策略。默认情况下，组件初始连线后不应用任何更新。bean 管理策略意味着将调用由 update-method 标识的方法。容器管理意味着容器将自动装配 `<component>` 属性。
  - 有效值：bean-managed, container-managed, none。
  - 默认值：none。

### <managed-service-factory>
定义一个或多个 `<component>` 的集合，其属性应使用给定持久性 ID 的 OSGi 配置管理服务中的值自动装配。它还类似于 `<service>`，因为它将 `<component>` 发布为服务。

可包含：`<managed-component>`。

属性：

- **自动导出**：启用 Spring-DM 以自动确定此服务将宣传的服务接口集。如果设置为 interfaces，则该服务将在其实现的所有接口下宣传。如果设置为 class-hierarchy，则该服务将在服务实现的类层次结构中的所有类下宣传。如果设置为 all-classes，则将同时使用接口和服务类层次结构中的类。
  - 有效值：all-classes, class-hierarchy, disabled, 和 interfaces。
  - 默认值：disabled。

- **工厂持久性 ID**：`<bean>` 的配置在 Configuration Admin Service 中存储的持久性 ID。

- **接口**：服务将在其下宣传的接口。
