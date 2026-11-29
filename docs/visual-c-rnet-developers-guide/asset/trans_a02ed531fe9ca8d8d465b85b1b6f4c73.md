

```
if(!CryptExportKey(hKey, hXchgKey, SIMPLEBLOB, 0, pbKeyBlob,
    &dwKeyBlobLen))
{
    MessageBox("Error during CryptExportKey", NULL, MB_OK |
    MB_ICONEXCLAMATION);
    PostQuitMessage();
}
```

导出 blob 密钥（用户公钥和随机密钥的组合）是一个三步过程。你需要调用 **CryptExportKey()** 两次。前两个值是密钥：随机密钥和用户密钥。第三个参数告诉 Windows 要创建哪种类型的 blob。大多数 CSP 支持两个值：SIMPLEBLOB 或 PUBLICKEYBLOB。第四个参数用于标志。除非 CSP 出于某些目的使用它，否则始终将此值设置为 0。第五个参数指向用于存储 blob 的缓冲区。如果使用 NULL 值调用 **CryptExportKey()**，它会在第六个参数中返回缓冲区大小。我们在第一次调用该函数时就是这样做的。当你实际调用 **CryptExportKey()** 来创建 blob 时，第六个参数通常包含缓冲区的大小。（此处显示的源代码还包含一个内存分配函数调用。）

现在我们有了可用的 blob，是时候进行一些维护工作了。首先确保销毁用户的公钥。试想一下，破解者会在内存中四处查找破解你代码的方法。将密钥留在内存中是做到这一点的最快方式之一。销毁密钥是维护安全环境的必要部分。以下源代码调用 **CryptDestroyKey()** 函数来删除公钥。

```
// Release key exchange key handle.
CryptDestroyKey(hXchgKey);
hXchgKey = 0;
```

是时候将 blob 发送到目标文件了。blob 构成了接收者稍后用于解密文件的头部。但是，没有数据，头部也没什么用。首先，你需要为数据定义一个块大小。如果你使用的是块密码，CSP 会提供一个可供使用的块大小。块密码通常还要求在文件末尾添加一个额外的空白块。使用流密码时，你可以定义任何方便的块加密大小（Microsoft 建议块大小为 1,000 字节）。一次将一个数据块读入缓冲区，使用以下代码对其进行加密，并将块写入目标文件。

```
// Encrypt data.
if(!CryptEncrypt (hKey, 0, eof, 0, pbBuffer, &dwCount, dwBufferLen))
{
    MessageBox("Error during CryptEncrypt", NULL, MB_OK |
    MB_ICONEXCLAMATION);
    PostQuitMessage();
}
```

你可以在循环中处理数据，直到处理完所有块。确保在任何不完整块的末尾进行填充。CryptoAPI 在解密过程中依赖于偶数块大小。

## 确保安全下载互联网代码

除了 Microsoft 之外，至少还有几家供应商使用 ActiveX 控件在 Internet 上提供代码。例如，Adobe Acrobat Reader 是一种常用的 ActiveX 控件，用于在线以 PDF 格式阅读文档。试图使此代码免受病毒感染可能会给供应商带来重大问题。在本节中，我们将介绍 Microsoft 针对该问题的解决方案，即 Windows Trust Provider Service API。你将了解这项技术的工作原理，以及获取详细信息的途径建议。

在本节中，我们还将介绍 Windows 软件发布信任提供程序——这是一个 Windows Verify Trust API 插件，用于验证下载组件的可信度。它使用多种方法，包括检查本地规则（例如浏览器中的安全相关复选框）以及文件本身中的加密信息（例如数字签名）。

最后，我们将学习如何对 ActiveX 控件进行签名。对控件签名可以移除用户在每次下载包含 ActiveX 控件的页面时看到的“不可信”消息。

## 使用 Windows Verify Trust API

Windows Trust Verification API 是确定任何 Windows 对象可信度的通用方法。无论该对象是请求服务的客户端、请求信息的服务器、下载的文档还是 ActiveX 控件，都无关紧要。与 Windows 支持的大多数 API 一样，Windows Trust Verification API 是可扩展的——你可以添加新功能来执行扩展检查。作为 Internet Explorer 一部分提供的一个扩展是 Windows 软件发布信任提供程序。我们将在下一节中介绍它。

Windows Trust Verification API 使用多种方法来检查文件的可信度。最常见的两种方法是检查系统规则以及验证随对象附带的任何证书或数字签名。Windows Trust Verification API 还依赖于外部证书。例如，许多流行的 Internet 加密标准目前使用公钥和私钥。应用程序会在文件头中传递公钥（要了解此工作原理的示例，请参阅本章前面关于加密文件的章节）。私钥位于用户的计算机上。要解密文件，你需要公钥和私钥。由于只有用户拥有私钥，因此没有其他人可以查看该文件。某些方案还会添加一个随机密钥，当与公钥结合使用时，这使得破解者几乎不可能在不单独解密每个文件的情况下入侵多个文件。

