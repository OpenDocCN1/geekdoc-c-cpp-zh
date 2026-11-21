
配置方法就绪后，让我们编写第一个测试方法。我们先从一个简单的测试开始，该测试断言 BundleContext 已被注入：

```
Download dwm/bundle-tests/src/test/java/dwm/index/test/IndexServiceBundleTest.java

@Test
public void bundleContextShouldNotBeNull() {
    assertNotNull(bundleContext);
}
```

与任何 JUnit 4 测试用例一样，Pax Exam 测试用例中的测试方法都使用 @Test 注解。bundleContextShouldNotBeNull() 方法仅断言 BundleContext 不为 null。如果测试设置因任何原因失败，即时生成的 bundle 将不会被创建和安装，该测试也将失败。

这个不起眼的小测试方法实际上几乎没有测试任何内容——当然也不会对索引服务做任何断言。但在编写更多测试方法之前，让我们先运行测试并看到它通过，以获得一些快速的满足感。该测试应该可以在你选择的 IDE 中运行，但我留给你自己在 IDE 中尝试。相反，我将通过 Maven 的 test 目标来运行测试：

```
bundle-tests% mvn test
[INFO] Scanning for projects...
...
[PaxRunnerTestContainer] - Starting up the test container (Pax Runner 0.17.2 )
[ConfigurationImpl] - Using config [classpath:META-INF/runner.properties]
[ Run ] - Using only arguments from command line
...
[ PlatformImpl ] - Preparing framework [Equinox 3.4.1]
[ PlatformImpl ] - Downloading bundles...
[ StreamUtils ] - Equinox 3.4.1 (v20080826) : downloading...
[ StreamUtils ] - Equinox 3.4.1 (v20080826) : 997883 bytes @ [ 6929kbps ]
...
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 17.551 sec
```

结果：

```
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0

-------------------------------------------------------
[INFO] BUILD SUCCESSFUL
-------------------------------------------------------
[INFO] Total time: 21 seconds
[INFO] Finished at: Fri Mar 06 16:54:53 CST 2009
[INFO] Final Memory: 10M/23M
-------------------------------------------------------
bundle-tests%
```

测试看起来通过得很漂亮。但如果你仔细看，会发现更有趣的事情。测试运行时，Pax Exam 启动 OSGi 框架（在这里是 Equinox），然后安装并启动多个 bundle。其中启动的 bundle 包括 Pax Exam 即时生成的一个包含 IndexServiceBundleTest 的 bundle。因此，IndexServiceBundleTest 将能够通过 OSGi 框架与索引服务交互，就像索引服务的真实消费者一样。

说到测试索引服务，我们需要编写另一个测试方法来断言索引服务确实在履行其职责。

## 测试索引服务

要测试索引服务，我们需要编写一个测试方法，通过 OSGi 服务注册表获取对服务的引用，然后调用索引服务上的方法。下面的测试方法正是这样做的：

```
@Test
public void shouldIndexAndFindAJarFileObject() throws Exception {
    IndexService indexService = retrieveIndexService();

    JarFile jarFile = new JarFile();
    jarFile.setRepository("http://repo1.maven.org/maven2");
    jarFile.setGroupId("com.dudewheresmyjar");
    jarFile.setArtifactId("domain");
    jarFile.setVersion("1.0.0");
    jarFile.setRawUrl(
        "http://repo1.maven.org/maven2/com/dudewheresmyjar/domain/1.0.0");

    indexService.addJarFile(jarFile);

    List<JarFile> foundJarFiles = indexService.findJarFiles("domain");
    assertEquals(1, foundJarFiles.size());

    JarFile foundJarFile = foundJarFiles.get(0);
    assertEquals(jarFile.getRepository(), foundJarFile.getRepository());
    assertEquals(jarFile.getGroupId(), foundJarFile.getGroupId());
    assertEquals(jarFile.getArtifactId(), foundJarFile.getArtifactId());
    assertEquals(jarFile.getVersion(), foundJarFile.getVersion());

    indexService.removeJarFile(foundJarFile);
    foundJarFiles = indexService.findJarFiles("domain");
    assertEquals(0, foundJarFiles.size());
}
```

