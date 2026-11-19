

int centerY = view.getHeight();
int startRadius = view.getWidth();
int endRadius = 0;
Animator animation = ViewAnimationUtils.createCircularReveal(view,
        centerX, centerY, startRadius, endRadius);
```

```
animation.addListener(new AnimatorListenerAdapter() {
    @Override
    public void onAnimationEnd(Animator animation) {
        super.onAnimationEnd(animation);
        view.setVisibility(View.INVISIBLE);
        Card card = new Card();
        card.setId(getItemId(list_position));
        card.setListPosition(list_position);
        new DeleteCardTask().execute(card);
    }
});
```

```
animation.start();
}
```

```
private class DeleteCardTask extends AsyncTask<Card, Void, Card> {
```

```
@Override
protected Card doInBackground(Card... cards) {
    cardsData.delete(cards[0].getId());
    cardsList.remove(cards[0].getListPosition());
    return cards[0];
}
```

```
@Override
protected void onPostExecute(Card card) {
    super.onPostExecute(card);
    notifyItemRemoved(card.getListPosition());
}
}
```

DeleteCardTask 的 doInBackground() 方法调用 cardsData 对象的 delete() 方法，并传入 Card 的 id。然后 Card 从 cardsList 对象中移除，在 onPostExecute() 方法中，通过调用 notifyItemRemoved() 方法并传入已移除 Card 的列表位置，通知适配器某个项目已被移除。

还有一个最后的方法需要实现——CardsData 类的 delete() 方法。该方法如下：

```
public void delete(long cardId) {
    String whereClause = CardsDBHelper.COLUMN_ID + "=" + cardId;
    Log.d(DEBUG_TAG, "Delete position is " + String.valueOf(cardId));
    db.delete(CardsDBHelper.TABLE_CARDS, whereClause, null);
}
```

CardsData 类的 delete() 方法接受一个 Card 的 id，使用该 id 构造 whereClause，然后在数据库的 cards 表上调用 delete() 方法，传入带有要删除的 Card id 的适当 whereClause。

## 摘要

你现在已拥有一个为应用程序提供永久存储的完整数据库实现。在本章中，你学习了如何创建数据库。你还学习了如何访问数据库以查询、插入、更新和删除其中的项目。此外，你还学习了如何更新 SampleMaterial 应用程序，使 Card 数据存储在数据库中。最后，你学习了如何通过在后台使用 AsyncTask 执行数据库操作，将操作移出主 UI 线程，从而在运行这些阻塞操作时不阻塞 UI。你现在应该已准备好在自己的应用程序中实现简单的 SQLite 数据库。

## 测验问题

- 1. 创建表的 SQLiteDatabase 方法是什么？
- 2. 哪个方法提供对数据库的读写访问？
- 3. 判断正误：AsyncTask 的 async() 方法允许你在后台执行长时间运行的操作，而不在主 UI 线程上。
- 4. 判断正误：AsyncTask 的 onAfterAsync() 方法允许你在 AsyncTask 完成后执行 UI 方法。

## 练习

- 1. 阅读此处的 Android 文档中的“在 SQL 数据库中保存数据”培训：http://d.android.com/training/basics/data-storage/databases.html。
- 2. 阅读此处的“SQLiteDatabase”SDK 参考，了解有关如何利用 SQLite 数据库的更多信息：http://d.android.com/reference/android/database/sqlite/SQLiteDatabase.html。
- 3. 修改 SampleSQLite 应用程序，以支持使用单个数据库操作从数据库中删除所有项目。

## 参考和更多信息

- Android 工具：“sqlite3”：
- http://d.android.com/tools/help/sqlite3.html
- SQLite：
- http://www.sqlite.org/
- SQLite 命令行外壳：
- http://www.sqlite.org/cli.html
- Android API 指南：“内容提供程序”：
- http://d.android.com/guide/topics/providers/content-providers.html
- 关于 android.database.sqlite 包的 Android SDK 参考：
- http://d.android.com/reference/android/database/sqlite/package-summary.html
- 关于 AsyncTask 类的 Android SDK 参考：
- http://d.android.com/reference/android/os/AsyncTask.html
- 关于 ContentValues 类的 Android SDK 参考：
- http://d.android.com/reference/android/content/ContentValues.html
- 关于 SQLiteDatabase 类的 Android SDK 参考：
- http://d.android.com/reference/android/database/sqlite/SQLiteDatabase.html
- 关于 SQLiteOpenHelper 类的 Android SDK 参考：
- http://d.android.com/reference/android/database/sqlite/SQLiteOpenHelper.html
- 关于 Cursor 类的 Android SDK 参考：
- http://d.android.com/reference/android/database/Cursor.html

## 利用内容提供程序

应用程序可以通过内容提供程序接口访问 Android 系统中其他应用程序内的数据，并可以通过成为内容提供程序来向其他应用程序暴露内部应用程序数据。内容提供程序是应用程序访问用户信息的方式，包括设备上的联系人数据、图像、音频和视频等。在本章中，我们将了解 Android 平台上可用的一些内容提供程序以及可以用它们做什么。

> **警告**
> 始终在测试设备上运行内容提供程序代码，而不是在个人设备上。很容易意外擦除设备上的所有联系人数据库或其他类型的数据。请将此视为公平警告，因为本章讨论了如何查询（通常安全）和修改（不太安全）各种类型的设备数据等操作。

### 探索 Android 的内容提供程序

Android 设备预装了许多内置应用程序，其中许多将其数据作为内容提供程序公开。你的应用程序可以从各种来源访问内容提供程序数据。你可以在 android.provider 包中找到随 Android 包含的内容提供程序。表 17.1 列出了该包中的一些有用内容提供程序。现在让我们更详细地了解一些最流行和官方的内容提供程序。

> **提示**
> 本章提供的代码示例使用 CursorLoader 类，通过 loadInBackground() 方法在后台线程上执行光标查询。这可防止你的应用程序在执行光标查询时阻塞 UI 线程。此方法已取代旧的 Activity 类方法 managedQuery()，后者用于执行阻塞 UI 线程的光标查询，并且该方法已被官方弃用。如果你面向早于 Honeycomb 的设备，则需要从 Android Support Package 导入 CursorLoader 类，使用 android.support.v4.content.CursorLoader，而不是从 android.content.CursorLoader 导入该类。

| 提供程序 | 用途 |
|---|---|
| AlarmClock | 在闹钟应用程序中设置闹钟（API 级别 9） |
| CalendarContract | 日历和事件信息（API 级别 14） |
| CallLog | 发送和接收的呼叫 |
| ContactsContract | 电话联系人数据库或电话簿（API 级别 5） |
| DocumentsProvider | 对磁盘或云上的文件的读写访问（API 级别 19） |
| MediaStore | 手机和外部存储上的音频/视觉数据 |
| SearchRecentSuggestions | 适用于应用程序的搜索建议 |
| Settings | 系统范围的设备设置和偏好 |
| Telephony | SMS 和 MMS 电话操作数据（API 级别 19） |
| UserDictionary | 用于预测文本输入的用户定义单词字典（API 级别 3） |
| VoicemailContract | 用户管理来自不同来源的语音邮件内容的单一统一位置（API 级别 14） |

#### 使用 MediaStore 内容提供程序

你可以使用 MediaStore 内容提供程序访问手机和外部存储设备上的媒体。你可以访问的主要媒体类型是音频、图像和视频。你可以通过 android.provider.MediaStore 下的各自内容提供程序类访问这些不同类型的媒体。

大多数 MediaStore 类允许与数据进行完整交互。你可以从设备中检索、添加和删除媒体文件。还有一些辅助类，用于定义最常见的数据列和可请求的数据列。

表 17.2 列出了你可以在 android.provider.MediaStore 下找到的一些常用类。

| 类 | 用途 |
|---|---|
| Audio.Albums | 按专辑管理音频文件 |
| Audio.Artists | 按艺术家管理音频文件 |
| Audio.Genres | 管理属于特定流派的音频文件 |
| Audio.Media | 管理设备上的音频文件 |
| Audio.Playlists | 管理属于特定播放列表的音频文件 |
| Audio.Radio | 管理与广播相关的音频文件（API 级别 21） |
| Files | 列出所有媒体文件（API 级别 11） |
| Images.Media | 管理设备上的图像文件 |
| Images.Thumbnails | 检索图像文件的缩略图 |
| Video.Media | 管理设备上的视频文件 |
| Video.Thumbnails | 检索视频文件的缩略图（API 级别 5） |

