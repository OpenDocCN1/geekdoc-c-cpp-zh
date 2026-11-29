
层。我们实现这一目标的方法是（1）通过将文件头与数据包内容分离，分别为它们创建独立的段；以及（2）尽可能多地识别数据包段中的头部结构，从而用户无需手动解析文件内容。以下讨论仅关注 pcap 加载器中的 load_file 组件，因为 accept_file 函数是 accept_simple_file 函数的简单改编，仅修改为识别 pcap 魔数。

为了突出显示头部结构，我们需要在加载阶段于 IDA 的结构窗口中定义一些常用的结构。这使得加载器能够在已知这些字节的类型时，自动将字节组格式化为结构。Pcap 头部结构以及描述以太网、IP、TCP 和 UDP 头的各种网络相关结构已在 IDA 的 GNU C++ Unix 类型库中定义；然而，在 5.3 之前的 IDA 版本中，IP 头部结构（iphdr）的定义是不正确的。load_pcap_file 采取的第一步是调用一个我们编写的名为 add_types 的辅助函数，以便处理将结构导入到新数据库中的工作。我们将考察 add_types 的两种可能版本：一种利用 IDA GNU C++ Unix 类型库中声明的类型，另一种则是 add_types 自行处理所有必需的结构声明的版本。

第一个版本加载 GNU C++ Unix 类型库，然后从新加载的类型库中提取类型标识符。add_types 的这个版本展示如下：

```c
void add_types() {
#ifdef ADDITL_DEFAULT
    add_til2("gnuunx.til", ADDITL_SILENT);
#else
    add_til("gnuunx.til");
#endif
    pcap_hdr_struct = til2idb(-1, "pcap_file_header");
    pkt_hdr_struct = til2idb(-1, "pcap_pkthdr");
    ether_struct = til2idb(-1, "ether_header");
    ip_struct = til2idb(-1, "iphdr");
    tcp_struct = til2idb(-1, "tcphdr");
    udp_struct = til2idb(-1, "udphdr");
}
```

定义在 typinf.hpp 中的 add_til 函数用于将现有的类型库文件加载到数据库中。随着 IDA 版本 5.1 的推出，add_til 函数已被 add_til2 取代。这些函数是 SDK 中通过第 8 章讨论的类型窗口加载 .til 文件的等价操作。一旦类型库被加载，til2idb 函数可用于将单个类型导入当前数据库。这是在第 8 章中描述过的向结构窗口添加标准结构的编程等价操作。til2idb 函数返回一个类型标识符，当我们希望将一段字节转换为特定的结构化数据类型时，需要该标识符。我们选择将这些类型标识符保存为全局变量（每个变量类型均为 tid_t），以便在加载过程后期更快地访问类型。

这个第一个版本的 add_types 有两个缺点：事实是我们仅为了获取访问六个数据类型的权限就需要导入整个类型库；并且如前所述，IDA 内置的结构定义可能不正确，这会导致我们在加载过程后期尝试应用这些结构时出现问题。

add_types 的第二个版本展示了通过解析实际的 C 风格结构声明来动态构建类型库的过程。这个版本展示如下：

```c
void add_types() {
    til_t *t = new_til("pcap.til", "pcap header types"); //空类型库
    parse_decls(t, pcap_types, NULL, HTI_PAX1); //将C声明解析到库中
    sort_til(t); //修改til后必需

    pcap_hdr_struct = import_type(t, -1, "pcap_file_header");
    pkt_hdr_struct = import_type(t, -1, "pcap_pkthdr");
    ether_struct = import_type(t, -1, "ether_header");
    ip_struct = import_type(t, -1, "iphdr");
    tcp_struct = import_type(t, -1, "tcphdr");
    udp_struct = import_type(t, -1, "udphdr");
    //释放临时库
    free_til(t);
}
```

在这种情况下，使用 new_til 函数创建一个临时的、空的类型库。新类型库通过解析一个包含加载器所需类型的有效 C 结构定义的字符串（pcap_types）来填充。pcap_types 字符串的前几行展示如下：

```c
char *pcap_types =
"struct pcap_file_header {\n"
"int magic;\n"
"short version_major;\n"
"short version_minor;\n"
"int thiszone;\n"
"int sigfigs;\n"
"int snaplen;\n"
"int linktype;\n"
"};\n"
"..."
```

pcap_types 的声明继续下去，包含了 pcap 加载器所需的所有结构的定义。为了简化解析过程，我们选择将所有结构定义中使用的数据声明更改为使用标准 C 数据类型。