这个测试方法比第一个更有趣一些。它首先通过调用 retrieveIndexService() 获取对索引服务的引用（我们稍后会看到），并断言它不为 null。然后它创建一个测试 JAR 文件并请求索引服务对其进行索引。接下来，它搜索索引并断言最初被索引的 JAR 文件可以被找到。最后，它通过从索引中删除 JAR 文件并断言再次搜索时找不到它来清理自身。

至于 retrieveIndexService() 方法，它如下所示：

```
private IndexService retrieveIndexService() throws InterruptedException {
    ServiceTracker tracker = new ServiceTracker(bundleContext,
        IndexService.class.getName(), null);
    tracker.open();
    IndexService indexService = (IndexService) tracker.waitForService(5000);
    tracker.close();
    assertNotNull(indexService);
    return indexService;
}
```

此方法使用服务跟踪器从 OSGi 服务仓库中查找索引服务。我们将在第 5.3 节 _使用服务跟踪器_ 第 101 页中更多地讨论服务跟踪器。

但目前，剩下要做的就是看这个测试通过。所以，让我们再次启动 Maven test 目标：

```
bundle-tests% mvn test
[INFO] Scanning for projects...
...
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 22.442 sec

Results :

Tests run: 2, Failures: 0, Errors: 0, Skipped: 0

-------------------------------------------------------
[INFO]
[INFO] BUILD SUCCESSFUL
[INFO] -------------------------------------------------------
[INFO] Total time: 26 seconds
[INFO] Finished at: Fri Mar 06 16:59:08 CST 2009
[INFO] Final Memory: 10M/22M
[INFO] -------------------------------------------------------
bundle-tests%
```

为了简洁起见，我删除了运行测试时产生的大部分输出。但重点是一样的：测试通过。因此，我们知道我们的索引服务工作正常（或者至少在 shouldIndexAndFindJarFileObject() 方法的预期范围内）。随着我们继续开发应用程序，如果我们所做的更改破坏了索引服务，我们会知道，因为这个测试将是第一个报错的。

我们的应用程序正在逐渐成形。在本章中，我们向混合中添加了另一个 bundle——这次是在 OSGi 服务注册表中发布了一个服务。尽管我们尚未开发任何消费该服务的 bundle，但我们已经能够使用由 Pax Exam 驱动的集成测试对其进行测试。

但如果没有人使用，服务也没什么用。让我们构建一个使用索引服务的东西。

## 5.3 消费 OSGi 服务

如你从第 3 章 Dude, Where's My JAR? 第 45 页中回忆的那样，索引服务最终将有两个消费者：Web 前端和仓库蜘蛛。Web 前端将使用索引服务来搜索满足用户标准的 JAR 文件。蜘蛛将使用索引服务将其在 Maven 仓库中找到的 JAR 文件填充到搜索引擎的索引中。我们将在稍后的第 7 章 Creating Web Bundles 第 129 页中介绍 Web 前端。但我们现在先构建蜘蛛。

首先……仓库蜘蛛代表我们应用程序的另一个模块，因此将包含在其自己的 bundle 中。因此，我们需要创建一个新的 bundle 项目。再次，我们调用 pax-create-bundle 脚本：

```
dwmj% pax-create-bundle -g com.dudewheresmyjar -p dwmj.spider -n spider \
    -v 1.0.0-SNAPSHOT
[INFO] Scanning for projects...
...
[INFO] Archetype created in dir: /Users/wallsc/Projects/projects/dwmj/spider
-------------------------------------------------------
[INFO] BUILD SUCCESSFUL
-------------------------------------------------------
[INFO] Total time: 8 seconds
[INFO] Finished at: Sat Mar 07 16:43:22 CST 2009
[INFO] Final Memory: 10M/19M
-------------------------------------------------------
dwmj%

