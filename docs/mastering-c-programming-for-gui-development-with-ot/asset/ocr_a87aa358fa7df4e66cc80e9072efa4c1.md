```
QML
import QtQuick 2.15

Rectangle {
  width: 200
  height: 100
  color: "blue"

  Text {
    text: "Hello, QML!"
    anchors.centerIn: parent
  }
}
```

In this example, we define a Rectangle element with specific width, height, and color properties. Within the Rectangle , we nest a Text element that displays the text "Hello, QML!". The anchors.centerIn: parent property ensures that the Text element is centered within its parent Rectangle .

# Properties: Shaping Appearance and Behavior