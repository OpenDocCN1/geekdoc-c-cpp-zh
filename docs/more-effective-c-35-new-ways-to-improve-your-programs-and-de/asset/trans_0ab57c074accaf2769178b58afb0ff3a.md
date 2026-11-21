

与参数传递相比 62-67
另见 catch
将具体类转换为抽象类 266-269
true 3
try块 56, 79
类型转换函数 25-31
有效序列 29, 31, 172, 175, 226
类型转换运算符 25, 26-27, 49, 168
与智能指针 175
通过成员模板 175-179
类型转换 66, 220, 226
与异常 66-67
与函数指针 241
与按引用传递 100
与临时对象 99-100
通过重载避免 105-107
隐式 66, 99
抑制 26, 28-29
通过隐式转换运算符 25, 26-27, 49
通过单参数构造函数 27-31
类型错误，在运行时检测 261-262
类型系统，绕过 287
type_info类 120, 121, 261
name成员函数 120, 121, 261
typeid 37, 120, 238
类型，静态与动态 5-6
复制时 63

## U

未定义行为
  使用空指针调用strlen 35
  删除非由new返回的内存 21
  删除对象两次 163, 173
  解引用空指针 10, 167
  解引用超出数组的指针 281
  混合使用new/free或malloc/delete 275
unexpected 72, 74, 76, 77, 78

unexpected异常 70
  处理 75-77
  替换为其他异常 76
  另见 unexpected
Unicode 279
using，用于避免不必要的数据 182
未命名命名空间 246, 247
无名对象 — 另见 临时对象
未使用的参数，抑制有关警告 33, 40
Urbano, Nancy L. — 另见 Clancy
本书的URL 8, 287
引用计数 185
另见 引用计数
有用的抽象 267
推荐的Usenet新闻组 289
用户定义的转换函数 — 另见 类型转换函数
用户定义的类型和重载运算符 106
  与内置类型的一致性 254
using声明 133, 143

## V

valarray类 279, 280
值，作为参数 — 另见 按值传递
vector模板 4, 11, 22, 283
虚基类 118-120, 154
  与默认构造函数 22
  与对象地址 241
虚构造函数 46, 123-127
  与智能指针 163
  定义 126
  示例用法 46, 125
虚拷贝构造函数 126-127
  与智能指针 202
虚析构函数 143, 254-257
  与delete 256
  另见 纯虚析构函数
虚函数
  按需分页 253
  与dynamic_cast 14, 156
  与效率 113-118
  与异常 79
  与混合类型赋值 260, 261
  与按引用传递/捕获 72
  与按值传递/捕获 70
  与RTTI 120, 256
  与智能指针 166
  设计挑战 248
  效率 118
  实现 113–118
  纯 154, 265
  细化返回类型 126, 260
  与catch子句相比 67
  与RTTI相比 231–232
  vtbl索引 117
  "虚"非成员函数 128–129
虚表指针 — 另见 vptrs
虚表 — 另见 vtbls
Vlissides, John 288
void*，dynamic_cast转换至 156
volatile，丢弃 13
vptrs 113, 116, 117, 256
  与效率 116
  有效开销 256
  在多重继承下的优化 120
vtbls 113–116, 117, 121, 256
  与内联虚函数 115
  与RTTI 120
  模拟 235–251
  生成的启发式 115

## W

警告，抑制
  针对未使用的参数 33, 40
what函数 70, 71
宽字符 279
本书的万维网URL 8, 287

## Y

意第绪语，滥用 32

## 示例类、函数和模板索引

### 类和类模板

