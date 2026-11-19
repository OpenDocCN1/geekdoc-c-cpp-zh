```
[ ... ]
virtual QString fileName() const ;
virtual Preference preference() const ;
virtual QString genre() const;
virtual QString artist() const;
virtual QString albumTitle() const;
virtual QString trackTitle() const;
virtual QString trackNumber() const;
virtual QImage image() const;
virtual QTime trackTime() const;
virtual QString trackTimeString() const;
virtual QString comment() const;
[ ... ]
protected:
bool m_isNull;
QUrl m_Url;
QString m_TrackNumber;
QString m_TrackTitle;
QString m_Comment;
Preference m_Preference;
QString m_Genre;
QString m_Artist;
QTime m_TrackTime;
QString m_AlbumTitle;
QImage m_Image;
};
Q_DECLARE_METATYPE(MetaDataValue);
[ ... ]
```

+   1 Add to QVariant type system.

MetaDataValue objects can come from tags on disk, a database, or the user. Different libraries supply a custom MetaDataLoader class that emits a value of this type in a signal parameter.

# EXAMPLE 16.16 src/libs/metadata/abstractmetadataloader.h

```
[ ... ]
namespace Abstract {
class METADATAEXPORT MetaDataLoader : public QObject {
Q_OBJECT
public:
```