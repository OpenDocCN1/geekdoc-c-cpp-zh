

```
ContentProviderOperation.Builder op =
    ContentProviderOperation.newInsert(ContactsContract.RawContacts.CONTENT_URI);
op.withValue(ContactsContract.RawContacts.ACCOUNT_NAME, null);
op.withValue(ContactsContract.RawContacts.ACCOUNT_TYPE, null);
ops.add(op.build());
```

```
op = ContentProviderOperation.newInsert(ContactsContract.Data.CONTENT_URI);
op.withValue(ContactsContract.Data.MIMETYPE,
    ContactsContract.CommonDataKinds.StructuredName.CONTENT_ITEM_TYPE);
op.withValue(ContactsContract.CommonDataKinds.StructuredName.DISPLAY_NAME,
    "Ian Droid");
op.withValueBackReference(ContactsContract.Data.RAW_CONTACT_ID,
    contactIdx);
ops.add(op.build());
```

```
op = ContentProviderOperation.newInsert(ContactsContract.Data.CONTENT_URI);
op.withValue(ContactsContract.CommonDataKinds.Phone.NUMBER,
    "5555551212");
op.withValue(ContactsContract.CommonDataKinds.Phone.TYPE,
    ContactsContract.CommonDataKinds.Phone.TYPE_WORK);
op.withValue(ContactsContract.CommonDataKinds.Phone.MIMETYPE,
    ContactsContract.CommonDataKinds.Phone.CONTENT_ITEM_TYPE);
op.withValueBackReference(ContactsContract.Data.RAW_CONTACT_ID,
    contactIdx);
ops.add(op.build());
```

这里，我们使用 ContentProviderOperation 类来创建一个操作的 ArrayList，以将记录插入设备上的 Contacts 数据库。我们使用 newInsert() 添加的第一条记录是联系人的 ACCOUNT_NAME 和 ACCOUNT_TYPE。我们使用 newInsert() 添加的第二条记录是 ContactsContract.CommonDataKinds.StructuredName.DISPLAY_NAME 列的名称。在分配电话号码等信息之前，我们需要先创建带有名称的联系人。可以将此视为在表中创建一行，该行与电话号码表提供一对多关系。我们使用 newInsert() 添加的第三条记录是我们要添加到 Contacts 数据库的联系人的电话号码。

我们将数据插入位于 ContactsContract.Data.CONTENT_URI 路径的数据库中。我们使用对 getContentResolver().applyBatch() 的调用，一次性应用所有三个 ContentProvider 操作，使用与我们的 Activity 关联的 ContentResolver。

**提示**
此时，你可能会想知道如何确定数据的结构。最好的方法是彻底检查你希望与之集成应用程序的特定内容提供程序的文档。

## 更新记录

插入数据不是你可以做的唯一更改。你也可以更新一行或多行。以下代码块展示了如何在内容提供程序中更新数据。在此示例中，我们更新特定联系人的电话号码字段。

```
String selection = ContactsContract.Data.DISPLAY_NAME + " = ? AND " +
    ContactsContract.Data.MIMETYPE + " = ? AND " +
    ContactsContract.CommonDataKinds.Phone.TYPE + " = ?";
```

```
String[] selectionArgs = new String[] {
    "Ian Droid",
    ContactsContract.CommonDataKinds.Phone.CONTENT_ITEM_TYPE,
    String.valueOf(ContactsContract.CommonDataKinds.Phone.TYPE_WORK)
};
```

```
ArrayList<ContentProviderOperation> ops =
    new ArrayList<ContentProviderOperation>();
```

```
ContentProviderOperation.Builder op =
    ContentProviderOperation.newUpdate(ContactsContract.Data.CONTENT_URI);
    op.withSelection(selection, selectionArgs);
    op.withValue(ContactsContract.CommonDataKinds.Phone.NUMBER, "6501234567");
    ops.add(op.build());
```

```
getContentResolver().applyBatch(ContactsContract.AUTHORITY, ops);
```

同样，我们使用 ContentProviderOperation 类来创建一个操作的 ArrayList，用于更新设备上 Contacts 数据库中的记录——在此示例中，是先前赋予 TYPE_WORK 属性的电话号码字段。这将替换存储在 NUMBER 字段中、当前与联系人关联的任何带有 TYPE_WORK 属性的电话号码。我们使用 newUpdate() 方法添加 ContentProviderOperation，并再次在 ContentResolver 类上使用 applyBatch() 来完成更改。然后我们可以确认只更新了一行。

## 删除记录

现在你已经用示例用户数据弄乱了你的 Contacts 应用程序，你可能想要删除其中一些数据。删除数据相当简单。不过，再次提醒：你应该仅在测试设备上使用这些示例，以免意外从设备中删除所有联系人数据。

### 删除所有记录

以下代码删除给定 URL 中的所有行。请记住，执行此类操作时应格外小心。

```
ArrayList<ContentProviderOperation> ops = new ArrayList<ContentProviderOperation>();
```