HTI_PAX1 常量定义在 tpi.hpp 中，是可用于控制内部 C 解析器行为的众多 HTI_XXX 值之一。在这种情况下，正在请求 1 字节边界的结构打包。修改之后，预期使用 sort_til 对类型库进行排序，此时它就可以使用了。`import_type` 函数以类似于 `til2idb` 的方式从指定的类型库中将请求的结构类型提取到数据库中。在这个版本中，同样我们将返回的类型标识符保存为全局变量，以便在加载过程后期使用。该函数通过使用 `free_til` 函数删除临时类型库来完成，以释放类型库占用的内存。与第一个版本不同，在这个版本的 `add_types` 中，我们可以完全控制导入到数据库中的数据类型，并且无需导入我们没有使用意图的完整结构库。

顺便一提，使用 `store_til` 函数（应在此前调用 `compact_til`）将临时类型库文件保存到磁盘也是可能的。由于要构建的类型很少，在这种情况下这样做几乎没有好处，因为每次加载器执行时构建结构都与构建并分发必须正确安装的特殊用途类型库同样容易，而最终并未节省大量时间。

我们将注意力转向 `load_pcap_file` 函数，我们可以看到调用 `add_types` 来初始化数据类型，如前所述；创建文件注释；随后将 pcap 文件头加载到数据库中，在头字节周围创建一段，并将头字节转换为 `pcap_file_header` 结构。

```c
void idaapi load_pcap_file(linput_t *li, ushort, const char *) {
    ssize_t len;
    pcap_pkthdr pkt;

    add_types();                    //向数据库添加结构模板
    create_filename_cmt();          //创建主文件头注释
    //从数据库将pcap文件头加载到文件中
    file2base(li, 0, 0, sizeof(pcap_file_header), FILEREG_PATCHABLE);
    //尝试添加一个新的数据段来包含文件头字节
    if (ladd_segm(0, 0, sizeof(pcap_file_header), ".file_header", CLASS_DATA)) {
        loader_failure();
    }
    //将文件头字节转换为pcap_file_header
    doStruct(0, sizeof(pcap_file_header), pcap_hdr_struct);
    ///... 继续
}
```

再次，我们看到使用 `file2base` 将从新打开的磁盘文件中加载内容到数据库中。一旦 pcap 文件头内容被加载，它在数据库中拥有自己的段，并且使用在 `bytes.hpp` 中声明的 `doStruct` 函数将 `pcap_file_header` 结构应用于所有头字节，该函数是 SDK 中相当于使用 Edit ▶ Struct Var 将连续的字节块转换为结构的操作。`doStruct` 函数期望一个地址、一个大小和一个类型标识符，并将给定地址处的 size 字节转换为给定类型。

load_pcap_file 函数继续阅读所有数据包内容，并在数据包内容周围创建一个单一的 .packets 段，展示如下：

```c
//... load_pcap_file的后续部分
uint32 pos = sizeof(pcap_file_header);    //文件位置跟踪器
while ((len = qread(li, &pkt, sizeof(pkt))) != sizeof(pkt)) {
    mem2base(&pkt, pos, pos + sizeof(pkt), pos);    //将头传输到数据库
    pos += sizeof(pkt);        //更新位置指针指向数据包内容
    //现在根据存在的数据包字节数读取数据包内容
    file2base(li, pos, pos + pkt.caplen, FILEREG_PATCHABLE);
    pos += pkt.caplen;        //更新位置指针指向下一个头
}
//在数据包内容周围创建一个新的段。此段从pcap文件头结束处开始。
if (!add_segm(0, sizeof(pcap_file_header), pos, ".packets", CLASS_DATA)) {
    loader_failure();
}
//获取新段的句柄
segment_t *s = getseg(sizeof(pcap_file_header));
//以便我们可以设置32位寻址模式
set_segm_addressing(s, 1);  //设置32位寻址
//... 继续
```

在上面的代码中，mem2base 函数是新的，用于将已加载到内存中的内容传输到数据库中。load_pcap_file 函数通过在数据库的所有可能位置应用结构模板来结束。我们必须在创建段之后应用结构模板；否则，创建段的操作将删除所有已应用的结构模板，使我们的所有辛勤工作付诸东流。该函数的第三部分也是最后一部分展示如下：

```c
//... load_pcap_file的后续部分
//为数据库中的每个数据包应用头结构
for (uint32 ea = s->startEA; ea < pos;) {
    uint32 pcap = ea;        //数据包起始位置
    //应用pcap数据包头结构
    doStruct(pcap, sizeof(pcap_pkthdr), pkt_hdr_struct);
    uint32 eth = pcap + sizeof(pcap_pkthdr);
    //应用以太网头结构
    doStruct(eth, sizeof(ether_header), ether_struct);
    //测试以太网类型字段
    uint16 etype = get_word(eth + 12);
    etype = (etype >> 8) | (etype << 8);  //htons

    if (etype == ETHER_TYPE_IP) {
        uint32 ip = eth + sizeof(ether_header);
        //应用IP头结构
        doStruct(ip, sizeof(ip_hdr), ip_struct);
        //测试IP协议
        uint8 proto = get_byte(ip + 9);
        //计算IP头长度
```