系统规则可能存储在多个位置。例如，浏览器会将其“信任”信息作为配置文件的一部分或存储在注册表中。系统管理员还会在单个用户的注册表文件或所有人使用的域设置中设置策略。策略的确切位置取决于你使用的 Windows 版本、是否启用了多用户（在 Windows 9x 下）以及系统管理员想要实施的策略类型（系统或个人）。你还可以使用信任提供程序（CPS）规则。（规范中使用的精确术语是“信任提供程序”，因为规则来源可以是任何受信任的机构，而不仅仅是 CPS。）例如，告诉你的浏览器任何由某个信任提供程序认证的人都是可信的，这将验证负担放在了信任提供程序身上。信任提供程序会将特定对象类型、提供的信任级别和所有者名称列表定义为信任验证规则的一部分。用户操作也会影响 Windows Trust Verification API 使用的规则。例如，当用户告诉系统某个供应商是可信的时，Windows 会将该信息放在注册表中。从那时起，每次 Windows Trust Verification Service 在认证中看到该供应商的名称时，它都会在不再检查的情况下通过该对象。

现在你已经了解了这个 API 能为你做什么，让我们快速看看 API 本身。你最感兴趣的调用是：

```
WinVerifyTrust (HWND hWnd, DWORD dwTrustProvider, DWORD dwActionID, LPVOID ActionData);
```

如你所见，该调用需要四个参数。第一个参数是当前窗口的句柄。此参数的目的是告诉 WinVerifyTrust() 有用户可用来做出决策。例如，该调用可能想询问是否下载未签名的文件。可以通过将 INVALID_HANDLE_VALUE 替换为窗口句柄，在没有用户的情况下检查对象的可信度。如果你希望用户的桌面而不是当前应用程序来处理任何交互，请使用值 0。第二个参数定义关于信任事项应询问谁。Windows 默认识别两个值：WIN_TRUST_PROVIDER_UNKNOWN（根据你想要执行的操作查找信任提供程序）或 WIN_TRUST_SOFTWARE_PUBLISHER（实际的软件发布者）。如果你选择 WIN_TRUST_PROVIDER_UNKNOWN 选项，Windows 会尝试查找包含你想要执行的操作的注册表项。如果找不到这样的项，WinVerifyTrust() 函数将返回 TRUST_E_PROVIDER_UNKNOWN。第三个参数指定一个操作。它告诉信任提供程序你想要做什么。由于每个信任提供程序都不同，你需要查看信任提供程序文档以获取有效操作列表。最后一个参数的内容也取决于你使用的信任提供程序。在大多数情况下，你会告诉信任提供程序至少要检查哪些数据。某些信任提供程序还可能请求有关所需信任级别或信任决策上下文的信息。

一旦你进行调用，WinVerifyTrust 将返回一个特定于信任提供程序的值。在某些情况下，它还可能返回四个标准值之一。你会注意到，这四个值都是错误值——Windows Trust Verification API 不定义任何默认成功消息。以下列表显示了这四个值，并对每个值进行了说明。

- **TRUST_E_SUBJECT_NOT_TRUSTED** 通常，信任提供程序使用比此消息更具体的错误消息。此返回值表明该对象未针对指定的操作受到信任。不幸的是，除非信任提供程序提供通用操作，或者你只需要针对特定对象执行单个操作，否则你需要为每个操作调用一次 WinVerifyTrust()。
- **TRUST_E_PROVIDER_UNKNOWN** 当 Windows 无法根据你请求的操作找到特定的信任提供程序时，会返回此错误消息。
- **TRUST_E_ACTION_UNKNOWN** 如果信任提供程序不支持请求的操作，Windows 会返回此错误值。WinVerifyTrust 依赖于注册表项，而不是查询信任提供程序来验证有效操作。简而言之，注册表损坏可能会阻止对特定操作使用信任提供程序。
- **TRUST_E_SUBJECT_FORM_UNKNOWN** 如果数据参数格式不正确或包含不完整的信息，你通常会看到此错误。信任提供程序可能无法找到你想要验证的对象，并会返回此消息。

## 理解 Windows 软件发布信任提供程序

Windows 软件发布信任提供程序是 Windows Trust Verification API 的一个插件，允许应用程序检查组件的数字签名或证书。这些工具中的任何一个都会将文件标识为由用户系统上受信任的发布者发布的正品软件。与 Windows Trust Verification API 一样，此 API 使用许多技术和信息来源来确定文档的可信度。

