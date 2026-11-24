

- 8. 在 TODO 注释之后，添加执行以下任务的代码：
  - a. 创建名为 vertexAngleDegrees 的整数变量。使用 vertexA 滑块控件的值初始化此变量。
    > 提示：使用滑块控件的 Value 属性读取值。该值作为 Double 值返回，因此请使用强制转换将其转换为整数。此强制转换是安全的，因为滑块控件被配置为在小范围内返回整数值，因此不会丢失数据。
  - b. 创建名为 lengthSideAB 的整数变量。使用 sideAB 滑块控件的值初始化此变量。
  - c. 创建名为 lengthSideCD 的整数变量。使用 sideCD 滑块控件的值初始化此变量。
  - d. 创建名为 heightOfTrapezoid 的整数变量。使用 height 滑块控件的值初始化此变量。

  你的代码应类似于以下代码示例。

  ```csharp
  private void visualize_Click(object sender, RoutedEventArgs e)
  {
      try
      {
          // TODO: Retrieve the values specified by the user. These values are used to create the trapezoid.
          int vertexAngleDegrees = (int)vertexA.Value;
          int lengthSideAB = (int)sideAB.Value;
          int lengthSideCD = (int)sideCD.Value;
          int heightOfTrapezoid = (int)height.Value;
          ...
      }
      ...
  }
  ```

- 9. 在注释 TODO: Call the CreateTrapezoid method and build a trapezoid object 之后，添加一条语句，创建名为 trapezoid 的动态变量，并使用 CreateTrapezoid 方法返回的值对其进行初始化。将变量 vertexAngleDegrees、lengthSideAB、lengthSideCD 和 heightOfTrapezoid 作为参数传递给 CreateTrapezoid 方法。

  你将在后续步骤中实现 CreateTrapezoid 方法。该方法将使用指定数据创建 Ruby Trapezoid 类的实例并返回它。

  你的代码应类似于以下代码示例。

  ```csharp
  private void visualize_Click(object sender, RoutedEventArgs e)
  {
      try
      {
          // TODO: Call the CreateTrapezoid method and build a trapezoid object.
          dynamic trapezoid = CreateTrapezoid(vertexAngleDegrees,
              lengthSideAB, lengthSideCD, heightOfTrapezoid);
          ...
      }
      ...
  }
  ```

- 10. 在注释 TODO: Display the lengths of each side, the internal angles, and the area of the trapezoid 之后，添加一条调用 DisplayStatistics 方法的语句。将 trapezoid 对象和 trapezoidStatistics 文本块作为参数传递给此方法。

  你将在后续步骤中实现 DisplayStatistics 方法。该方法将调用 Ruby Trapezoid 类的 to_s 和 area 方法，并在 WPF 窗口的 Ruby Test 选项卡右侧的 trapezoidStatistics 文本块中显示结果。

  你的代码应类似于以下代码示例。

  ```csharp
  private void visualize_Click(object sender, RoutedEventArgs e)
  {
      try
      {
          // TODO: Display the lengths of each side, the internal angles, and the area of the trapezoid.
          DisplayStatistics(trapezoid, this.trapezoidStatistics);
          ...
      }
      ...
  }
  ```

- 11. 在注释 TODO: Display a graphical representation of the trapezoid 之后，添加一条调用 RenderTrapezoid 方法的语句。将 trapezoid 对象和 trapezoidCanvas 画布控件作为参数传递给此方法。

  RenderTrapezoid 方法已完成。该方法将查询 Ruby Trapezoid 对象的属性，并使用它们在窗口下方的画布上绘制梯形的表示。

  你的代码应类似于以下代码示例。

  ```csharp
  private void visualize_Click(object sender, RoutedEventArgs e)
  {
      try
      {
          // TODO: Display a graphical representation of the trapezoid.
          RenderTrapezoid(trapezoid, this.trapezoidCanvas);
      }
      ...
  }
  ```

- 12. 在任务列表中，找到 TODO: Create an instance of the Ruby runtime 任务，然后双击此任务。此任务位于 CreateTrapezoid 方法中。

- 13. 在此方法开头，删除引发 NotImplementedException 异常的语句。在注释之后，添加一条创建名为 rubyRuntime 的 ScriptRuntime 对象的语句。使用 Ruby 类的静态 CreateRuntime 方法返回的值初始化 rubyRuntime 变量。

  你的代码应类似于以下代码示例。

  ```csharp
  private dynamic CreateTrapezoid(int vertexAngleDegrees, int lengthSideAB, int lengthSideCD, int heightOfTrapezoid)
  {
      // TODO: Create an instance of the Ruby runtime.
      ScriptRuntime rubyRuntime = Ruby.CreateRuntime();
      ...
  }
  ```