```
ContentProviderOperation.Builder op = ContentProviderOperation.newDelete(ContactsContract.RawContacts.CONTENT_URI); ops.add(op.build());
```

```
getContentResolver().applyBatch(ContactsContract.AUTHORITY, ops);
```

newDelete() 方法删除给定 URL 中的所有行，在此示例中包括 RawContacts.CONTENT_URI 位置中的所有行（换句话说，即所有联系人条目）。

### 删除特定记录

通常，你希望通过添加选择过滤器来选择要删除的特定行，这些过滤器将删除匹配特定模式的行。

例如，以下 newDelete() 操作匹配名为 Ian Droid 的所有联系人记录，我们在本章前面创建联系人时使用了该名称。

```
String selection = ContactsContract.Data.DISPLAY_NAME + " = ? ";
```

```
String[] selectionArgs = new String[] { "Ian Droid" };
```

```
ArrayList<ContentProviderOperation> ops = new ArrayList<ContentProviderOperation>();
ContentProviderOperation.Builder op =
    ContentProviderOperation.newDelete(ContactsContract.RawContacts.CONTENT_URI);
op.withSelection(selection, selectionArgs);
ops.add(op.build());

getContentResolver().applyBatch(ContactsContract.AUTHORITY, ops);
```

## 使用第三方内容提供程序

任何应用程序都可以实现内容提供程序，以安全可靠地与设备上的其他应用程序共享其信息。有些应用程序仅使用内容提供程序在内部共享信息——例如，在其自身品牌内。其他应用程序会发布其提供程序的规范，以便其他应用程序可以与之集成。
如果你在 Android 源代码中探索，或遇到想要使用的内容提供程序，请考虑这一点：Android 平台上有许多其他内容提供程序可用，尤其是某些通常预装的 Google 应用程序（日历、消息等）所使用的那些。不过，请注意，仅仅因为你碰巧知道它们的工作原理或对其进行了逆向工程，就使用未记录的内容提供程序通常不是个好主意。使用未记录和非官方的内容提供程序可能会导致你的应用程序不稳定。Android 开发者博客上的这篇文章很好地论证了为什么应该在商业应用程序中劝阻此类黑客行为：
http://android-developers.blogspot.com/2010/05/be-careful-with-content-providers.html.

## 摘要

如果其他 Android 应用程序将其数据作为内容提供程序公开，你的应用程序可以利用这些数据。MediaStore、CallLog 和 ContactsContract 等内容提供程序可以被其他 Android 应用程序利用，从而为用户提供强大且身临其境的体验。应用程序还可以通过成为内容提供程序来相互共享数据。成为内容提供程序涉及实现一组方法，用于管理如何以及公开哪些数据以供其他应用程序使用。

## 测验问题

- 1. 访问手机和外部存储设备上的媒体的内容提供程序名称是什么？
- 2. 判断正误：MediaStore.Images.Thumbnails 类用于检索图像文件的缩略图。
- 3. 访问 CallLog 内容提供程序提供的信息需要什么权限？
- 4. 向 UserDictionary 提供程序的自定义用户字典添加单词的方法调用是什么？
- 5. 判断正误：Contacts 内容提供程序是在 API 级别 5 中添加的。

## 练习

- 1. 使用 Android 文档，确定与 ContactsContract 内容提供程序关联的所有表。
- 2. 创建一个应用程序，能够将用户在 EditText 字段中输入的单词添加到 UserDictionary 内容提供程序中。
- 3. 创建一个应用程序，能够使用 ContactsContract 内容提供程序为联系人添加电子邮件地址。如前所述，始终在测试设备上运行内容提供程序代码，而不是在个人设备上运行。

## 参考和更多信息

- Android API 指南：“内容提供程序”：http://d.android.com/guide/topics/providers/content-providers.html
- Android API 指南：“内容提供程序测试”：http://d.android.com/tools/testing/contentprovider_testing.html
- 关于 android.provider 包的 Android SDK 参考：http://d.android.com/reference/android/provider/package-summary.html
- 关于 AlarmClock 内容提供程序的 Android SDK 参考：http://d.android.com/reference/android/provider/AlarmClock.html
- 关于 CallLog 内容提供程序的 Android SDK 参考：http://d.android.com/reference/android/provider/CallLog.html
- 关于 Contacts 内容提供程序的 Android SDK 参考：http://d.android.com/reference/android/provider/Contacts.html
- 关于 ContactsContract 内容提供程序的 Android SDK 参考：http://d.android.com/reference/android/provider/ContactsContract.html
- 关于 MediaStore 内容提供程序的 Android SDK 参考：http://d.android.com/reference/android/provider/MediaStore.html
- 关于 Settings 内容提供程序的 Android SDK 参考：http://d.android.com/reference/android/provider/Settings.html
- 关于 SearchRecentSuggestions 内容提供程序的 Android SDK 参考：http://d.android.com/reference/android/provider/SearchRecentSuggestions.html
- 关于 UserDictionary 内容提供程序的 Android SDK 参考：http://d.android.com/reference/android/provider/UserDictionary.html