- **AbstractAnimal** 264
- **AIA** 46
- **Animal** 258, 259, 263, 265
- **Array** 22, 27, 29, 30, 225
- **Array::ArraySize** 30
- **Array::Proxy** 225
- **Array2D** 214, 215, 216
- **Array2D::Array1D** 216
- **Asset** 147, 152, 156, 158
- **Asteroid** 229
- **AudioClip** 50
- **B** 255
- **BalancedBST** 16
- **BookEntry** 51, 54, 55, 56, 57
- **BST** 16
- **CI** 114
- **C2** 114
- **CallBack** 74
- **CantBeInstantiated** 130
- **CatBe** 174
- **CatSingle** 178
- **CD** 174
- **Cassette** 174
- **Chicken** 259, 260, 263, 265
- **CollisionMap** 249
- **CollisionWithUnknownObject** 231
- **ColorPrinter** 136
- **Counted** 142
- **CPFMachine** 136
- **D** 255
- **DataCollection** 94
- **DBPtr** 160, 171
- **DynArray** 96
- **EquipmentPiece** 19, 23
- **FSA** 137
- **GameObject** 229, 230, 233, 235, 242
- **Graphic** 124, 126, 128, 129
- **HeapTracked** 154
- **HeapTracked::MissingAddress** 154
- **Image** 50
- **Kitten** 46
- **LargeObject** 87, 88, 89
- **Lizard** 259, 260, 262, 263, 265
- **LogEntry** 161
- **Matrix90**
- **MusicProduct** 173
- **Name** 25
- **NewsLetter** 124, 125, 127
- **NLComponent** 124, 126, 128, 129
- **NonNegativeUPNumber** 146, 147, 158
- **Phoneme** 50
- **Printer** 130, 132
- **Printer** 130, 133, 135, 138, 140, 141, 143, 144
- **Printer::TooManyObjects** 135, 138, 140
- **PrintingStuff::Printer** 132
- **PrinterJob** 130, 131
- **Puppy** 46
- **Rational** 6, 25, 26, 102, 107, 225
- **RCIPtr** 209
- **CountHolder** 209
- **RCOObject** 194, 204
- **RCptr** 199, 203
- **RCWidget** 210
- **RegisterCollisionFunction** 250
- **Satellite** 251
- **Session** 59, 77
- **SmartPtr** 160, 168, 169, 176, 178, 181
- **SmartPtr<Cassette>** 175
- **SmartPtr<CD>** 175
- **SmartPtrToConst** 181
- **SpaceShip** 229, 230, 233, 235, 236, 238, 239, 240, 243
- **SpaceStation** 229
- **SpecialWidget** 13, 63
- **SpecialWindow** 269
- **String** 85, 183, 186, 187, 188, 189, 190, 193, 197, 198, 201, 204, 218, 219, 224
- **String::CharProxy** 219, 224
- **String::SpecialStringValue** 201
- **String::StringValue** 186, 193, 197, 201, 204
- **TextBlock** 124, 126, 128, 129
- **Tuple** 161, 170
- **TupleAccessors** 172
- **TVStation** 226
- **UnexpectedException** 76
- **UPInt** 32, 105
- **UPNNumber** 146, 147, 148, 157, 158
- **UPNNumber::HeapConstraintViolation** 148
- **Validation_error** 70
- **Widget** 6, 13, 40, 61, 63, 210
- **Window** 269
- **WindowHandle** 49

### 函数和函数模板

### 模板

- AbstractAnimal::AbstractAnimal 264
- ~AbstractAnimal 264
- operator= 264
- AIA::processAdoption 46
- allocateSomeObjects 151
- Animal::operator= 258, 259, 263, 265
- Array::Array 22, 27, 29, 30
  - operator[] 27
- Array::ArraySize::ArraySize 30
  - size 30
- Array<T>::Proxy::operator T 225
  - operator= 225
  - Proxy 225
- Array2D::Array2D 214
  - operator() 215
  - operator[] 216
- Asset::Asset 147
  - ~Asset 147
  - Asset 147, 158
- asteroidShip 245
- asteroidStation 245, 250
- AudioClip::AudioClip 50
- BookEntry::BookEntry 51, 55, 58
  - BookEntry 51, 54, 55, 56, 58
  - cleanup 54, 55
  - initAudioClip 57
  - initImage 57
- C1::C1 114
  - C1 114
  - f1 114
  - f2 114
  - f3 114
  - f4 114
- C2::C2 114
  - C2 114
  - f1 114
  - f5 114
- CallBack::CallBack 74
  - makeCallBack 74
  - callBackFcn1 75
  - callBackFcn2 75

## 示例索引

- CantBeInstantiated::CantBeInstantiated 130
- Cassette::Cassette 174
  - displayTitle 174
  - play 174
- CD::CD 174
  - displayTitle 174
  - play 174
- checkForCollision 229
- Chicken::operator= 259, 260, 263, 265
- CollisionMap::CollisionMap 249
  - addEntry 249
  - lookup 249
  - removeEntry 249
  - theCollisionMap 249
- CollisionWithUnknownObject::CollisionWithUnknownObject 231
- constructWidgetInBuffer 40
- convertUnexpected 76
- countChar 99
- Counted::Counted 142
  - ~Counted 142
  - init 142
  - objectCount 142
- DataCollection::DataCollection
  - avg 94
  - max 94
  - min 94
- DBPtr<>::DBPtr 160, 161
  - operator T* 171
- deleteArray 18
- displayAndPlay 174, 177, 178
- displayInfo 49, 50
- doSomething 69, 71, 72
- drawLine 271, 272, 273
- DynArray::operator[] 97
- editTuple 161, 167
- EquipmentPiece::EquipmentPiece 19
- f 3, 66
- f1 61, 73
- f2 61, 73
- f3 61
- f4 61
- f5 61
- find 281, 282, 283
- findCubicleNumber 95
- freeShared 42
- FSA::FSA 137
  - makeFSA 137
- GameObject::collide 230, 233, 235, 242
- Graphic::Graphic
  - clone 126
  - operator<< 128
  - print 129
- HeapTracked::HeapTracked
  - ~HeapTracked 154, 155
  - isOnHeap 154, 155
  - operator delete 154, 155
  - operator new 154, 155
- Image::Image 50
- initializeCollisionMap 245, 246
- inventoryAssetSet 156
- isSafeToDelete 153
- Kitten::processAdoption 46
- LargeObject::LargeObject 87, 88, 89
  - field1 87, 88, 89, 90
  - field2 87, 88
  - field3 87, 88
  - field4 87, 88
  - field5 87
- Lizard::operator= 259, 260, 261, 262, 263, 264, 265
- LogEntry::LogEntry 161
  - ~LogEntry 161
- lookup 245, 247
- main 111, 251, 274
- makeStringPair 245, 246
- mallocShared 42
- merge 172