- 14. 在注释 TODO: Run the Ruby script that defines the Trapezoid class 之后，添加一条创建名为 rubyScript 的动态对象的语句。使用 rubyRuntime 对象的 UseFile 方法返回的值初始化 rubyScript 变量。将 rubyCode 常量作为参数传递给 UseFile 方法。

  此语句会导致 Ruby 运行时加载 Trapezoid.rb 脚本。rubyScript 对象包含对该脚本的引用，你可以使用该引用调用在该脚本中定义的函数和访问类。

  你的代码应类似于以下代码示例。

  ```csharp
  private dynamic CreateTrapezoid(int vertexAngleDegrees, int lengthSideAB, int lengthSideCD, int heightOfTrapezoid)
  {
      ...
      // TODO: Run the Ruby script that defines the Trapezoid class.
      dynamic rubyScript = rubyRuntime.UseFile(rubyCode);
      ...
  }
  ```

- 15. 在注释 TODO: Call the CreateTrapezoid method in the Ruby script to create a trapezoid object 之后，添加一条创建名为 rubyTrapezoid 的动态对象的语句。使用 rubyScript 对象的 CreateTrapezoid 方法返回的值初始化 rubyTrapezoid 变量。将变量 vertexAngleDegrees、lengthSideAB、lengthSideCD 和 heightOfTrapezoid 作为参数传递给 CreateTrapezoid 方法。

  此语句会调用 Ruby 脚本中的 CreateTrapezoid 函数。DLR 将封送指定的参数，并将其作为参数传递给 CreateTrapezoid 函数。此函数创建 Trapezoid 类的实例并返回它。rubyTrapezoid 对象随后保存对该对象的引用。

  注意：rubyScript 变量是动态对象，因此 IntelliSense 不会显示 CreateTrapezoid 方法。

  你的代码应类似于以下代码示例。

  ```csharp
  private dynamic CreateTrapezoid(int vertexAngleDegrees, int lengthSideAB, int lengthSideCD, int heightOfTrapezoid)
  {
      ...
      // TODO: Call the CreateTrapezoid method in the Ruby script to create a trapezoid object.
      dynamic rubyTrapezoid = rubyScript.CreateTrapezoid(
          vertexAngleDegrees, lengthSideAB, lengthSideCD,
          heightOfTrapezoid);
      ...
  }
  ```

- 16. 在注释 TODO: Return the trapezoid object 之后，添加一条返回 rubyTrapezoid 变量中值的语句。

  你的代码应类似于以下代码示例。

  ```csharp
  private dynamic CreateTrapezoid(int vertexAngleDegrees, int lengthSideAB, int lengthSideCD, int heightOfTrapezoid)
  {
      ...
      // TODO: Return the trapezoid object.

      return rubyTrapezoid;
  }
  ```

- 17. 在任务列表中，找到 TODO: Use a StringBuilder object to construct a string holding the details of the trapezoid 任务，然后双击此任务。此任务位于 DisplayStatistics 方法中。

- 18. 在注释之后，添加一条创建名为 builder 的新 StringBuilder 对象的语句。你的代码应类似于以下代码示例。

  ```csharp
  private void displayStatistics(dynamic trapezoid, TextBlock trapezoidStatistics)
  {
      // TODO: Use a StringBuilder object to construct a string holding the details of the trapezoid.

      StringBuilder builder = new StringBuilder();
  }
  ```

- 19. 在注释 TODO: Call the to_s method of the trapezoid object to return the details of the trapezoid as a string 之后，添加一条调用 trapezoid 变量的 ToString 方法并将结果追加到 builder 对象末尾的语句。

  DLR 会自动将 ToString 方法调用转换为对 Ruby 对象中 to_s 方法的调用。to_s 方法构建一个 Ruby 字符串，该字符串将被封送取消为 .NET Framework 字符串。

  你的代码应类似于以下代码示例。

  ```csharp
  private void displayStatistics(dynamic trapezoid, TextBlock trapezoidStatistics)
  {
      ...
      // TODO: Call the to_s method of the trapezoid object to return the details of the trapezoid as a string.
  }
  ```

