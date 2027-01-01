

## 《PySide6札记》（2027）

原《Qt For Python 札记》，现改名为《PySide6札记》。

2027年所有更新内容转入《易森》，以下内容为存稿、留档，在《易森》更新时复制到《易森》中。

## 50 打开链接（《易森》2705期）

本章参考文档：https://doc.qt.io/qtforpython-6/PySide6/QtGui/QDesktopServices.html

在PySide6中，创建超链接的方法多种多样，不过核心点都是使用HTML中的超链接，但有的控件可以使用Markdown语法：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QLabel,
    QTextBrowser
)

app = QApplication()
window = QWidget()
window.setWindowTitle('易森-PySide6')
window.resize(400, 300)

url='https://doc.qt.io/qtforpython-6/index.html'
label =QLabel(
    window,
    text=f'<a href={url}>超链接</a>',
    openExternalLinks=True
)
browser = QTextBrowser(
    window,
    #text=f'<a href={url}>超链接(HTML)</a>',
    markdown=f'[超链接(Markdown)]({url})',
    openExternalLinks=True
)
browser.move(
    0,30
)

window.show()
app.exec()
```

![2027_50_1](pyside6_pro.assets/2027_50_1.png)

都是《PySide6札记》（原《Qt For Python 札记》）2026版介绍过的控件，具体用法这里不再赘述，示例中可以清晰看到。不过，如果想要实现不点击超链接来打开链接，就要使用类似NiceGUI的`ui.navigate.to`方法才行。

在PySide6中，`QDesktopServices.openUrl`方法（静态方法）可以随时随地打开指定链接：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QPushButton
)
from PySide6.QtGui import QDesktopServices

app = QApplication()
window = QWidget()
window.setWindowTitle('易森-PySide6')
window.resize(400, 300)

url='https://doc.qt.io/qtforpython-6/index.html'
button = QPushButton(
    window,
    text='点击打开超链接'
)
button.clicked.connect(
    lambda :QDesktopServices.openUrl(
        url
    )
)


window.show()
app.exec()
```

![2027_50_2](pyside6_pro.assets/2027_50_2.png)

## 51 查漏补缺——`QWidget`控件（《易森》2708期）

《Qt For Python 札记》中，在一开始介绍基础内容时首先使用了`QWidget`控件，介绍QtWidgets程序的三种主窗口控件时对比过该控件与其他主窗口控件，同时该控件也是大部分控件的基类，很多示例也离不开该控件创建的主窗口。可以说，`QWidget`控件几乎贯穿了《Qt For Python 札记》。

用了这么多次`QWidget`控件，却没有像介绍其他控件一样认真介绍该控件，有点说不过去。不过，这并不是笔者偷懒，而是该控件作为其他控件的基类，一方面支持的参数、方法、控件属性确实多且偏向基础；另一方面就是大部分控件提供了简单直观的参数、方法、控件属性，远比直接使用该控件便捷，没必要刻意制造难度。

但是，魔鬼藏于细节，突破始于基础，有些藏在基础中的用法，有时候反而会成为被忽略的地方，或者是难题突破的关键。

因此，从本章开始，笔者将不定期更新《查漏补缺》系列，从基础入手，探求那些可能被忽略的用法，寻找解决问题的奇淫巧技。

那么，本章要介绍的，自然是前面铺垫许久的`QWidget`控件。

相关文档：https://doc.qt.io/qtforpython-6/PySide6/QtWidgets/QWidget.html

### 51.1 初始化参数

关于初始化参数，官方文档和`QtWidgets.pyi`中的参数提示有两个坑需要复习一下：

- 参数提示中对应控件属性的参数，如果是**只读**属性（没有对应的设置方法），则该参数**不能**在初始化时传入，会报错。
- 除了控件提供的初始化参数提示，其父类控件提供的初始化参数提示也有部分可用。这一部分可以简单理解为，所有控件支持的**可读写**属性，都可以在初始化时通过**关键字**传入。

如果看官方文档（ https://doc.qt.io/qtforpython-6/PySide6/QtWidgets/QWidget.html#properties ）的话，提供的可读写控件属性很多，全介绍难免有些枯燥，而且会导致篇幅较长。因此，笔者实测对应的参数之后，挑选了几个实用的。后面介绍方法、信号、槽时也是一样的原则。

#### 51.1.1 定义窗口的初始大小，用`resize`方法还`size`参数？

前面很多PySide6程序的示例中，都单独调用了`resize`方法来设置窗口的初始大小。其实，该方法就是`size`控件属性的设置方法，因此，该属性可以在初始化时直接传参：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget
)
from PySide6.QtCore import QSize


app = QApplication()
window = QWidget(
    size=QSize(400, 300)
)
window.setWindowTitle('易森-PySide6')


window.show()
app.exec()

```

![2027_51.1.1_1](pyside6_pro.assets/2027_51.1.1_1.png)

效果是一样的，但代码复杂度有一点差异。虽然可以一步到位，但参数仅限`QSize`类型，不像`resize`方法可以传入两个整数或者`QSize`类型：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget
)
from PySide6.QtCore import QSize

app = QApplication()
window = QWidget()
window.setWindowTitle('易森-PySide6')
# window.resize(400, 300)
window.resize(
    QSize(400, 300)
)

window.show()
app.exec()

```

当然，`resize`方法支持的参数灵活，用的时候也灵活，甚至特定场景下只能使用该方法——修改控件属性只能使用该方法。参数与方法不是对立的两面，而是有机的结合，按需选择。因此，笔者为了方便，避免导入`QSize`，选择只用`resize`方法。

#### 51.1.2 决定鼠标样式的`cursor`参数

`cursor`参数（控件属性）决定了鼠标停留在该控件时的样式，传入（设置）`QCursor`对象即可：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget
)
from PySide6.QtGui import QCursor
from PySide6.QtCore import Qt

app = QApplication()
window = QWidget(
    cursor=QCursor(
        Qt.CursorShape.WhatsThisCursor
    )
)
window.setWindowTitle('易森-PySide6')
window.resize(400, 300)

window.show()
app.exec()

```

![2027_51.1.2_1](pyside6_pro.assets/2027_51.1.2_1.png)

`QCursor`对象支持自定义图片，因笔者手头没有合适的素材，为了避免侵权，就不做演示了，具体用法可以参考官网文档（ https://doc.qt.io/qtforpython-6/PySide6/QtGui/QCursor.html ）。

#### 51.1.3 定义窗口的初始位置，用`move`方法还`geometry`参数？

在之前介绍PySide6中，经常使用`move`方法来修改控件的位置。当同样为控件的`QWidget`控件作为主窗口使用时，则该方法可以用来修改窗口的位置：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget
)

app = QApplication()
window = QWidget()
window.setWindowTitle('易森-PySide6')
window.resize(400, 300)
window.move(
    10, 10
)

window.show()
app.exec()

```

那么，有没有一个初始化参数可以实现同样的效果呢？

当然有，那就是`geometry`参数：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget
)
from PySide6.QtCore import QRect

app = QApplication()
window = QWidget(
    geometry=QRect(
        10, 10,
        400, 300
    )
)
window.setWindowTitle('易森-PySide6')

window.show()
app.exec()

```

如示例所示，`geometry`参数同时决定了窗口位置和大小，但这里的窗口位置不含标题栏的高度，这一点与`move`方法不同。

注意，如果窗口位置是`(0,0)`，则操作系统会强制移动窗口来确保标题栏不在屏幕外，将导致`geometry`参数的显示结果违反直觉——标题栏完整显示。

最后简单总结一下，如果想同时初始化窗口位置和大小，使用`geometry`参数可以一步到位。但考虑到该参数会忽略标题栏，如非必要，还是建议使用`move`方法。

#### 51.1.4 设置窗口的图标与标题，也有对应的参数

如同`resize`方法是`size`控件属性的设置方法，前面示例中用来设置窗口标题的`setWindowTitle`方法也是对应控件属性的设置方法，因此，可以在创建窗口时直接指定窗口标题（使用`windowTitle`参数）：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget
)

app = QApplication()
window = QWidget(
    windowTitle='易森-PySide6'
)
window.resize(400, 300)


window.show()
app.exec()

```

窗口图标和窗口标题一样，也可以使用参数（`windowIcon`参数）或者方法（`setWindowIcon`方法）来设置：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget
)
from PySide6.QtGui import QIcon

app = QApplication()
window = QWidget(
    windowIcon=QIcon.fromTheme(
        QIcon.ThemeIcon.Computer
    ),
    windowTitle='易森-PySide6'
)
window.setWindowIcon(
    QIcon.fromTheme(
        QIcon.ThemeIcon.Computer
    )
)
window.resize(400, 300)


window.show()
app.exec()

```

![2027_51.1.4_1](pyside6_pro.assets/2027_51.1.4_1.png)

#### 51.1.5 修改窗口透明度，一个参数（控件属性）搞定

 修改窗口透明度，只要了解一个参数（控件属性）就够了，那就是`windowOpacity`参数。该参数使用与百分比等值的小数表示透明度（0对应0%，0.5对应50%，1对应100%）：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget
)
from PySide6.QtGui import QIcon

app = QApplication()
window = QWidget(
    windowIcon=QIcon.fromTheme(
        QIcon.ThemeIcon.Computer
    ),
    windowTitle='易森-PySide6',
    windowOpacity=0.5
)

window.resize(400, 300)


window.show()
app.exec()

```

![2027_51.1.5_1](pyside6_pro.assets/2027_51.1.5_1.png)

### 51.2 方法（含控件属性）

#### 51.2.1 获取窗口的信息（宽高、位置等）

除了可以在初始化时可作为参数使用的控件属性，还有一些只读的控件属性，可用于获取窗口的信息（宽高、位置等）：

- `pos`方法，获取窗口（含标题栏）的左上角坐标。
- `x`方法，，获取窗口（含标题栏）的左上角X坐标。
- `y`方法，，获取窗口（含标题栏）的左上角Y坐标。
- `width`方法，获取窗口（不含标题栏）的宽度。
- `height`方法，获取窗口（不含标题栏）的高度。
- `isFullScreen`方法，获取窗口是否为全屏状态。
- `isHidden`方法，获取窗口是否为隐藏状态。
- `isMaximized`方法，获取窗口是否为最大化状态。
- `isMinimized`方法，获取窗口是否为最小化状态。

示例如下：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QPushButton,
    QTextEdit
)

app = QApplication()
window = QWidget(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)
edit = QTextEdit(
    window
)
button = QPushButton(
    'get window info',
    window
)
button.move(
    0,
    200
)
button.clicked.connect(
    lambda:edit.setText(
        str(window.pos())
    )
)

window.show()
app.exec()

```

![2027_51.2.1_1](pyside6_pro.assets/2027_51.2.1_1.png)

#### 51.2.2 设置窗口的状态，用`setWindowState`方法

上一节介绍的方法中，有获取窗口最大化、最小化、全屏状态的，那么，如何让窗口进入对应状态呢？

就Windows系统而已，默认窗口提供了最大化、最小化按钮，想要进入全屏状态的话，需要程序实现对应的交互方式才行。不过，不管是点击按钮还是绑定快捷键，都需要了解调用什么方法可以让窗口全屏。问题的答案很简单，那就是用`setWindowState`方法（参数为`Qt.WindowState`枚举类型，具体用法参考 https://doc.qt.io/qtforpython-6/PySide6/QtWidgets/QWidget.html#PySide6.QtWidgets.QWidget.setWindowState ）。用`setWindowState`方法，不仅可以进入全屏状态，还可以进入最大化、最小化状态：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QPushButton
)
from PySide6.QtCore import Qt

app = QApplication()
window = QWidget(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)

for i in [
    Qt.WindowState.WindowNoState,
    Qt.WindowState.WindowMinimized,
    Qt.WindowState.WindowMaximized,
    Qt.WindowState.WindowFullScreen,
    Qt.WindowState.WindowActive    
]:
    button = QPushButton(
        str(i),
        window
    )
    button.clicked.connect(
        lambda e,i=i:window.setWindowState(
            i
        )
    )
    button.move(
        0,
        30*len(bin(i.value*2)[3:])
    )

window.show()
app.exec()

```

![2027_51.2.2_1](pyside6_pro.assets/2027_51.2.2_1.png)

上面的示例中，点击不同的按钮可以让窗口进入不同的状态，结合上一节提供的方法，就可以实现一个切换全屏状态的功能：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QPushButton
)
from PySide6.QtCore import Qt

app = QApplication()
window = QWidget(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)

button = QPushButton(
    'Toggle FullScreen',
    window
)
button.clicked.connect(
    lambda:window.setWindowState(
        Qt.WindowState.WindowNoState if window.isFullScreen() else Qt.WindowState.WindowFullScreen
    )
)


window.show()
app.exec()

```

![2027_51.2.2_2](pyside6_pro.assets/2027_51.2.2_2.png)

#### 51.2.3 移动窗口位置，用`move`方法或`setGeometry`方法

前面说过，初始化窗口位置和大小，使用`geometry`参数可以一步到位；使用`move`方法，也可以初始化窗口位置。

对于移动窗口位置，`geometry`参数（控件属性）和`move`方法都可以实现。不过，对于`geometry`参数（控件属性）而言，因为需要同时指定窗口宽度和高度，因此需要结合原窗口的信息使用，才能避免窗口大小发生变化：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget
)
from PySide6.QtCore import QRect

app = QApplication()
window = QWidget(
    geometry=QRect(
        10, 10,
        400, 300
    )
)
window.setWindowTitle('易森-PySide6')
window .setGeometry(
    100,
    100,
    window.width(),
    window.height()
)

window.show()
app.exec()

```

### 51.3 槽

#### 51.3.1 不同的“show”方法，显示不同状态的窗口

对于设置窗口的状态，有的读者可能觉得前面的方法有点麻烦，尤其是给按钮的信号做绑定时，需要写lambda表达式。好在`QWidget`控件提供了一些槽，可以很方便地绑定信号：

- `show`方法，显示窗口。
- `showFullScreen`方法，以全屏状态显示窗口。
- `showMaximized`方法，以最大化状态显示窗口。
- `showMinimized`方法，以最小化状态显示窗口。
- `showNormal`方法，以正常状态（非全屏、非最大化、非最小化）显示窗口。

示例如下：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QPushButton
)

app = QApplication()
window = QWidget()

window.setWindowTitle('易森-PySide6')
window.resize(400, 300)

button = QPushButton(
    '退出全屏',
    window
)
button.clicked.connect(
    window.showNormal
)

# 全屏显示
window.showFullScreen()
app.exec()

```

注意，除了`show`方法外，其余几种以特定状态显示窗口的方法均为互斥方法，即对应的状态不能同时存在。

## 52 查漏补缺——PySide6的信号和槽（《易森》2709期）

### 52.1 `connect`方法——使用签名代替信号和槽

相关文档：https://doc.qt.io/qtforpython-6/PySide6/QtCore/QObject.html#PySide6.QtCore.QObject.connect

点击按钮，窗口关闭，实现这个功能，只需用到按钮的`clicked`信号，将其连接到窗口的关闭方法（`close`方法）即可，代码很简单：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QPushButton
)

app = QApplication()
window = QWidget(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)
button = QPushButton('close window', window)

button.clicked.connect(window.close)

window.show()
app.exec()

```

除了这种简单的连接方法，PySide6还提供了一种基于签名字符串的连接方法。使用`SIGNAL`方法转换签名为信号字符串，使用`SLOT`方法转换签名为槽字符串，然后调用`QObject`类的`connect`方法（有静态方法也有实例方法），将两者连接（这里使用的是实例方法）：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QPushButton
)
from PySide6.QtCore import SIGNAL, SLOT

app = QApplication()
window = QWidget(
	windowTitle='易森-PySide6',
)
window.resize(400,300)
button = QPushButton('close window',window)

button.connect(
    SIGNAL('clicked()'),
    window,
    SLOT('close()')
)

window.show()
app.exec()

```

对于信号、槽而言，其签名格式如下：

```python
'{信号名或槽名}( {参数类型1}, ..., {参数类型n} )'
```

签名中不需要包含参数的具体值，Qt的信号系统会自动处理，只需在签名中明确参数类型即可。

`QObject`类的`connect`方法有多种参数情况，上面示例中使用了实例方法，因此，可以省略信号的发送者，默认为调用该方法的对象，参数中只是明确了信号的接收者（槽的提供者）。如果是静态方法，则要在参数中表明信号的发送者：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QPushButton
)
from PySide6.QtCore import QObject, SIGNAL, SLOT

app = QApplication()
window = QWidget(
	windowTitle='易森-PySide6',
)
window.resize(400,300)
button = QPushButton('close window',window)

QObject.connect(
    button,
    SIGNAL('clicked()'),
    window,
    SLOT('close()')
)

window.show()
app.exec()

```

### 52.2 信号屏蔽器

信号屏蔽器（`QSignalBlocker`类）在进入其上下文是可以屏蔽特定对象的所有信号，常用于避免重复发送信号、执行耗时操作时临时屏蔽特定对象的所有信号。

这么干说，想必读者不一定能理解信号屏蔽器的作用和用法，直接给出示例，也不够直观。那么，笔者就用一个循序渐进的代码修改过程，演示一下信号屏蔽器的用法和优点。

先假设一个场景：为一个按钮实现功能，要求点击按钮后2秒再响应，在终端输出当前时间。

基于这样的需求，需要用到定时器，完整代码如下：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QPushButton
)
from PySide6.QtCore import QTimer
from datetime import datetime

app = QApplication()
window = QWidget(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)
button = QPushButton('show time', window)

def show_time():
    QTimer.singleShot(
        2000,
        lambda:print(
            datetime.now()
        )
    )


button.clicked.connect(show_time)

window.show()
app.exec()

```

![2027_52.2_1](pyside6_pro.assets/2027_52.2_1.png)

点击按钮，确实会在2秒之后，终端才打印时间，但是，存在一个问题：如果多次重复点击，这些操作也都会在2秒之后按顺序依次响应。

这是正常的，如果没有特殊需要的话，这个功能可以正常交付了，但是，笔者要为这个功能提出新的需求：点击按钮之后2秒内，不允许重复点击按钮，或者即使重复点击也不能重复响应，除非上一次操作执行完毕。

按照一般思路，不允许重复点击，那就把按钮禁用就好，等执行完操作再启用。于是，便有了通过禁用按钮来避免重复点击的**失败版**代码：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QPushButton
)
from PySide6.QtCore import QTimer
from datetime import datetime

app = QApplication()
window = QWidget(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)
button = QPushButton('show time', window)

def show_time():
    button.setEnabled(False)
    QTimer.singleShot(2000,lambda:print(datetime.now()))
    button.setEnabled(True)


button.clicked.connect(show_time)

window.show()
app.exec()

```

读者先不要急着看后面的代码，先回头看一下这个失败版的失败原因。

首先，按照思路添加了按钮禁用、启用的代码，但定时器计时的时候并不会阻塞操作，后面的代码在创建完定时器之后立刻执行了。因此，如果运行失败版的代码，按钮最多闪一下禁用状态，实际操作时和之前的示例没什么区别。

既然定时器计时的时候并不会阻塞操作，那么，如果改为异步，使用异步等待或者添加额外的异步等待能否实现阻塞的效果？

当然可以，但需要注意的是，Qt内部有很多机制，不建议使用其他框架的异步等待，会导致代码变得复杂甚至难以解决的问题。

笔者这里创建了新的Qt事件循环，并将定时器的动作设定为结束该事件循环，然后执行事件循环的`exec`方法，来实现计时阻塞的效果。因此，就有了通过禁用按钮来避免重复点击的**成功版**代码：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QPushButton
)
from PySide6.QtCore import QTimer, QEventLoop
from datetime import datetime

app = QApplication()
window = QWidget(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)
button = QPushButton('show time', window)

def show_time():
    button.setEnabled(False)
    loop = QEventLoop(window)         
    QTimer.singleShot(2000,loop.quit)
    loop.exec()
    print(datetime.now())
    button.setEnabled(True)


button.clicked.connect(show_time)

window.show()
app.exec()

```

上面的代码可以简单理解为将定时器变成纯计时的工具，创建新的事件循环并进入阻塞状态，而计时器最终执行的操作就是退出事件循环，进而变相实现计时期间阻塞其他代码。

虽然结果差强人意，但实现总比无法实现强。不过，聪明读者已经发现了问题，本章要介绍信号屏蔽器，到现在都还没用到，代码已经实现目标了。

没错，代码是符合要求了，但不算完美，如果想要即使重复点击也不能重复响应，那就不能禁用按钮，该怎么办？

还是上面的代码，首先去掉禁用、启用按钮的部分，然后导入信号屏蔽器（`from PySide6.QtCore import QSignalBlocker`），创建针对按钮的信号屏蔽器，关键代码如下：

```python
# 省略其他代码
from PySide6.QtCore import QSignalBlocker

QSignalBlocker(button)
```

先用`with`关键字进入信号屏蔽器的上下文，然后把上面计时、阻塞的代码全部塞到上下文中：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QPushButton
)
from PySide6.QtCore import QTimer, QSignalBlocker, QEventLoop
from datetime import datetime

app = QApplication()
window = QWidget(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)
button = QPushButton('show time', window)

def show_time():
    with QSignalBlocker(button):
        loop = QEventLoop(window)         
        QTimer.singleShot(2000,loop.quit)
        loop.exec()
        print(datetime.now())

button.clicked.connect(show_time)

window.show()
app.exec()

```

这样一来，即使按钮不禁用，重复点击也不会重复响应，除非上一次操作执行完毕。

信号屏蔽器的用法很简单，支持的其他方法可以参考官网文档（ https://doc.qt.io/qtforpython-6/PySide6/QtCore/QSignalBlocker.html#PySide6.QtCore.QSignalBlocker ），考虑到相关示例会比较复杂，这里不做展开，等后续用到时再单独讲解。

## 53 查漏补缺——PySide6的事件（《易森》2710期）

### 53.1 重写是最简单的用法

事件的用法之前介绍过，同时也是最简单的用法，那就重写对应事件的响应函数（示例改编自《易森》2704期第2节）：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QMenu
)

app = QApplication()
window = QWidget(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)

menu = QMenu(
    window
)
menu.addAction(
    'test'
)

window.contextMenuEvent = lambda e:menu.exec(
    e.globalPos()
)


window.show()
app.exec()
```

![2027_53.1_1](pyside6_pro.assets/2027_53.1_1.png)

该示例是直接给对应属性重新赋值，但实际更推荐规整的“继承-重写”结构，即先继承，然后在类内重写事件的响应函数：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QMenu
)
from PySide6.QtGui import QContextMenuEvent


class MyWindow(QWidget):
    def contextMenuEvent(self, event: QContextMenuEvent):
        menu = QMenu(
            self
        )
        menu.addAction(
            'test'
        )
        menu.exec(
            event.globalPos()
        )
        return super().contextMenuEvent(event)


app = QApplication()
window = MyWindow(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)

window.show()
app.exec()

```

### 53.2 过滤器虽然复杂但更强大

#### 53.2.1 过滤器的基本用法

重写虽然简单，但有个致命缺点，也就是之前介绍信号与事件时说过的，重写只支持一个响应函数，没法像信号一样有多个响应函数。

但是，如果不重写，改用事件过滤器为事件创建响应函数，就可以摆脱这个限制，让单个事件拥有多个响应函数。

使用事件过滤器很简单，只要调用事件所属控件的`installEventFilter`方法，给该方法传入写好的事件过滤器，即可将事件过滤器安装到对应控件上。

同一控件支持安装多个事件过滤器，生效顺序遵循堆栈原则，即后安装的先生效，此外，事件过滤器内还可以拦截对应事件，阻止其他事件响应函数执行。

合法的事件过滤器需要具备以下条件：

- 必须继承自`QObject`类。
- 必须实现`eventFilter`方法。该方法额外接收两个位置参数，分别表示安装事件过滤器的控件、表示事件本身的事件对象。该方法返回布尔值，表示该事件是否被拦截。

基于上面的原则，第1节的示例可以这样写：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QMenu
)
from PySide6.QtCore import QObject, QEvent

class MyEventFilter(QObject):
    def eventFilter(self, obj, event):
        if event.type() == QEvent.Type.ContextMenu:
            menu = QMenu(
                obj
                #self.parent()
            )
            menu.addAction(
                'test'
            )
            menu.exec(
                event.globalPos()
            )
            return False
        return False


app = QApplication()
window = QWidget(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)
window.installEventFilter(MyEventFilter(window))


window.show()
app.exec()

```

为了方便区分，注册多个事件过滤器的示例，则额外写了一个新的事件过滤器（注意菜单内容）：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QMenu
)
from PySide6.QtCore import QObject, QEvent

class MyEventFilter(QObject):
    def eventFilter(self, obj, event):
        if event.type() == QEvent.Type.ContextMenu:
            menu = QMenu(
                obj
                #self.parent()
            )
            menu.addAction(
                'test 1'
            )
            menu.exec(
                event.globalPos()
            )
            return False
        return False


class MyEventFilter2(QObject):
    def eventFilter(self, obj, event):
        if event.type() == QEvent.Type.ContextMenu:
            menu = QMenu(
                obj
                #self.parent()
            )
            menu.addAction(
                'test 2'
            )
            menu.exec(
                event.globalPos()
            )
            return False
        return False

app = QApplication()
window = QWidget(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)
# 遵循堆栈的后入先出原则，后注册的先生效
window.installEventFilter(MyEventFilter(window))
window.installEventFilter(MyEventFilter2(window))


window.show()
app.exec()

```

如果将第二个事件过滤器中事件响应函数（分支）的返回值改为`True`，则事件会被拦截，第一个事件过滤器中的相同事件的响应函数不会执行：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QMenu
)
from PySide6.QtCore import QObject, QEvent

class MyEventFilter(QObject):
    def eventFilter(self, obj, event):
        if event.type() == QEvent.Type.ContextMenu:
            menu = QMenu(
                obj
                #self.parent()
            )
            menu.addAction(
                'test 1'
            )
            menu.exec(
                event.globalPos()
            )
            return False
        return False


class MyEventFilter2(QObject):
    def eventFilter(self, obj, event):
        if event.type() == QEvent.Type.ContextMenu:
            menu = QMenu(
                obj
                #self.parent()
            )
            menu.addAction(
                'test 2'
            )
            menu.exec(
                event.globalPos()
            )
            return True
        return False

app = QApplication()
window = QWidget(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)
# 遵循堆栈的后入先出原则，后注册的先生效
window.installEventFilter(MyEventFilter(window))
window.installEventFilter(MyEventFilter2(window))


window.show()
app.exec()

```

#### 53.2.2 过滤器的拦截与冒泡的拦截不一样

上一节介绍了事件过滤器的拦截，其基于生效顺序的拦截过程，有点像事件冒泡中的拦截。

什么是事件冒泡？

当不同控件之间存在父子关系时，子控件触发并响应事件之后，如果选择忽略该事件，则会把事件传递给父控件，由父控件继续响应。因为这个过程就像水底的气泡一直上浮，因此该过程也被成为事件冒泡。

事件冒泡中的拦截是通过调用`accept`方法实现的，调用该方法之后，父控件的响应函数就不会执行。

注意，即使不调用`accept`方法，默认也会拦截冒泡。另外，事件冒泡中的拦截不会影响到事件过滤器中的响应函数。

关于事件冒泡，可以试一试下面的示例：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QMenu
)
from PySide6.QtGui import QContextMenuEvent


class MyWindow(QWidget):
    def contextMenuEvent(self, event: QContextMenuEvent):
        menu = QMenu(
            self
        )
        menu.addAction(
            'test'
        )
        menu.exec(
            event.globalPos()
        )
        # 接收则表示不需要父控件处理（即拦截），默认为接受
        event.accept()
        # 忽略则表示需要父控件处理
        # event.ignore()
        # 注意，接受之后不能调用父类的同名方法，因为QWidget类的同名方法会调用忽略方法
        # return super().contextMenuEvent(event)


app = QApplication()

# 父窗口
parentWindow = QWidget()
parentWindow.resize(400, 300)
parentWindow.contextMenuEvent = print

window = MyWindow(
    parent=parentWindow,
    windowTitle='易森-PySide6',
)
window.resize(400, 300)


parentWindow.show()
app.exec()

```

读者可以尝试修改示例代码，看看不拦截冒泡的话，终端会显示什么？

事件过滤器与事件冒泡都有拦截的功能，如果同时使用，情况会变得复杂一些。为了方便学习，这里先了解一下用于测试的模板代码，后续的对比测试将基于下面的代码做微调：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QMenu
)
from PySide6.QtCore import QObject, QEvent
from PySide6.QtGui import QContextMenuEvent


class MyWindow(QWidget):
    def contextMenuEvent(self, event: QContextMenuEvent):
        menu = QMenu(
            self
        )
        menu.addAction(
            'test 0'
        )
        menu.exec(
            event.globalPos()
        )
        # 忽略则表示需要父控件处理
        event.ignore()


class MyEventFilter(QObject):
    def eventFilter(self, obj, event):
        if event.type() == QEvent.Type.ContextMenu:
            menu = QMenu(
                obj
                #self.parent()
            )
            menu.addAction(
                'test 1'
            )
            menu.exec(
                event.globalPos()
            )
            return False
        return False


class MyEventFilter2(QObject):
    def eventFilter(self, obj, event):
        if event.type() == QEvent.Type.ContextMenu:
            menu = QMenu(
                obj
                #self.parent()
            )
            menu.addAction(
                'test 2'
            )
            menu.exec(
                event.globalPos()
            )
            return False
        return False

app = QApplication()
# 父窗口
parentWindow = QWidget()
parentWindow.resize(400, 300)
parentWindow.contextMenuEvent = print

window = MyWindow(
    parent=parentWindow,
    windowTitle='易森-PySide6',
)
window.resize(400, 300)
# 遵循堆栈的后入先出原则，后注册的先生效
window.installEventFilter(MyEventFilter(window))
window.installEventFilter(MyEventFilter2(window))


parentWindow.show()
app.exec()

```

![2027_53.2.2_1](pyside6_pro.assets/2027_53.2.2_1.gif)

模板代码结合了前面示例中的所有响应函数：在重写的响应函数中，右键菜单显示`'test 0'`；两个过滤器的响应函数中，右键菜单分别显示`'test 1'`、`'test 2'`，后者优先显示；最后，父控件的响应函数会在事件冒泡之后，在终端打印内容。

记住上面的执行顺序，接下来，代码将一步步变动，逐渐挖掘出拦截的秘密。

如果只在第二个事件过滤器中拦截（返回`True`），则除了第二个事件过滤器中的响应函数外，其余所有响应函数都不执行：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QMenu
)
from PySide6.QtCore import QObject, QEvent
from PySide6.QtGui import QContextMenuEvent


class MyWindow(QWidget):
    def contextMenuEvent(self, event: QContextMenuEvent):
        menu = QMenu(
            self
        )
        menu.addAction(
            'test 0'
        )
        menu.exec(
            event.globalPos()
        )
        # 忽略则表示需要父控件处理
        event.ignore()


class MyEventFilter(QObject):
    def eventFilter(self, obj, event):
        if event.type() == QEvent.Type.ContextMenu:
            menu = QMenu(
                obj
                #self.parent()
            )
            menu.addAction(
                'test 1'
            )
            menu.exec(
                event.globalPos()
            )
            return False
        return False


class MyEventFilter2(QObject):
    def eventFilter(self, obj, event):
        if event.type() == QEvent.Type.ContextMenu:
            menu = QMenu(
                obj
                #self.parent()
            )
            menu.addAction(
                'test 2'
            )
            menu.exec(
                event.globalPos()
            )
            # 这里开始拦截
            return True
        return False

app = QApplication()
# 父窗口
parentWindow = QWidget()
parentWindow.resize(400, 300)
parentWindow.contextMenuEvent = print

window = MyWindow(
    parent=parentWindow,
    windowTitle='易森-PySide6',
)
window.resize(400, 300)
# 遵循堆栈的后入先出原则，后注册的先生效
window.installEventFilter(MyEventFilter(window))
window.installEventFilter(MyEventFilter2(window))


parentWindow.show()
app.exec()

```

![2027_53.2.2_2](pyside6_pro.assets/2027_53.2.2_2.gif)

如果只在第二个事件过滤器中拦截冒泡（调用`accept`方法），则只能影响父控件：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QMenu
)
from PySide6.QtCore import QObject, QEvent
from PySide6.QtGui import QContextMenuEvent


class MyWindow(QWidget):

    def contextMenuEvent(self, event: QContextMenuEvent):
        menu = QMenu(
            self
        )
        menu.addAction(
            'test 0'
        )
        menu.exec(
            event.globalPos()
        )


class MyEventFilter(QObject):
    def eventFilter(self, obj, event):
        if event.type() == QEvent.Type.ContextMenu:
            menu = QMenu(
                obj
                #self.parent()
            )
            menu.addAction(
                'test 1'
            )
            menu.exec(
                event.globalPos()
            )
            return False
        return False


class MyEventFilter2(QObject):
    def eventFilter(self, obj, event):
        if event.type() == QEvent.Type.ContextMenu:
            menu = QMenu(
                obj
                #self.parent()
            )
            menu.addAction(
                'test 2'
            )
            menu.exec(
                event.globalPos()
            )
            # 这里拦截
            event.accept()
            return False
        return False

app = QApplication()
# 父窗口
parentWindow = QWidget()
parentWindow.resize(400, 300)
parentWindow.contextMenuEvent = print

window = MyWindow(
    parent=parentWindow,
    windowTitle='易森-PySide6',
)
window.resize(400, 300)
# 遵循堆栈的后入先出原则，后注册的先生效
window.installEventFilter(MyEventFilter(window))
window.installEventFilter(MyEventFilter2(window))


parentWindow.show()
app.exec()

```

![2027_53.2.2_3](pyside6_pro.assets/2027_53.2.2_3.gif)

虽然事件过滤器和冒泡机制都有拦截，但互相不会影响，因此可以用事件过滤器的拦截功能拦截该控件后续的响应函数，同时调用`ignore`方法豁免父控件的响应函数：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QMenu
)
from PySide6.QtCore import QObject, QEvent
from PySide6.QtGui import QContextMenuEvent


class MyWindow(QWidget):
    def contextMenuEvent(self, event: QContextMenuEvent):
        menu = QMenu(
            self
        )
        menu.addAction(
            'test 0'
        )
        menu.exec(
            event.globalPos()
        )


class MyEventFilter(QObject):
    def eventFilter(self, obj, event):
        if event.type() == QEvent.Type.ContextMenu:
            menu = QMenu(
                obj
                #self.parent()
            )
            menu.addAction(
                'test 1'
            )
            menu.exec(
                event.globalPos()
            )
            return False
        return False


class MyEventFilter2(QObject):
    def eventFilter(self, obj, event):
        if event.type() == QEvent.Type.ContextMenu:
            menu = QMenu(
                obj
                #self.parent()
            )
            menu.addAction(
                'test 2'
            )
            menu.exec(
                event.globalPos()
            )
            # 仅拦截该控件，不影响父控件
            event.ignore()
            return True
        return False

app = QApplication()
# 父窗口
parentWindow = QWidget()
parentWindow.resize(400, 300)
parentWindow.contextMenuEvent = print

window = MyWindow(
    parent=parentWindow,
    windowTitle='易森-PySide6',
)
window.resize(400, 300)
# 遵循堆栈的后入先出原则，后注册的先生效
window.installEventFilter(MyEventFilter(window))
window.installEventFilter(MyEventFilter2(window))


parentWindow.show()
app.exec()

```

![2027_53.2.2_4](pyside6_pro.assets/2027_53.2.2_4.gif)

经过上面的对比实验，可以得到如下表格中的结论：

|          | 事件过滤器中的拦截                             | 事件冒泡中的拦截                         |
| -------- | ---------------------------------------------- | ---------------------------------------- |
| 关键代码 | 返回`True`                                     | 调用`accept`方法                         |
| 作用范围 | 该控件及父控件中后续生效的响应函数             | 仅限父控件中的响应函数                   |
| 注意事项 | 可以拦截的同时放行冒泡，<br />二者不会互相影响 | 默认拦截，<br />通常使用`ignore`方法放行 |

### 53.3 手动触发事件：`sendEvent`方法是静态的同步方法，`postEvent`方法是静态的异步方法

之前介绍过事件的触发方法：

- 对应事件的响应函数。
- 控件的`event`方法。
- 程序类实例的`sendEvent`方法、`postEvent`方法。

这里需要**更正**一下，其实`sendEvent`方法、`postEvent`方法是`QCoreApplication`类的静态方法，前者为同步方法（阻塞当前线程，谨慎使用），后者为异步方法（不阻塞当前线程，推荐使用）。

因此，可以直接通过`QApplication`类来调用：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QPushButton,
    QMenu
)
from PySide6.QtGui import QContextMenuEvent
from PySide6.QtCore import QPoint


class MyWindow(QWidget):
    def contextMenuEvent(self, event: QContextMenuEvent):
        menu = QMenu(
            self
        )
        menu.addAction(
            'test'
        )
        menu.exec(
            event.globalPos()
        )
        return super().contextMenuEvent(event)


app = QApplication()
window = MyWindow(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)

button = QPushButton(
    'Event',
    window
)

button.clicked.connect(
    lambda: QApplication.postEvent(
        window,
        QContextMenuEvent(
            QContextMenuEvent.Reason.Other,
            button.mapToGlobal(
                QPoint(
                    0,
                    button.height()
                )
            ),
            button.mapToGlobal(
                QPoint(
                    0,
                    button.height()
                )
            )
        )
    )
)

window.show()
app.exec()

```

![2027_53.2.3_1](pyside6_pro.assets/2027_53.2.3_1.png)

话说回来，之前已经介绍过`sendEvent`方法、`postEvent`方法，难道本章只是介绍一下这两个方法是静态方法，通过类名也能直接调用？

非也，本章说了`postEvent`方法是异步方法，上面的示例中也能多次重复使用，那就与之前介绍的结论相悖（示例来自《Qt For Python 札记》2025版第6章第2节）：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QPushButton
)
from PySide6.QtCore import QEvent,Qt
from PySide6.QtGui import QMouseEvent

app = QApplication()
window = QWidget()
window.setWindowTitle('信号与事件')
window.resize(400,300)
button = QPushButton('click',window)
window.show()
button.mousePressEvent = lambda e:print('mouse is pressed')

window2 = QWidget()
window2.setWindowTitle('信号与事件-控制窗口')
window2.resize(400,300)
button2 = QPushButton('模拟事件',window2)

# 获取按钮中心位置的局部坐标，并映射为全局坐标
center = button.rect().center()
globalPos = button.mapToGlobal(center)
# 构建准确的鼠标按键事件
# 参考自 https://doc.qt.io/qtforpython-6/PySide6/QtGui/QMouseEvent.html#PySide6.QtGui.QMouseEvent.__init__
press_event = QMouseEvent(
    QEvent.Type.MouseButtonPress,
    center,
    globalPos,
    # 按下的鼠标按键
    Qt.MouseButton.LeftButton,
    # 无组合使用的鼠标按键
    Qt.MouseButton.NoButton,
    # 无组合使用的键盘按键
    Qt.KeyboardModifier.NoModifier
)
# 使用sendEvent方法发送事件给指定对象
# 也可以使用postEvent方法发送，postEvent方法是用后即销毁构建的事件，不能重复发送
button2.clicked.connect(lambda :app.sendEvent(button,press_event))
window2.show()

app.exec()
```

这里需要厘清其中原因：对于异步的`postEvent`方法，其`event`参数会在调用后销毁。因此，重复调用会报错是因为使用了全局对象，如果每次调用时构建一个对象，则不会有问题：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QPushButton
)
from PySide6.QtCore import QEvent, Qt
from PySide6.QtGui import QMouseEvent

app = QApplication()
window = QWidget()
window.setWindowTitle('信号与事件')
window.resize(400, 300)
button = QPushButton('click', window)
window.show()
button.mousePressEvent = lambda e: print('mouse is pressed')

window2 = QWidget()
window2.setWindowTitle('信号与事件-控制窗口')
window2.resize(400, 300)
button2 = QPushButton('模拟事件', window2)

# 获取按钮中心位置的局部坐标，并映射为全局坐标
center = button.rect().center()
globalPos = button.mapToGlobal(center)

button2.clicked.connect(
    lambda: app.postEvent(
        button,
        QMouseEvent(
            QEvent.Type.MouseButtonPress,
            center,
            globalPos,
            # 按下的鼠标按键
            Qt.MouseButton.LeftButton,
            # 无组合使用的鼠标按键
            Qt.MouseButton.NoButton,
            # 无组合使用的键盘按键
            Qt.KeyboardModifier.NoModifier
        )
    )
)

window2.show()
app.exec()

```

## 54 字符串的另一种表达方式——字节数组（`QByteArray`类）

### 54.1 字符串`str`、字节串`bytes`、字节数组`bytearray`

相关文档： https://docs.python.org/zh-cn/3/reference/datamodel.html#objects-values-and-types

Python的字符串操作相比于其他语言简单不少，也是很多读者入门编程时选择Python的原因。不过，看似简单的字符串，在某些情况下使用时并不简单。

#### 54.1.1 字符的存储

在正式介绍之前，请允许笔者带着各位复习一下字符的存储。如果有相关基础，可以直接跳到下一节。

众所周知，计算机存储的数据是二进制，即0和1。每八位二进制数组成一个字节，可以表示一个十六进制的数字。因此，每个字节的数据实际上是十六进制数。字节则是计算机最基本的存储单位，很多数据在实际使用时也是以字节作为最小的处理单位。

对于Python的字符串而言，其在实际存储的时候，并不是将原始内容直接存在设备里，毕竟前面说了，字节才是最小单位。因此，字符串实际上要先拆分为字符，每个字符再进行编码，得到一个或多个字节的十六进制数据，才能最终存储为二进制数据。

说了这么多抽象的概念也不太好记，那接下来就用Python代码，一步一步感受字符串变成十六进制数据的过程。

首先，准备一个字符串：

```python
s = 'hello'
```

将每个字符拆出来，用`ord`方法将其转换，会得到一个对应的十进制数：

```python
for i in s:
    print(ord(i))
```

结果如下：

```python
104
101
108
108
111
```

很容易发现，每个字母对应一个数字，如果字母相同，数字也相同。数字就是字母的另一种表达方式，这种一一对应、将字符转换为数字的转换过程就叫编码。

这里输出的是十进制数字，最终存储的是等值的十六进制数，不过后续代码中输出的结果均为十进制，这里暂不做转换，以免混乱。

字符能变成数字，那对应的数字也可以通过`chr`方法变成字符：

```python
print(chr(104))
# 结果为：h
```

上面的代码可以依次得到单个字符对应的字节数据，有没有办法一步到位，将字符串完整转换？

当然有。

前面所字符变成数字的过程叫编码，而这个方法就叫编码方法——`encode`方法：

```python
print(s.encode())
# 结果为：b'hello'
```

这时就有读者好奇，明明是将字符串变成对应的数字，怎么输出结果还是字符串？

其实这个前面加了`b`的字符串，并不是字符串，而叫字节串，每个元素不是字符，而是对应的数字：

```python
print(s.encode()[0])
# 结果为：104
```

使用`type`方法检查编码前后的类型，结果确实不同：

```python
print(type(s))
# 结果为：<class 'str'>
print(type(s.encode()))
# 结果为：<class 'bytes'>
```

`encode`方法类似`ord`方法，将字符串变成数字；同样的，也有类似`chr`方法将数字变成字符串的“还原”方法，即解码方法——`decode`方法：

```python
print(b'hello'.decode())
# 结果为：hello
```

#### 54.1.2 字符串`str`和字节串`bytes`

了解了字符串`str`和字节串`bytes`之后，也知道了编码和解码，对于日常使用Python且无需过分关注计算机底层原理的各位，那些似乎只是上课时让人犯困的枯燥知识，以后再也不会遇到。

但是，存在即合理，前面铺垫了那么多，这一节就要说一说字节串的应用场景了。

一般日常使用字符串，不需要用字节串，除非涉及到底层数据的操作，比如：

- 字符串存入文件，实际上是存入编码之后的数据。
- 网络传输数据，需要将字符串编码之后变成二进制再传输，接收方需要解码还原出字符串。
- 字符串加密、解密、计算哈希，也需要将字符串编码、解码。

别的操作都有点复杂，接下来就以计算哈希的一种——MD5为例，看看一个字符串，如何得到其MD5值。

还是上一节的字符串为原始内容：

```python
s = 'hello'
```

计算MD5值的话，需要导入对应的库、方法：

```python
from hashlib import md5
```

`md5`方法可以计算指定数据的MD5值，但是，直接给其传入字符串的话，会得到报错：

```python
print(md5(s))
# 部分结果为：TypeError: Strings must be encoded before hashing
```

其报错的含义就是，字符串要先编码再哈希。

显而易见，直接使用字符串不行，要用其编码之后的字节串才行：

```python
print(md5(s.encode()))
```

不过，这样得到的只是哈希对象，想要直接获取到MD5结果，代码应当为：

```python
print(md5(s.encode()).hexdigest())
# 结果为：5d41402abc4b2a76b9719d911017c592
```

#### 54.1.3 字节数组`bytearray`

字节串本质上是字符编码后的数字组成的串，因此其特性和字符串一样：可以切片、索引，不可修改。

比如，同样的操作，字符串和字节串都能执行：

```python
print(s[0:2])
# 结果为：he
print(s.encode()[0:2])
# 结果为：b'he'
print(s[0])
# 结果为：h
print(s.encode()[0])
# 结果为：104
```

这个时候，可能有读者好奇，字节串在索引时输出的是数字，分明是个数组啊，为什么要叫字节串？不叫字节数组？

这就不得不说一下其与数组的区别。

先构建字节串，以及与字节串相同的数组：

```python
b = b'hello'
l = [104,101,108,108,111]
```

二者在索引时输出的结果相同，但字节串和字符串一样，无法修改原始内容，即没法修改索引对应的值：

```python
b[0] = 101
# 直接报错：TypeError: 'bytes' object does not support item assignment
l[0] = 101
# 成功执行
```

此时再看二者的值：

```python
print(b)
# 结果为：b'hello'
print(l)
# 结果为：[101, 101, 108, 108, 111]
```

的确字节串没有修改，数组被修改了。

虽然字节串不能叫字节数组是因为其不具备数组的功能，但不代表字节串这样的数据不能修改，因为字节数组`bytearray`的诞生，就是为了将二者的功能结合。

字节数组的创建很简单，给`bytearray`类传入字节串、等效的数组均可：

```python
b = b'hello'
ba = bytearray(b)
print(ba)
# 结果为：bytearray(b'hello')
l = [104,101,108,108,111]
ba2 = bytearray(l)
print(ba2)
# 结果为：bytearray(b'hello')
```

可以看到，结果是一样（但二者不是相同的对象）。

就和数组一样，可以直接修改索引对应的值：

```python
ba[0] = 101
print(ba)
# 结果为：bytearray(b'eello')
ba2[0] = 101
print(ba2)
# 结果为：bytearray(b'eello')
```

计算MD5的话，直接传入字节数组也可以：

```python
print(md5(ba).hexdigest())
# 结果为：46c0d64a41d821a13f4555571a869e70
print(md5(ba2).hexdigest())
# 结果为：46c0d64a41d821a13f4555571a869e70
```

#### 54.1.4 小结

简单总结一下Python内置的三种与字符串相关的数据类型的特点：

| 类型         | `str`                 | `bytes`             | `bytearray`                     |
| ------------ | --------------------- | ------------------- | ------------------------------- |
| **内容**     | Unicode字符（文本）   | `0`-`255`（二进制） | `0`-`255`（二进制）             |
| **可变性**   | ❌ 不可变              | ❌ 不可变            | ✅ 可变                          |
| **哈希性**   | ✅可哈希、当字典键     | ✅可哈希、当字典键   | ❌不可哈希、不能当字典键         |
| **字面量**   | `'hello'`             | `b'hello'`          | `bytearray(b'hello')`           |
| **典型用途** | 文本处理              | 字节流、哈希        | 频繁修改二进制数据              |
| **内存消耗** | 较大 (取决于字符宽度) | 较小 (1字节/元素)   | 略大于 `bytes` (需维护可变结构) |

一句话总结如何选择：文本用 `str`，二进制用 `bytes`，修改二进制用 `bytearray`。

### 54.2 Qt版字节数组——`QByteArray`类

相关文档： https://doc.qt.io/qtforpython-6/PySide6/QtCore/QByteArray.html

前面洋洋洒洒介绍了一大段Python的基础知识，并不是笔者无病呻吟，而是为本章要介绍的Qt版字节数组——`QByteArray`类做铺垫。`QByteArray`类在字节数组`bytearray`的基础上，扩展了功能。因此，字节数组`bytearray`支持的部分操作，`QByteArray`类也支持（要求的数据类型有所不同）：

```python
from PySide6.QtCore import QByteArray
from hashlib import md5

qba = QByteArray(b'hello')
qba[0] = b'e'
print(qba)
# 结果为：b'eello'
print(md5(qba).hexdigest())
# 结果为：46c0d64a41d821a13f4555571a869e70
```

此外，`QByteArray`类还支持一些字节数组`bytearray`不支持的操作。

先说初始化方法。`QByteArray`类可以创建指定大小、默认为指定字符的重复数据：

```python
from PySide6.QtCore import QByteArray

qba = QByteArray(5,'a')

print(qba)
# 结果为：b'aaaaa'
```

重复的也可以是编码后的数字，但数字为0时，字节数组`bytearray`也支持类似操作：

```python
from PySide6.QtCore import QByteArray

qba = QByteArray(5,0)

print(qba)
# 结果为：b'\x00\x00\x00\x00\x00'

print(bytearray(5))
# 结果为：bytearray(b'\x00\x00\x00\x00\x00')
```

`QByteArray`类还支持直接传入未编码的字符串：

```python
from PySide6.QtCore import QByteArray

qba = QByteArray('123')

print(qba)
# 结果为：b'123'
```

除了初始化方法，`QByteArray`对象支持的方法也比字节数组多。

“to”开头的方法是输出为指定数据的方法。当后面接着数字的类型时，可以将原本是数字表达方式的字符串直接转换为对应数字，比如，`toInt`方法，该方法的参数表示字符串对应的进制，输出结果为十进制整数和是否转换成功：

```python
from PySide6.QtCore import QByteArray

qba = QByteArray('123')

print(qba.toInt(8))
# 结果为：(83, True)
print(0o123)
# 结果为：83
```

甚至无需额外的库就可以使用Base64编码：

```python
from PySide6.QtCore import QByteArray

qba = QByteArray('123')

print(qba.toBase64())
# 结果为：b'MTIz'
```

当然，能编码就能解码，“from”开头方法就是解码方法，这些解码方法都是静态方法：

```python
from PySide6.QtCore import QByteArray

print(QByteArray.fromBase64(b'MTIz'))
# 结果为：b'123'
```

`QByteArray`类支持的方法不一而足，这里就不全部介绍了，读者可以自行探索官网文档，发掘更多得心应手的方法。

## 55 字体

说到修改控件的字体用CSS，PySide6也有类似CSS的QSS，修改字体同样简单：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QPushButton
)

app = QApplication()
window = QWidget(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)
QPushButton(
    '按钮',
    window
)
button = QPushButton(
    '按钮',
    window
)
button.move(0,30)
button.setStyleSheet(
    'font-family: SimSun;'
)


window.show()
app.exec()

```

![2027_55_1](pyside6_pro.assets/2027_55_1.png)

当然，不太熟悉QSS的话，也可以修改`font`控件属性：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QPushButton
)

app = QApplication()
window = QWidget(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)
QPushButton(
    '按钮',
    window
)
button = QPushButton(
    '按钮',
    window
)
button.move(0,30)
button.setFont('SimSun')


window.show()
app.exec()

```

![2027_55_1](pyside6_pro.assets/2027_55_1.png)

甚至可以设置整个应用的默认字体，只是调用者变成了应用程序实例（对于QSS也是一样）：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QPushButton
)

app = QApplication()
window = QWidget(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)
QPushButton(
    '按钮',
    window
)
button = QPushButton(
    '按钮',
    window
)
button.move(0,30)
#app.setFont('SimSun')
app.setStyleSheet('*{font-family:SimSun;font-size:16px;}')

window.show()
app.exec()

```

![2027_55_2](pyside6_pro.assets/2027_55_2.png)

只是使用系统字体，需要针对特定系统做设置，不符合PySide6的跨平台要求，因此，使用自带的自定义字体也需要掌握。

需要注意，PySide6使用在线字体的操作比较麻烦，这里介绍的是使用本地字体文件的方法。

第一步，下载字体到本地，地址如下：

- https://mirror.nju.edu.cn/adobe-fonts/source-han-sans/OTF/SimplifiedChinese/SourceHanSansSC-Regular.otf

第二部就是注册自定义字体，关键点如下：

- 先有应用程序实例，才能加载、注册自定义字体。
- `QFontDatabase`类（使用`from PySide6.QtGui import QFontDatabase`导入）的`addApplicationFont`方法用于加载、注册自定义字体，并返回字体的ID。
- `QFontDatabase`类的`applicationFontFamilies`方法负责根据字体ID查询字体名。

因此，注册自定义字体，就是根据上面的关键点，按部就班操作即可：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QPushButton
)
from PySide6.QtGui import QFontDatabase

app = QApplication()

# 先有应用程序实例，才能加载字体
font_id = QFontDatabase.addApplicationFont('SourceHanSansSC-Regular.otf')
font_families = QFontDatabase.applicationFontFamilies(font_id)

window = QWidget(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)
QPushButton(
    '按钮',
    window
)
button = QPushButton(
    '按钮',
    window
)
button.move(0,30)
app.setFont('SimSun')
button.setFont(font_families[0])


window.show()
app.exec()

```

![2027_55_3](pyside6_pro.assets/2027_55_3.png)

笔者写到这里，突然发现一个小问题，该问题的解决方法导致笔者不得不介绍一下`QFont`类，那就是修改`font`控件属性来加载自定义字体，导致字体变大了。这并不是字体的问题，而是默认字体大小没有沿用之前的值。

使用`app.font().pointSize()`可以获取字体的大小，但是使用`app.font().setPointSize(size)`没法让字体大小生效：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QPushButton
)
from PySide6.QtGui import QFontDatabase

app = QApplication()

# 先有应用程序实例，才能加载字体
font_id = QFontDatabase.addApplicationFont('SourceHanSansSC-Regular.otf')
font_families = QFontDatabase.applicationFontFamilies(font_id)

window = QWidget(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)
QPushButton(
    '按钮',
    window
)
button = QPushButton(
    '按钮',
    window
)
button.move(0,30)
size = app.font().pointSize()
app.setFont('SimSun')
app.font().setPointSize(size)
button.setFont(font_families[0])


window.show()
app.exec()

```

![2027_55_3](pyside6_pro.assets/2027_55_3.png)

看起来问题让人头疼，解决方案也很简单，只需先复制当前字体，修改字体大小之后再设置回去：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QPushButton
)
from PySide6.QtGui import QFontDatabase

app = QApplication()

# 先有应用程序实例，才能加载字体
font_id = QFontDatabase.addApplicationFont('SourceHanSansSC-Regular.otf')
font_families = QFontDatabase.applicationFontFamilies(font_id)

window = QWidget(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)
QPushButton(
    '按钮',
    window
)
button = QPushButton(
    '按钮',
    window
)
button.move(0,30)
size = app.font().pointSize()
app.setFont('SimSun')
current_font = app.font()
current_font.setPointSize(size)
app.setFont(current_font)
button.setFont(font_families[0])


window.show()
app.exec()

```

![2027_55_4](pyside6_pro.assets/2027_55_4.png)

若是使用`QFont`类（使用`from PySide6.QtGui import QFont`导入）还可以更简单：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QPushButton
)
from PySide6.QtGui import QFontDatabase,QFont

app = QApplication()

# 先有应用程序实例，才能加载字体
font_id = QFontDatabase.addApplicationFont('SourceHanSansSC-Regular.otf')
font_families = QFontDatabase.applicationFontFamilies(font_id)

window = QWidget(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)
QPushButton(
    '按钮',
    window
)
button = QPushButton(
    '按钮',
    window
)
button.move(0,30)
size = app.font().pointSize()
app.setFont(
    QFont(
        'SimSun',
        size
    )
)
button.setFont(font_families[0])


window.show()
app.exec()

```

![2027_55_4](pyside6_pro.assets/2027_55_4.png)

也可以单独定义控件的字体大小：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QPushButton
)
from PySide6.QtGui import QFontDatabase,QFont

app = QApplication()

# 先有应用程序实例，才能加载字体
font_id = QFontDatabase.addApplicationFont('SourceHanSansSC-Regular.otf')
font_families = QFontDatabase.applicationFontFamilies(font_id)

window = QWidget(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)
QPushButton(
    '按钮',
    window
)
button = QPushButton(
    '按钮',
    window
)
button.move(0,30)
size = app.font().pointSize()
app.setFont(
    QFont(
        'SimSun',
        size
    )
)
button.setFont(
    QFont(
        font_families[0],
        12
    )
)


window.show()
app.exec()

```

![2027_55_5](pyside6_pro.assets/2027_55_5.png)

## 56 资产——资源集合文件（`.qrc`）

本章主要内容源自于《Qt For Python 札记》第16章《资源集合文件（`.qrc`）》。

PySide6管理资产的思路与Flet、NiceGUI不同，它倾向于将这些资源文件整合，通过资源集合文件（`.qrc`）来管理、编译。没错，这里就用到了《Qt For Python 札记》第16章介绍的内容。当然，本章不会重复一遍之前的内容，只是提示一下各位读者，并以上一章的内容为例，看一下如何将字体文件整合到Python代码中而无需单独携带字体文件。

准备`font.qrc`文件，内容如下（需要与字体文件同目录）：

```xml
<RCC>
    <qresource prefix='/fonts'>
        <file alias='SourceHanSansSC-Regular.otf'>SourceHanSansSC-Regular.otf</file>
    </qresource>
</RCC>
```

使用`pyside6-rcc .\font.qrc -o font.py`命令，将资源集合文件编译为Python文件（文件体积比较大，这里不提供详细内容）。

导入并使用：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QPushButton
)
from PySide6.QtGui import QFontDatabase
import font

app = QApplication()

# 先有应用程序实例，才能加载字体
font_id = QFontDatabase.addApplicationFont(':/fonts/SourceHanSansSC-Regular.otf')
font_families = QFontDatabase.applicationFontFamilies(font_id)

window = QWidget(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)
QPushButton(
    '按钮',
    window
)
button = QPushButton(
    '按钮',
    window
)
button.move(0,30)
app.setFont('SimSun')
button.setFont(font_families[0])


window.show()
app.exec()

```

操作简单，几步搞定：

1. 准备字体文件和对应的资源集合文件（`.qrc`）。
2. 编译资源集合文件（`.qrc`），得到Python文件。
3. 导入生成的Python文件，将字体地址改为资源集合文件（`.qrc`）中定义的路径，还要加上专属前缀（`':'`）。

## 57 获取信息

使用Python获取信息很简单，系统名、系统版本、系统架构、文件信息等都可以使用标准库获取。

使用标准库获取这些信息虽然方便，但是功能分散在各个库中，在使用时需要东拼西凑，有些凌乱。好在PySide6将这些信息的获取方法整合到一个模块（`PySide6.QtCore`模块）中，使用时只需导入对应类即可。不仅用起来方便不少，甚至还提供了标准库没有的功能。

本章将重点介绍`PySide6.QtCore`模块中可以获取信息的类，以及部分信息怎么用标准库获取。

### 57.1 `QSysInfo`类

相关文档：https://doc.qt.io/qtforpython-6/PySide6/QtCore/QSysInfo.html

`QSysInfo`类提供了一些静态方法，可以获取与系统有关的信息。

`buildAbi`方法，获取Qt编译时的目标应用二进制接口，用于识别Qt与系统的兼容性。

`buildCpuArchitecture`方法，获取Qt编译时的目标CPU架构，用于识别Qt与系统的兼容性。。

`currentCpuArchitecture`方法，获取当前系统的CPU架构。如果使用标准库，相当于`platform.machine`方法。

`kernelType`方法，获取系统内核类型。如果使用标准库，相当于`platform.system`方法。

`kernelVersion`方法，获取系统内核版本。如果使用标准库，相当于`platform.version`方法。

`machineHostName`方法，获取主机名。如果使用标准库，相当于`platform.node`方法。

`machineUniqueId`方法，获取机器码。

`prettyProductName`方法，获取系统的产品类型、产品版本。

`productType`方法，获取系统的产品类型。如果使用标准库，相当于`platform.system`方法。

`productVersion`方法，获取系统的产品版本。如果使用标准库，相当于`platform.release`方法。

### 57.2 `QLibraryInfo`类

相关文档：https://doc.qt.io/qtforpython-6/PySide6/QtCore/QLibraryInfo.html

`QLibraryInfo`类提供了一些静态方法，可以获取与PySide6库有关的信息。

`build`方法，获取Qt编译时信息。

`isDebugBuild`方法，获取Qt编译时是否启用了调试。

`isSharedBuild`方法，获取Qt编译时是否启用了静态链接。

`path`方法，获取特定库文件的路径。该方法支持以下参数：

- `p`参数，仅限位置参数，`PySide6.QtCore.QLibraryInfo.LibraryPath`类型，表示库文件的路径类型。

库文件类型及含义参考下表：

| `LibraryPath`的成员      | 库文件路径类型                                 |
| ------------------------ | ---------------------------------------------- |
| `PrefixPath`             | PySide6库的根目录                              |
| `DocumentationPath`      | 文档目录                                       |
| `HeadersPath`            | C++头文件目录                                  |
| `LibrariesPath`          | 动态链接库目录<br />（实际上在`PrefixPath`中） |
| `LibraryExecutablesPath` | 可执行的库文件的目录                           |
| `BinariesPath`           | 二进制文件目录                                 |
| `PluginsPath`            | 插件目录                                       |
| `QmlImportsPath`         | QML库目录                                      |
| `TranslationsPath`       | 翻译文件的目录                                 |
| `ExamplesPath`           | 示例的目录（需要额外安装）                     |

`paths`方法，获取特定库文件的所有路径。该方法支持以下参数：

- `p`参数，仅限位置参数，`PySide6.QtCore.QLibraryInfo.LibraryPath`类型，表示库文件的路径类型。

`version`方法，获取Qt的版本。

### 57.3 `QStorageInfo`类

相关文档：https://doc.qt.io/qtforpython-6/PySide6/QtCore/QStorageInfo.html

`QStorageInfo`类用于获取磁盘信息（总空间、剩余空间、文件系统类型、挂载点、分卷信息等）。

`QStorageInfo`类支持以下方法（实例化时需要传入路径）：

- `blockSize`方法，获取所属分卷的块大小。
- `bytesAvailable`方法，获取所属分卷的可用空间大小（字节）。如果使用标准库，相当于`shutil.disk_usage('{路径}').free`属性。
- `bytesFree`方法，获取所属分卷的空闲空间大小（字节）。如果使用标准库，相当于`shutil.disk_usage('{路径}').free`属性。
- `bytesTotal`方法，获取所属分卷的总共空间大小（字节）。如果使用标准库，相当于`shutil.disk_usage('{路径}').total`属性。
- `device`方法，获取所属分卷的设备路径。
- `displayName`方法，获取所属分卷的卷标。
- `fileSystemType`方法，获取所属分卷的文件系统类型。
- `isReadOnly`方法，获取所属分卷是否只读。
- `isReady`方法，获取所属分卷是否准备完毕。如果使用标准库，相当于`os.path.ismount`方法。
- `isRoot`方法，获取所属分卷是否为系统所在分卷。
- `isValid`方法，获取实例化时传入的路径是否为有效路径。
- `name`方法，获取所属分卷的卷标。
- `refresh`方法，刷新缓存信息。
- `rootPath`方法，获取所属分卷的根目录或者股权爱在点。
- `setPath`方法，修改实例化时传入的路径。
- `subvolume`方法，获取所属分卷的子卷的卷标。
- `swap`方法，将信息与另一`QStorageInfo`对象交换。

`QStorageInfo`类支持以下静态方法：

- `root`方法，返回系统根目录的挂载信息。
- `mountedVolumes`方法，返回所有挂载点的挂载信息。

### 57.4 `QFileInfo`类

相关文档：https://doc.qt.io/qtforpython-6/PySide6/QtCore/QFileInfo.html

`QFileInfo`类用于文件、路径信息（大小、后缀、创建时间、是否为目录等）。

`QFileInfo`类支持以下方法（实例化时需要传入路径）：

- `absoluteDir`方法，获取文件父目录的绝对路径（`QDir`对象）。
- `absoluteFilePath`方法，获取文件的绝对路径。如果使用标准库，相当于`pathlib.Path({路径}).parent`属性。
- `absolutePath`方法，获取文件父目录的绝对路径（字符串）。如果使用标准库，相当于`pathlib.Path({路径}).parent`属性。
- `baseName`方法，获取文件不带后缀的文件名（从左向右搜索）。如果使用标准库，相当于`pathlib.Path({路径}).stem.split('.')[0]`。
- `birthTime`方法，获取文件的创建时间。如果使用标准库，类似于`pathlib.Path({路径}).stat().st_birthtime`属性（时间戳）。
- `caching`方法，获取文件是否针对文件信息启用了缓存。
- `canonicalFilePath`方法，获取文件的规范路径。如果使用标准库，相当于`pathlib.Path({路径}).resolve`方法。
- `canonicalPath`方法，获取文件父目录的规范路径。如果使用标准库，相当于`pathlib.Path({路径}).parent.resolve`方法。
- `completeBaseName`方法，获取文件不带后缀的文件名（从右向左搜索）。如果使用标准库，相当于`pathlib.Path({路径}).stem`属性。
- `completeSuffix`方法，获取文件的所有后缀。如果使用标准库，相当于`pathlib.Path({路径}).suffixes`属性。
- `dir`方法，获取文件父目录（`QDir`对象）。
- `exists`方法，判断文件是否存在。
- `fileName`方法，获取文件的文件名。如果使用标准库，相当于`pathlib.Path({路径}).name`属性。
- `filePath`方法，获取文件的路径。如果使用标准库，相当于`pathlib.Path`方法。
- `fileTime`方法，获取文件的时间（创建、修改、访问）。该方法支持以下仅限位置参数：
  - `time`参数，`PySide6.QtCore.QFileDevice.FileTime`类型，表示时间的类型。
  - `tz`参数，`PySide6.QtCore.QTimeZone`类型或者`PySide6.QtCore.QTimeZone.Initialization`类型，表示时区。
- `isAbsolute`方法，返回给定路径是否为绝对路径。如果使用标准库，相当于`pathlib.Path({路径}).is_absolute`方法。
- `isAlias`方法，返回给定路径是否为别名（仅限macOS）。如果使用标准库，类似于`pathlib.Path({路径}).is_symlink`方法。
- `isBundle`方法，返回给定路径是否为包（仅限macOS）。
- `isDir`方法，返回给定路径是否为目录。如果使用标准库，类似于`pathlib.Path({路径}).is_dir`方法。
- `isExecutable`方法，返回给定路径是否有执行权限。
- `isFile`方法，返回给定路径是否为文件。如果使用标准库，类似于`pathlib.Path({路径}).is_file`方法。
- `isHidden`方法，返回给定路径是否隐藏。
- `isJunction`方法，返回给定路径是否为NTFS联接（仅限Windows）。如果使用标准库，类似于`pathlib.Path({路径}).is_symlink`方法。
- `isNativePath`方法，返回给定路径是否为系统原生路径（区别于Qt资源系统的路径）。
- `isOther`方法，返回给定路径是否为除了目录、文件、符号链接之外的其他类型路径。注意，如果路径不存在，该方法也会返回`False`。
- `isReadable`方法，返回给定路径是否可读。如果使用标准库，相当于`os.access({路径},os.R_OK)`。
- `isRelative`方法，返回给定路径是否为相对路径。如果使用标准库，相当于`pathlib.Path({路径}).is_relative_to('./')`。
- `isRoot`方法，返回给定路径是否为根目录。
- `isShortcut`方法，返回给定路径是否为快捷方式（仅限Windows）。
- `isSymLink`方法，返回给定路径是否为符号链接、快捷方式、别名。如果使用标准库，类似于于`pathlib.Path({路径}).is_symlink`方法。
- `isSymbolicLink`方法，返回给定路径是否为符号链接。如果使用标准库，类似于于`pathlib.Path({路径}).is_symlink`方法。
- `isWritable`方法，返回给定路径是否可写。如果使用标准库，相当于`os.access({路径},os.W_OK)`。
- `junctionTarget`方法，解析NTFS联接的实际路径。
- `lastModified`方法，获取文件的修改时间。
- `lastRead`方法，获取文件的读取时间。
- `makeAbsolute`方法，将实例化时传入的路径转换为绝对路径，返回是否转换成功。
- `metadataChangeTime`方法，获取文件元数据的修改时间。
- `path`方法，获取文件的所在目录。如果使用标准库，相当于`pathlib.Path({路径}).parent`属性。
- `permission`方法，获取文件是否包含特定权限。该方法支持以下仅限位置参数：
  - `permissions`参数，`PySide6.QtCore.QFileDevice.Permission`类型，表示文件权限，可以使用逻辑运算符`|`组合。
- `permissions`方法，获取文件的权限信息。
- `refresh`方法，刷新缓存信息。
- `setCaching`方法，启用或禁用缓存信息。
- `setFile`方法，修改实例化时传入的路径。支持的参数比较复杂，可以参考 https://doc.qt.io/qtforpython-6/PySide6/QtCore/QFileInfo.html#PySide6.QtCore.QFileInfo.setFile 。
- `size`方法，获取文件的大小。
- `stat`方法，获取文件的所有属性。
- `suffix`方法，获取文件的后缀。如果使用标准库，相当于`pathlib.Path({路径}).suffix`属性。
- `swap`方法，将信息与另一`QFileInfo`对象交换。
- `symLinkTarget`方法，返回符号链接指向的文件或目录的绝对路径。

`QFileInfo`类支持以下静态方法：

- `exists`方法，判断指定路径是否存在。

## 58 自定义控件属性——动态属性

相关文档：https://doc.qt.io/qtforpython-6/overviews/qtcore-properties.html#reading-and-writing-properties-with-the-meta-object-system

之前介绍过不少控件的控件属性，而控件属性背后是Qt的元对象系统，本章不深挖这个复杂的系统，只介绍控件属性的另一种用途。

除了控件属性代表具体的功能，控件属性还可以与QSS结合，使用属性选择器，实现根据控件属性设置控件样式：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QPushButton
)

app = QApplication()
window = QWidget(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)
button = QPushButton(
    'yes',
    window
)
button2 = QPushButton(
    'no',
    window
)
button2.move(0,30)

qss = '''
QPushButton[text='yes'] {
    background-color: green;
    color: white;
}
QPushButton[text='no'] {
    background-color: red;
    color: white;
}
'''
app.setStyleSheet(qss)


window.show()
app.exec()

```

![2027_58_1](pyside6_pro.assets/2027_58_1.png)

可以看到，当按钮的文本为`'yes'`时，按钮显示为绿色，为`'no'`时显示为红色。按钮变色的秘密，就在QSS中的属性选择器`[text='yes']`。其中，`text`表示控件属性，等号后面表示控件属性的值，只有控件属性为对应值时，才会应用相关样式。

 通过QSS统一设置控件样式有利于外观统一，这样的话，确定按钮总是绿色，取消按钮总是红色，好处自不必说。可是，上面的示例也并非完美：按钮的文本不一定为`'yes'`或者`'no'`，也可能是`'ok'`或者`'cancel'`，甚至会因为设置了本地化UI而变成其他文本。

因此，如果想让确定按钮总是绿色，取消按钮总是红色，将样式与按钮文本这个控件属性绑定肯定行不通，最好将其绑定到一个与正常功能没有关联的控件属性上。

虽然在控件现有的控件属性中没有符合要求的，但思路并没有走到死路。在Python中可以增加属性，控件属性同样可以增加。因此，只要增加一个自定义属性即可。

不过，使用Python中常用的自定义属性方式并不行，为什么？请看下面的代码：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QPushButton
)

app = QApplication()
window = QWidget(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)
button = QPushButton(
    '是',
    window
)
button.role = 'yes'
button2 = QPushButton(
    '否',
    window
)
button2.move(0,30)
button2.role = 'no'

qss = '''
QPushButton[role='yes'] {
    background-color: green;
    color: white;
}
QPushButton[role='no'] {
    background-color: red;
    color: white;
}
'''
app.setStyleSheet(qss)


window.show()
app.exec()

```

代码中，给按钮自定义了一个`role`属性，使其值分别为之前的文本，然后修改按钮的文本，这样就可以检验样式是否与文本解除了关联。当然，QSS中也不能忘了修改属性选择器。但是，最终结果却不符合预期：

![2027_58_2](pyside6_pro.assets/2027_58_2.png)

原本的颜色消失了，变成了默认颜色，自定义属性并没有生效。

自定义属性并非没有生效，只是QSS中的属性选择器，只能识别控件属性。因此，自定义属性也必须是控件属性。

在PySide6中，想要新增、修改控件属性，就要用到`setProperty`方法，读取控件属性则用`property`方法。通过`setProperty`方法增加的自定义控件属性，也叫动态属性。

这两个方法除了用于自定义控件属性，控件原本的控件属性也能用，这部分知识就属于Qt的元对象系统，本章不做展开，有兴趣的读者可以查看相关文档，或者期待后续笔者的更新。

既然如此，那就改用`setProperty`方法自定义控件属性：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QPushButton
)

app = QApplication()
window = QWidget(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)
button = QPushButton(
    '是',
    window
)
button.setProperty('role','yes')
button2 = QPushButton(
    '否',
    window
)
button2.move(0,30)
button2.setProperty('role','no')

qss = '''
QPushButton[role='yes'] {
    background-color: green;
    color: white;
}
QPushButton[role='no'] {
    background-color: red;
    color: white;
}
'''
app.setStyleSheet(qss)


window.show()
app.exec()

```

![2027_58_3](pyside6_pro.assets/2027_58_3.png)

`setProperty`方法支持以下仅限位置参数：

- `name`参数，字符串类型，表示动态属性名。
- `value`参数，任意类型，表示动态属性值。

`property`方法支持以下仅限位置参数：

- `name`参数，字符串类型，表示动态属性名。

如果想要获取控件现有的动态属性，可以使用`dynamicPropertyNames`方法：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QPushButton
)

app = QApplication()
window = QWidget(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)
button = QPushButton(
    '是',
    window
)
button.setProperty('role','yes')
button2 = QPushButton(
    '否',
    window
)
button2.move(0,30)
button2.setProperty('role','no')
print(button.dynamicPropertyNames())

window.show()
app.exec()

```

![2027_58_4](pyside6_pro.assets/2027_58_4.png)

最后，虽然说本章不会展开介绍Qt的元对象系统，但笔者还是忍不住提供一个方法，用于看控件所有自带的控件属性，说不定会有用：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QPushButton
)

app = QApplication()
window = QWidget(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)
button = QPushButton(
    '是',
    window
)
button.setProperty('role','yes')

def get_inner_properties(widget):
    result = {}
    # 获取元对象
    meta = widget.metaObject()
    for i in range(meta.propertyCount()):
        # 元对象的控件属性
        meta_prop = meta.property(i)
        # 控件属性名
        meta_prop_name = meta_prop.name()
        # 控件属性值
        try:
            meta_prop_value = widget.property(meta_prop_name)
            # 控件属性存入结果字典
            result[meta_prop_name] = meta_prop_value
        except RuntimeError as e:
            # 不能通过property获取的控件属性存入结果字典
            result[meta_prop_name] = getattr(widget,meta_prop_name)()
    return result

print(get_inner_properties(button))

window.show()
app.exec()

```

结果如下：

```python
{'objectName': '', 'modal': False, 'windowModality': <WindowModality.NonModal: 0>, 'enabled': True, 'geometry': PySide6.QtCore.QRect(0, 0, 81, 26), 'frameGeometry': PySide6.QtCore.QRect(0, 0, 81, 26), 'normalGeometry': PySide6.QtCore.QRect(0, 0, 0, 0), 'x': 0, 'y': 0, 'pos': PySide6.QtCore.QPoint(0, 0), 'frameSize': PySide6.QtCore.QSize(81, 26), 'size': PySide6.QtCore.QSize(81, 26), 'width': 81, 'height': 26, 'rect': PySide6.QtCore.QRect(0, 0, 81, 26), 'childrenRect': PySide6.QtCore.QRect(0, 0, 0, 0), 'childrenRegion': <PySide6.QtGui.QRegion(null) at 0x000002AED1034480>, 'sizePolicy': <PySide6.QtWidgets.QSizePolicy(horizontalPolicy = QSizePolicy::Minimum, verticalPolicy = QSizePolicy::Fixed) at 0x000002AED1049200>, 'minimumSize': PySide6.QtCore.QSize(0, 0), 'maximumSize': PySide6.QtCore.QSize(16777215, 16777215), 'minimumWidth': 0, 'minimumHeight': 0, 'maximumWidth': 16777215, 'maximumHeight': 16777215, 'sizeIncrement': PySide6.QtCore.QSize(0, 0), 'baseSize': PySide6.QtCore.QSize(0, 0), 'palette': <PySide6.QtGui.QPalette(resolve=0x0) at 0x000002AED104AF00>, 'font': <PySide6.QtGui.QFont(Microsoft YaHei UI,9,-1,5,400,0,0,0,0,0,0,0,0,0,0,1,,0,0) at 0x000002AED105C300>, 'cursor': <PySide6.QtGui.QCursor(Qt::CursorShape(Qt::ArrowCursor)) at 0x000002AED105C4C0>, 'mouseTracking': False, 'tabletTracking': False, 'isActiveWindow': True, 'focusPolicy': <FocusPolicy.StrongFocus: 11>, 'focus': True, 'contextMenuPolicy': <ContextMenuPolicy.DefaultContextMenu: 1>, 'updatesEnabled': True, 'visible': True, 'minimized': False, 'maximized': False, 'fullScreen': False, 'sizeHint': PySide6.QtCore.QSize(81, 26), 'minimumSizeHint': PySide6.QtCore.QSize(81, 26), 'acceptDrops': False, 'windowTitle': '', 'windowIcon': <PySide6.QtGui.QIcon(null) at 0x000002AED105C940>, 'windowIconText': '', 'windowOpacity': 1.0, 'windowModified': False, 'toolTip': '', 'toolTipDuration': -1, 'statusTip': '', 'whatsThis': '', 'accessibleName': '', 'accessibleDescription': '', 'accessibleIdentifier': '', 'layoutDirection': <LayoutDirection.LeftToRight: 0>, 'autoFillBackground': False, 'styleSheet': '', 'locale': <PySide6.QtCore.QLocale()/* Chinese, Simplified Han, China */ at 0x000002AED105CC40>, 'windowFilePath': '', 'inputMethodHints': <InputMethodHint.ImhNone: 0>, 'text': '是', 'icon': <PySide6.QtGui.QIcon(null) at 0x000002AED105CD40>, 'iconSize': PySide6.QtCore.QSize(16, 16), 'shortcut': QKeySequence(), 'checkable': False, 'checked': False, 'autoRepeat': False, 'autoExclusive': False, 'autoRepeatDelay': 300, 'autoRepeatInterval': 100, 'down': False, 'autoDefault': False, 'default': False, 'flat': False}
```

注意，有的控件属性没有同名的获取方法，可能需要通过带“is”前缀的方法获取，但可以通过`property`方法获取。有的控件属性则没法通过`property`方法获取，只能使用同名的获取方法。

## 59 轻松上手多线程之`QThread`类

### 59.0 前言

在Python中，为了提高计算资源的利用率、提升程序的响应速度，通常会用到多线程、多进程技术。多线程相较于多进程技术开销较小，因此多线程技术更常用。当然，多线程、多进程技术存在区别，并非多线程一定就好，但这并不是本章讨论的中点。

说回多线程，一般用的是标准库`threading`。该库用法简单易懂，操作方便，无需额外安装，通常是Python开发的首选。但是，如果是在PySide6程序中使用多线程，笔者反而不推荐使用标准库，因为PySide6的`QtCore`模块提供了更好用的多线程类——`QThread`类。

为什么这么说？暂且允许笔者卖个关子。请读者跟随笔者的思路，一步步上手实现多线程，在实践中体会用法和好处。

### 59.1 认识主线程——不用多线程会发生什么

前面说使用多线程可以提高计算资源的利用率、提升程序的响应速度，那么，对于PySide6程序而言，如果计算资源足够、程序简单，是不是没必要多线程了？

非也，有的情况，多线程技术是必要的。

先看下面的代码：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QPushButton
)
import time

app = QApplication()
window = QWidget(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)
button = QPushButton(
    'do something',
    window
)

def do_something():
    time.sleep(3)
    print('ok')

button.clicked.connect(
    do_something
)


window.show()
app.exec()
```

代码中，使用`time.sleep`方法模拟耗时的操作，虽然可以在等待期间禁用按钮避免误操作，还能添加动画减少等待的焦虑，但最大问题不在于等待，而是点击按钮之后，窗口无法移动，甚至多点击几次按钮还会导致程序进入未响应状态。

![2027_59.1_1](pyside6_pro.assets/2027_59.1_1.gif)

为什么会出现这样的问题？这里需要解释一下，并非笔者的电脑配置太差，也不是鼠标不灵敏，而是因为主线程上的耗时操作阻塞了程序界面的响应。

程序启动时的第一个线程就是主线程，而程序界面就是在主线程中渲染。因此，如果主线程执行较多不必要的或者耗时的操作，就会影响程序界面的响应。如果太多操作没有响应，界面就会进入未响应状态。

注意，使用多线程技术并不能解决操作本身卡住的问题，只是避免了主线程中操作卡住之后导致界面未响应的问题。

### 59.2 `QThread`类的两种用法——继承`QThread`类与`QObject`类的`moveToThread`方法

上一节的代码展示了主线程执行较多不必要的或者耗时的操作会影响程序界面响应的问题，而本章的主题是多线程，问题的答案不言而喻。

`QThread`类有两种用法：

1. 继承`QThread`类，用法类似`threading.Thread`类，在`run`方法中定义需要在其他线程中执行的操作。当线程启动时，`run`方法会自动执行。该用法比较**简单**，但只能在指定方法中定义操作，适合快速使用多线程的情况。
2. 继承`QObject`类，在任意方法中定义需要在其他线程中执行的操作。实例化`QObject`类之后，调用`moveToThread`方法可以将该对象移动到指定线程（`QThread`类实例），之后`QObject`类实例调用的方法都会在其他线程中执行。该用法比较**复杂**，但可以在任意方法中定义操作，用法也更强大、规范，推荐在中大型项目中使用。

继承`QThread`类的示例如下：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QPushButton
)
from PySide6.QtCore import QThread
import time

app = QApplication()
window = QWidget(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)
button = QPushButton(
    'do something',
    window
)
class MyThread(QThread):
    def run(self):
        time.sleep(3)
        print('ok')

t = MyThread()

button.clicked.connect(
    t.start
)


window.show()
app.exec()
```

调用`start`方法可以启动线程，`run`方法会在线程启动之后自动执行。

继承`QObject`类、`moveToThread`方法的示例如下：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QPushButton
)
from PySide6.QtCore import QThread,QObject,Signal
import time

app = QApplication()
window = QWidget(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)
button = QPushButton(
    'do something',
    window
)

class MyTask(QObject):
    finished = Signal()
    def do_something(self):
        time.sleep(3)
        print('ok')
        self.finished.emit()

t = QThread()
m = MyTask()
m.moveToThread(t)
t.started.connect(m.do_something)
# 执行完操作及时退出线程
m.finished.connect(t.quit)

button.clicked.connect(
    t.start
)


window.show()
app.exec()
```

继承`QObject`类、`moveToThread`方法不会在线程启动之后执行自动执行相关操作，需要使用`started`信号关联才行。

另外，不同于继承`QThread`类的`run`方法执行完毕之后线程自动退出，继承`QObject`类、`moveToThread`方法需要额外调用`quit`方法或`exit`方法退出线程。因为线程无法重复启动，不退出的话，`started`信号关联无法重复执行。

虽然在程序启动时直接启动线程，使用按钮的`clicked`信号关联相关操作也可以，但一般建议线程按需启动，并且这种操作需要在程序退出前妥善退出线程，否则会触发警告（不影响正常使用，但不推荐这样做）。

程序启动时直接启动线程的示例如下：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QPushButton
)
from PySide6.QtCore import QThread,QObject
import time

app = QApplication()
window = QWidget(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)
button = QPushButton(
    'do something',
    window
)

class MyTask(QObject):
    def do_something(self):
        time.sleep(3)
        print('ok')


t = QThread()
t.start()
m = MyTask()
m.moveToThread(t)

button.clicked.connect(
    m.do_something
)
# 关闭窗口时退出线程
window.closeEvent = lambda e:t.quit()

window.show()
app.exec()
```

本节的示例中涉及到的`QThread`类的方法、信号、槽和多线程跨线程交流将在后续细讲，本节不做展开。

### 59.3 `QThread`类的基础知识——方法、信号和槽

相关文档：https://doc.qt.io/qtforpython-6/PySide6/QtCore/QThread.html

前面介绍了多线程的实际使用，本节暂且回归基础，了解一下`QThread`类的基础知识。

`QThread`类支持以下方法（部分，含属性，具体代码可参考后面的示例）：

- `exec`方法，进入当前线程的事件循环（当前线程变成阻塞状态，不再执行新的操作），直到线程正常结束（通过`exit`方法或者`quit`方法）时才会退出循环。注意，该方法仅能在继承`QThread`类时的`run`方法中使用，此时`run`方法因为进入了事件循环而没有执行完，因此线程不再自动退出，需要手动调用`exit`方法或者`quit`方法。
- `isCurrentThread`方法，返回上下文对应的线程是否为当前线程。
- `isFinished`方法，返回上下文对应的线程是否已经结束。
- `isRunning`方法，返回上下文对应的线程是否正在运行。
- `wait`方法，进入阻塞状态，等待上下文对应的线程结束，在超时之后返回线程是否已经退出。

`exec`方法的示例如下：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QPushButton
)
from PySide6.QtCore import QThread
import time

app = QApplication()
window = QWidget(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)
button = QPushButton(
    'do something once',
    window
)
class MyThread(QThread):
    def run(self):
        time.sleep(3)
        print('ok')
        self.exec()

t = MyThread()

button.clicked.connect(
    t.start
)
button2 = QPushButton(
    'exit thread',
    window
)
button2.move(
    0,30
)
button2.clicked.connect(
    t.exit
)

window.show()
app.exec()
```

![2027_59.3_1](pyside6_pro.assets/2027_59.3_1.png)

不退出线程（点击第二个按钮）的话，点击第一个按钮只能在终端输出一次（即`run`方法执行一次），并且直接退出也会在终端看到线程仍在运行的提示。

`isCurrentThread`方法的示例如下：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QPushButton
)
from PySide6.QtCore import QThread
import time

app = QApplication()
window = QWidget(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)
button = QPushButton(
    'do something',
    window
)
class MyThread(QThread):
    def run(self):
        if app.thread().isCurrentThread():
            print('not ok')
            return
        time.sleep(3)
        print('ok')

t = MyThread()

button.clicked.connect(
    t.start
)
button2 = QPushButton(
    'do something in main thread',
    window
)
button2.move(
    0,30
)
button2.clicked.connect(
    t.run
)


window.show()
app.exec()
```

![2027_59.3_2](pyside6_pro.assets/2027_59.3_2.png)

点击第二个按钮，此时`app.thread().isCurrentThread()`为`True`，表明`run`方法在主线程中执行，终端输出的是“not ok”，并且直接返回，而不会执行后续的耗时操作。

`QThread`类支持以下静态方法（部分）：

- `currentThread`方法，返回上下文对应的线程。
- `isMainThread`方法，返回上下文对应的线程是否为主线程。
- `sleep`方法，让上下文对应的线程休眠指定时长。

`QThread`类支持以下信号：

- `started`信号，线程启动后触发。
- `finished`信号，线程结束后触发。

`QThread`类支持以下槽：

- `start`方法，启动线程。
- `quit`方法，结束线程。
- `exit`方法，结束线程。但该方法可以传返回码，用于表明线程的结束原因。

### 59.4 `QThread`类的注意事项——通过信号和槽跨线程

虽然使用多线程可以有效避免耗时操作导致程序进入未响应状态，但使用多线程还是会让某些问题变得复杂，比如，如何跨线程传递数据？

首先要明确一点，虽然在代码中没有明确区分线程，但在实际使用时，需要注意当前操作对应的线程，不可随意跨线程访问对象。

跨线程也没法随意传递对象，即使要传递，也只能传递数据，也就是数据类型中常说的值，不能是对象。

即使只能传递数据，也不能直接传递给其他线程的方法，而是要通过信号和槽间接传递。相应的，想要调用其他程序的方法或者给其传参，也只能使用信号和槽，因为信号和槽可以安全地跨线程操作，这是Qt设计好的机制。

示例如下：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QPushButton
)
from PySide6.QtCore import QThread,QObject

app = QApplication()
window = QWidget(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)
button = QPushButton(
    'do something',
    window
)

class MyTask(QObject):
    def do_something(self):
        print(QThread.currentThread())
        

t = QThread()
m = MyTask()
m.moveToThread(t)
t.start()

button.clicked.connect(
    m.do_something
)

button.keyPressEvent = lambda e:m.do_something()
window.closeEvent = lambda e:t.quit()
window.show()
app.exec()
```

![2027_59.4_1](pyside6_pro.assets/2027_59.4_1.png)

按钮通过信号（点击按钮）调用`do_something`方法，终端输出的当前线程不是主线程；如果是通过事件（按任意按键）调用，则输出当前线程为主线程。这就是信号和槽可以安全、准确跨线程的表现。

同样的，传递数据也要通过信号：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QPushButton
)
from PySide6.QtCore import QThread,QObject,Signal

app = QApplication()
window = QWidget(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)
button = QPushButton(
    'do something',
    window
)

class MyTask(QObject):
    get_data = Signal(str)
    def __init__(self):
        super().__init__()
        self.get_data.connect(
            self.do_something
        )
    def do_something(self,data=''):
        print(QThread.currentThread())
        print(f'data is {data}.')
        

t = QThread()
m = MyTask()
m.moveToThread(t)
t.start()


button.clicked.connect(
    lambda :m.get_data.emit('Hello')
)
button.clicked.connect(
    lambda :m.do_something('Hello from main')
)


window.closeEvent = lambda e:t.quit()
window.show()
app.exec()
```

![2027_59.4_2](pyside6_pro.assets/2027_59.4_2.png)

通过信号传递数据，对应的执行结果表明，其所在线程不是主线程。

### 59.5 `QThread`类的注意事项——只在主线程上操作控件

前面提到，跨线程时应当使用信号和槽传递数据，程序界面就是在主线程中渲染，这就意味着程序只能在主线程中访问、操作控件。在其他线程中，只能通过信号和槽将数据发送到主线程，让主线程更新界面。虽然在其他线程中操作控件可能不会报错，但依然不建议这样做。

比如，通过禁用按钮避免耗时操作期间重复点击，虽然在线程中操作可能正常生效：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QPushButton
)
from PySide6.QtCore import QThread,QObject,Signal
import time

app = QApplication()
window = QWidget(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)
button = QPushButton(
    'do something',
    window
)
class MyTask(QObject):
    finished = Signal()
    def do_something(self):
        button.setDisabled(True)
        time.sleep(3)
        print('ok')
        button.setDisabled(False)
        self.finished.emit()

t = QThread()
m = MyTask()
m.moveToThread(t)
t.started.connect(m.do_something)
# 执行完操作及时退出线程
m.finished.connect(t.quit)

button.clicked.connect(
    t.start
)


window.show()
app.exec()
```

但跨线程时，最好只在主线程操作控件：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QPushButton
)
from PySide6.QtCore import QThread,QObject,Signal
import time

app = QApplication()
window = QWidget(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)
button = QPushButton(
    'do something',
    window
)
class MyTask(QObject):
    finished = Signal()
    def do_something(self):
        time.sleep(3)
        print('ok')
        self.finished.emit()

t = QThread()
m = MyTask()
m.moveToThread(t)
t.started.connect(m.do_something)
# 执行完操作及时退出线程
m.finished.connect(t.quit)
t.finished.connect(lambda:button.setDisabled(False))

button.clicked.connect(
    t.start
)
button.clicked.connect(lambda:button.setDisabled(True))

window.show()
app.exec()
```

值得一提的是，如果在线程中，通过信号连接到控件的槽，则属于推荐用法，因为信号和槽可以安全地跨线程操作。

### 59.6 总结

最后简单总结一下。

PySide6程序的控件在主线程上渲染，在主线程上执行耗时操作会让程序卡住，因此需要用多线程。

继承`QThread`类和继承`QObject`类是两种使用多线程的用法，前者简单，后者规范。

信号和槽可以准确跨线程操作、传递数据。

只能在主线程上操作控件，虽然在其他线程上操作不一定报错，但依然不推荐。

涉及到多线程的用法往往更容易出现问题，问题也更不好解决。但考虑到读者的基础和本章内容量，暂且介绍到这里，等后续再深入学习多线程相关的知识，并解决使用多线程时遇到的问题。

## 60 轻松上手多线程之`QThreadPool`类

### 60.1 线程池——`QThread`类的不足之处

前面介绍过多线程的用法，用的是`QThread`类。不过，虽然说的是轻松上手，用起来不难，但还是存在一些“瑕疵”：

1. 虽然耗时操作不在主线程运行，但多出来的线程只是单线程，对于耗时操作而言不是多线程。
2. 假如多出来的线程可以是多个并且能同时运行，想要限制同时运行的线程数，生命周期管理也没那么简单、方便。

根据第2个问题的描述，显然笔者找到了解决方法，只是从代码看上去确实如其所言，不太简单、方便：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QPushButton
)
from PySide6.QtCore import QThread
import time

app = QApplication()
window = QWidget(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)
button = QPushButton(
    'do something',
    window
)

class MyThread(QThread):
    def run(self):
        time.sleep(3)
        print('ok')

threads = {}
def call():
    t = MyThread()
    t.finished.connect(
        lambda t=t:threads.pop(hash(t))
    )
    t.finished.connect(
        lambda :print(threads)
    )
    threads[hash(t)] = t
    t.start()

button.clicked.connect(
    call
)


window.show()
app.exec()
```

笔者使用字典存储每个`QThread`实例，可以让耗时操作真的使用多线程运行。不过，考虑到代码复杂度，笔者并没有实现线程数限制功能。当然，想要实现也没多难，只是在创建线程之前先检查字典中项目数，不超过指定数字的话才能创建，否则直接返回。

但接下来要说的并不是如何为`QThread`类设计这一套方案，而是基于上面的代码，介绍一下线程池。

大多数人学过水池进出水问题，水池可以同时进水、出水，满了之后没法进水。线程池就和水池一样，线程数超过指定值之后，没法继续创建新的线程，但执行完、结束的线程会给线程池腾出空间，允许新的线程创建。这样的话，线程池就可以限制同时运行的线程数量。

这里单独解释一下，为什么要限制同时运行的线程数量。现在大多数计算机都是多核处理器，但核心数并非无限增长，大部分设备的核心数有限。而实际执行时，一般一个核心对应一个线程（或者两个），线程太多的话，处理器的执行效率反而会有折扣。因此，同时运行的线程数最好与处理器核心数匹配，最好不要超过。

和水池概念类似的线程池，就是第2个问题的答案，也是前面示例代码的目标。

好在PySide6提供了线程池相关的类，不需要费劲重复造轮子。

### 60.2 `QThreadPool`类就是线程池

`QThreadPool`类就是PySide6提供的线程池，和`QThread`类一样，同属于`PySide6.QtCore`模块。

用法很简单，直接实例化即可。`QThreadPool`类支持的参数方法后面讲，本节先简单看一下如何用：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QPushButton
)
from PySide6.QtCore import QRunnable,QThreadPool
import time

app = QApplication()
window = QWidget(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)
button = QPushButton(
    'do something',
    window
)

class MyThread(QRunnable):
    def run(self):
        time.sleep(3)
        print('ok')
        
p = QThreadPool(maxThreadCount=3)

button.clicked.connect(
    lambda :p.start(MyThread())
)


window.show()
app.exec()
```

虽然`QThreadPool`类是线程池，但能放到线程池的“线程”不是`QThread`类，而是`QRunnable`类。因此，继承`QThread`类要改成继承`QRunnable`类，耗时操作相关的代码（所属的`run`方法）不用变动。

因为是线程池管理线程，所以启动线程不需要单独调用线程的`start`方法，而是调用线程池的`start`方法，除了将线程添加到线程池，还会在添加的同时启动线程，并在线程结束之后自动释放相关资源。

读者可以尝试运行上面的代码，会看到连续点击按钮时，最多同时运行三个线程（停止点击之后还会在终端输出三次）。

### 60.3 `QThreadPool`类、`QRunnable`类的基础知识

相关文档：

- https://doc.qt.io/qtforpython-6/PySide6/QtCore/QThreadPool.html
- https://doc.qt.io/qtforpython-6/PySide6/QtCore/QRunnable.html

`QThreadPool`类支持以下参数：

- `maxThreadCount`参数，整数类型，表示线程池最多同时运行多少个线程。
- `expiryTimeout`参数，整数类型，表示空闲线程的过多久之后销毁，单位毫秒。
- `stackSize`参数，整数类型，表示每个线程的栈大小。
- `threadPriority`参数，`PySide6.QtCore.QThread.Priority`类型，表示线程的调度优先级。

`QThreadPool`类支持以下方法（部分，含属性）：

- `activeThreadCount`方法，返回当前正在运行的线程数量。
- `clear`方法，清除队列中尚未运行的线程。
- `contains`方法，判断指定线程是否在线程池中。
- `start`方法，使用一个线程运行指定可调用对象或者可运行对象（`QRunnable`类）。
- `reserveThread`方法，保留一个线程。
- `releaseThread`方法，释放一个保留的线程。
- `tryStart`方法，尝试使用一个线程运行指定可调用对象或者可运行对象（`QRunnable`类）。
- `tryTake`方法，尝试从队列中移除指定可运行对象（`QRunnable`类）。
- `waitForDone`方法，等待线程池中的所有线程结束。

`QThreadPool`类支持以下静态方法：

- `globalInstance`方法，返回全局线程池。

`QRunnable`类支持以下静态方法：

- `create`方法，使用可调用对象创建可运行对象。

### 60.4 总结

从用法上看，`QThreadPool`类作为线程池的实现，主要体现在对线程的管理上，因此少了`QThread`类在使用中的繁文缛节。

一是线程的启动不再需要单独启动每个线程，由线程池负责启动。

二是`start`方法的参数是可调用对象或者可运行对象（`QRunnable`类）。不仅可以将前面示例中的`QThread`类直接改成`QRunnable`类，让线程池接管原本`QThread`类对应的耗时操作，实现更高效、灵活的多线程管理。还能将耗时操作进一步简化，直接使用可调用对象（但依然建议使用可运行对象）：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QPushButton
)
from PySide6.QtCore import QThreadPool
import time

app = QApplication()
window = QWidget(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)
button = QPushButton(
    'do something',
    window
)

def run():
    time.sleep(3)
    print('ok')
        
p = QThreadPool(
    maxThreadCount=3,
)

button.clicked.connect(
    lambda :p.start(run)
)

window.show()
app.exec()
```

本章主要介绍如何轻松上手，因此部分方法（不常用的方法、有难度的方法）没有介绍，待后续遇到时再展开介绍。

## 61 轻松上手多线程之`QMutex`类

### 61.1 多线程的致命缺陷

`QThreadPool`类看似是完美的多线程用法，功能强大、用法简单，但笔者在这里要泼一盆冷水：示例中的用法存在致命缺陷！

先看下面的代码：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QPushButton
)
from PySide6.QtCore import QThreadPool
import time

app = QApplication()
window = QWidget(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)
button = QPushButton(
    'do something',
    window
)


var = 0
def set_var():
    global var
    time.sleep(2)
    var+=1
    time.sleep(2)
    print(var)
        
p = QThreadPool(
    maxThreadCount=3,
)

button.clicked.connect(
    lambda :p.start(set_var)
)

window.show()
app.exec()
```

笔者定义了一个全局变量，让其他线程分别给这个全局变量加一。代码看上去没有问题，实际运行时也没有报错。但是，如果2秒内连续点击三次，就会看到下面的诡异结果：

```python
3
3
3
```

有一定基础且熟悉代码的读者肯定会反驳，2秒内连续点击三次，等第一次点击对应的操作开始输出前，所有的加一操作已经执行完毕，自然每次输出的结果都是一样的。最后输出的结果确实是点击三次之后对应的`3`，根本不诡异。

虽然从全局看，最终结果确实应该如此，但对于单个线程而言，这个过程就有点诡异了：`var`在线程开始执行时是初始值`0`，执行完加一操作之后应该是`1`，但在最后输出到终端前，全局变量被其他线程修改，最后变成了`3`。

这么一来，对于多个线程同时访问、修改同一变量的情况，中间过程会变得混乱。

只是这样看代码还不太好理解这个问题的严重性，那就允许笔者使用实际的场景类比一下。

购买车票时，车票的余票就是那个全局变量，每个线程相当于一个购买车票的人。若是买票者买票时看到余票为`1`，满心欢喜地下单订票，结果最后出票时却被告知余票为`-2`，恐怕除了唯一出票成功的幸运儿之外，其他人都要欲哭无泪了。

因此，多线程同时访问、修改同一资源时的同步问题，似乎成了多线程的致命缺陷。

### 61.2 互斥锁——治病的灵丹妙药

针对多线程同时访问、修改同一资源时的同步问题，并非无药可治，假如访问、修改同一资源时限制其他线程同时访问、修改，这个问题也就引刃而解了。

在计算机领域，一个线程访问资源时，不允许其他线程访问的机制叫做互斥。对于多线程，通常会有一个类似锁一样的存在，用于实现互斥机制，这个锁就叫互斥锁。

对于上一节中存在缺陷的示例，可以通过简单的全局变量实现互斥锁，但不推荐这样用：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QPushButton
)
from PySide6.QtCore import QThreadPool
import time

app = QApplication()
window = QWidget(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)
button = QPushButton(
    'do something',
    window
)


var = 0
var_ing = False
def set_var():
    global var,var_ing
    time.sleep(2)
    while var_ing:
        ...
    var_ing = True
    var+=1
    time.sleep(2)
    print(var)
    var_ing = False
        
p = QThreadPool(
    maxThreadCount=3,
)

button.clicked.connect(
    lambda :p.start(set_var)
)

window.show()
app.exec()
```

当线程访问资源时，将另一个布尔类型的全局变量设置为`True`，告诉其他线程当前线程正在使用资源。当线程不使用该资源，则将全局变量设置为`False`，其他就知道没有线程在使用该资源，可以放心使用。相应的，每个线程在使用资源之前，需要检查该全局变量，避免同时使用。

于是，对于同样的2秒内连续点击三次，虽然等待时间会变长，结果就没那么诡异了。

读者可以运行上面的代码，验证结果。

### 61.3 `QMutex`类——PySide6的互斥锁

相关文档：https://doc.qt.io/qtforpython-6/PySide6/QtCore/QMutex.html

上一节之所以不推荐看似简单的互斥锁实现，是因为PySide6提供了更好用、更完善、更优雅的互斥锁——`QMutex`类。

实例化之后，只需在访问不允许多线程同时访问的资源前获取该互斥锁，当前就会自动检查是否存在其他线程已经获取互斥锁。

如果没有，则获取该互斥锁，阻止其他线程获取。这样的话，其他线程就只能在当前线程释放互斥锁之后获取。

相应的，如果其他线程已经获取了互斥锁，当前线程只能在其他线程释放互斥锁之后获取。

在实际代码中，一般使用`QMutex`类的以下方法获取、释放互斥锁：

- `lock`方法，锁上互斥锁，即当前线程获取互斥锁。
- `unlock`方法，解锁互斥锁，即释放互斥锁。
- `tryLock`方法，尝试锁上互斥锁，返回上锁结果，但等待超时之后放弃上锁。
- `try_lock`方法，尝试锁上互斥锁，返回上锁结果，但无等待超时。

示例如下：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QPushButton
)
from PySide6.QtCore import QThreadPool,QMutex
import time

app = QApplication()
window = QWidget(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)
button = QPushButton(
    'do something',
    window
)


var = 0
var_ing = QMutex()
def set_var():
    global var
    time.sleep(2)
    var_ing.lock()
    var+=1
    time.sleep(2)
    print(var)
    var_ing.unlock()
        
p = QThreadPool(
    maxThreadCount=3,
)

button.clicked.connect(
    lambda :p.start(set_var)
)

window.show()
app.exec()
```

相比之下，代码看上去清晰不少。

### 61.4 `QMutexLocker`类——优雅使用互斥锁

访问资源前获取互斥锁、不使用资源后及时释放互斥锁，这是使用互斥锁的基本原则。

但是，每次获取、释放都要单独调用对应的方法，难免会忘记，这就会导致使用多线程时出现问题。

不过，这个小小的不方便并不是没有解决办法，PySide6提供了一个包装类——`QMutexLocker`类，可以将`QMutex`类实例转换为`QMutexLocker`类实例，额外提供了上下文协议支持。使用`with`进入上下文时会自动获取`QMutex`类实例对应的互斥锁，离开上下文时自动释放，无需手动操作。

因此，上一节的示例可以这样写：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QPushButton
)
from PySide6.QtCore import QThreadPool,QMutex,QMutexLocker
import time

app = QApplication()
window = QWidget(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)
button = QPushButton(
    'do something',
    window
)

var = 0
var_ing = QMutex()
def set_var():
    global var
    time.sleep(2)
    with QMutexLocker(var_ing):
        var+=1
        time.sleep(2)
        print(var)
        
p = QThreadPool(
    maxThreadCount=3,
)

button.clicked.connect(
    lambda :p.start(set_var)
)

window.show()
app.exec()
```

相比之下，代码更清晰了。

### 61.5 `QWaitCondition`类——配合互斥锁实现线程休眠

相关文档：https://doc.qt.io/qtforpython-6/PySide6/QtCore/QWaitCondition.html

前面介绍多线程都是通过`time.sleep`方法模拟耗时操作，是因为线程一旦启动就会自动执行，不延长执行时间的话，看不出多线程的效果。

可是，有些操作的耗时并没有那么明显，如果想要使用多线程运行，并且希望这些线程一开始先暂停，等需要的时候再启动，那就只能使用`QWaitCondition`类了。

`QWaitCondition`类的`wait`方法，可以让线程进入休眠状态，只有调用`wakeOne`方法或者`wakeAll`方法才能将线程唤醒。

`wait`方法必须接收一个`QMutex`类的参数（`QMutexLocker`类不行，但其`qmutex`方法返回的对象可以），而且该参数必须是已经获取的互斥锁（即上锁状态的互斥锁）。因为在线程休眠期间，需要通过互斥锁释放被当前线程“占用”的资源，同时线程管理器也要通过互斥锁实现完善的休眠唤醒机制。

所以，去掉示例中所有的`time.sleep`方法之后，有了`QWaitCondition`类的加持，`QThreadPool`类的示例变成一个真正可以按需启动的线程池：

```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget,
    QPushButton
)
from PySide6.QtCore import QThreadPool,QMutex,QMutexLocker,QWaitCondition

app = QApplication()
window = QWidget(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)
button = QPushButton(
    'do something',
    window
)

var = 0
var_ing = QMutex()
c = QWaitCondition()
def set_var():
    global var
    with QMutexLocker(var_ing):
        c.wait(var_ing)
        var+=1
        print(var)
        
p = QThreadPool(
    maxThreadCount=3,
)

button.clicked.connect(
    lambda :p.start(set_var)
)


button2 = QPushButton(
    'wake one',
    window
)
button2.move(
    0,30
)
button2.clicked.connect(
    c.wakeOne
)

# 在关闭窗口时唤醒所有休眠的线程，否则无法正常退出程序
window.closeEvent = lambda e:c.wakeAll()
window.show()
app.exec()
```

`QWaitCondition`类和互斥锁的用法类似，只需创建一个实例即可，在线程需要休眠的位置（互斥锁必须已经上锁）调用`wait`方法。

注意，如果退出程序时有线程处于休眠状态，则无法退出程序。因此，在退出程序前，务必**唤醒**所有休眠的线程。

## 62 QML基础——准备

在介绍具体语法之前，本章先复习一下相关基础，做一些准备工作。

### 62.1 QtQuick控件和QML

> 不同于直接使用Python语法导入、使用的QWidgets控件，QtQuick控件（QML控件）只能使用QML语法导入、使用。

上面这句话涉及几个概念，直接解释不太好理解，那就重点解释一下这几个概念的含义。

**QWidgets程序**就是之前学习过程中使用Python语法导入、使用控件的PySide6程序。QWidgets程序中导入、使用的控件，就是**QWidgets控件**。

与QWidgets控件不同的是，**QtQuick控件**只能使用QML语法导入、使用，因此，QtQuick控件也可以叫做**QML控件**。后续学习相关知识时，QML控件、QML中的控件，都是指QtQuick控件。

**QML**是QtQuick程序专用的编程语言，其语法类似JSON和CSS，用于描述QtQuick程序的界面。QML写入文件的话，就成了**QML文件**（通常后缀为`.qml`），和QWidgets程序的UI文件作用类似，可以看作是QtQuick程序的“UI文件”。QML也可以直接以字符串形式使用，就成了**QML字符串**。QML字符串与QML文件的内容效果相同，只是使用方式有所区别。

程序类的继承关系为：`QCoreApplication -> QGuiApplication -> QApplication`。虽然狭义上的**QtQuick程序**是程序类实例为`QGuiApplication`类实例的PySide6程序，但QtWidgets程序（程序类实例为`QApplication`类实例的PySide6程序）支持QtQuick程序的大部分功能（部分功能的用法不一样），所以QtWidgets程序同样可以使用QML。

### 62.2 使用QML的方法——`QQmlApplicationEngine`控件

如果通过`QQmlApplicationEngine`控件（使用`from PySide6.QtQml import QQmlApplicationEngine`导入）使用QML，则QML文件（字符串）中需要创建主窗口。

QML文件（字符串）内容如下：

```json
import QtQuick
import QtQuick.Controls

Window {
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    Rectangle {
        anchors.fill: parent
        color: 'green'
        Button {
            text: 'Hello World'
            palette.buttonText: 'black'
            anchors.centerIn: parent
        }
    }
}
```

第5行的`Window`就是创建的主窗口。

如果是使用QML文件，方法很简单，只需使用`load`方法加载即可 ：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

engine = QQmlApplicationEngine()
engine.load('main.qml')

app.exec()
```

![2027_62.2_1](pyside6_pro.assets/2027_62.2_1.png)

但需要注意，如果QML文件不存在、路径错误，上面的代码不会自动退出。

如果是使用QML字符串，可以借助`QQmlComponent`控件：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine
from PySide6.QtQml import QQmlComponent

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls

Window {
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    Rectangle {
        anchors.fill: parent
        color: 'green'
        Button {
            text: 'Hello World'
            palette.buttonText: 'black'
            anchors.centerIn: parent
        }
    }
}
'''
engine = QQmlApplicationEngine()
component = QQmlComponent(engine)
component.setData(
    qml_string.encode(),
    ''
)
component.create()

app.exec()
```

也可以直接使用`loadData`方法：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls

Window {
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    Rectangle {
        anchors.fill: parent
        color: 'green'
        Button {
            text: 'Hello World'
            palette.buttonText: 'black'
            anchors.centerIn: parent
        }
    }
}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

app.exec()
```

注意，使用QML的控件必须赋值给变量，用于保持引用，且分步调用方法，否则会出现异常。

### 62.3 使用QML的方法——`QQuickView`控件

如果通过`QQuickView`控件（使用`from PySide6.QtQuick import QQuickView`导入）使用QML，`QQuickView`控件就是主窗口，则QML文件（字符串）中不能创建主窗口。

QML文件（字符串）内容如下：

```json
import QtQuick
import QtQuick.Controls

Rectangle {
    anchors.fill: parent
    color: 'green'
    Button {
        text: 'Hello World'
        palette.buttonText: 'black'
        anchors.centerIn: parent
    }
}
```

如果是使用QML文件，方法很简单，在创建`QQuickView`控件传入QML文件路径即可，也可以使用`setSource`方法：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQuick import QQuickView

app = QGuiApplication()
view = QQuickView('main.qml')
#view.setSource('main.qml')

# 必须在加载完QML文件之后调整窗口大小标题
view.resize(400,300)
view.setTitle('易森-PySide6')
view.show()

app.exec()
```

如果是使用QML字符串，则要借助`QQmlComponent`控件，过程比较复杂，这里仅提供示例：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQuick import QQuickView
from PySide6.QtQml import QQmlComponent

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls

Rectangle {
    anchors.fill: parent
    color: 'green'
    Button {
        text: 'Hello World'
        palette.buttonText: 'black'
        anchors.centerIn: parent
    }
}
'''
view = QQuickView()

# 使用view的engine创建component
component = QQmlComponent(view.engine())
# 给component加载qml字符串
component.setData(
    qml_string.encode(),
    ''
)
# 让view的根内容变成component，并将实际内容变为component的生成内容
view.setContent(
    '',
    component,
    component.create()
)

# 必须在加载完QML文件之后调整窗口大小标题
view.resize(400,300)
view.setTitle('易森-PySide6')
view.show()

app.exec()
```

### 62.4 使用QML的方法——`QQuickWidget`控件

`QQuickWidget`控件（使用`from PySide6.QtQuickWidgets import QQuickWidget`导入）可以看作`QQuickView`控件的平替，效果相同，QML文件（字符串）中同样不能创建主窗口。

QML文件（字符串）内容如下：

```json
import QtQuick
import QtQuick.Controls

Rectangle {
    anchors.fill: parent
    color: 'green'
    Button {
        text: 'Hello World'
        palette.buttonText: 'black'
        anchors.centerIn: parent
    }
}
```

说是平替，但`QQuickWidget`控件不能直接代替`QQuickView`控件，有些地方还是要改一下：

- 程序类只能是`QApplication`。因为`QQuickWidget`控件继承自`QWidget`控件，因此只能在QWidgets程序中使用。
- 部分方法与`QQuickWidget`控件不同。比如，`QWidget`控件修改窗口标题的方法是`setWindowTitle`方法。

这样的话，使用QML文件的示例只需很小的改动：

```python
from PySide6.QtWidgets import QApplication
from PySide6.QtQuickWidgets import QQuickWidget

# 应用程序类不一样
app = QApplication()
view = QQuickWidget('main.qml')
#view.setSource('main.qml')

# 必须在加载完QML文件之后调整窗口大小标题
view.resize(400,300)
# 修改窗口标题的方法不一样
view.setWindowTitle('易森-PySide6')
view.show()

app.exec()
```

使用QML字符串的改动也一样：

```python
from PySide6.QtWidgets import QApplication
from PySide6.QtQuickWidgets import QQuickWidget
from PySide6.QtQml import QQmlComponent

# 应用程序类不一样
app = QApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls

Rectangle {
    anchors.fill: parent
    color: 'green'
    Button {
        text: 'Hello World'
        palette.buttonText: 'black'
        anchors.centerIn: parent
    }
}
'''
view = QQuickWidget()

# 使用view的engine创建component
component = QQmlComponent(view.engine())
# 给component加载qml字符串
component.setData(
    qml_string.encode(),
    ''
)
# 让view的根内容变成component，并将实际内容变为component的生成内容
view.setContent(
    '',
    component,
    component.create()
)

# 必须在加载完QML文件之后调整窗口大小标题
view.resize(400,300)
# 修改窗口标题的方法不一样
view.setWindowTitle('易森-PySide6')
view.show()

app.exec()
```

`QQuickView`控件可以使用QML，为何还会存在`QQuickWidget`控件？

这是因为`QQuickWidget`控件继承自`QWidget`控件，可以将QML控件嵌入到QtWidgets程序中，而不像`QQuickView`控件只是一个独立的窗口，只能显示QML控件。

当然，看似`QQuickWidget`控件兼容性更好、功能更强，但`QQuickWidget`控件也不是完美的。同样因为`QQuickWidget`控件继承自`QWidget`控件，渲染QML控件需要额外的性能，因此性能表现上不及`QQuickView`控件。

读者在实际使用时，可以自行取舍。

### 62.5 小技巧——减小QML文件（字符串）的大小

QML的缩进只是为了方便阅读，加上分号之后就能去掉用于缩进的空格、换行，可以减小QML文件（字符串）的大小：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''import QtQuick;import QtQuick.Controls;Window {visible: true;title: '易森-PySide6';width: 400;height: 300;Rectangle {anchors.fill: parent;color: 'green';Button {text: 'Hello World';palette.buttonText: 'black';anchors.centerIn: parent;}}}'''
engine = QQmlApplicationEngine()
#engine.load('main.qml')
engine.loadData(qml_string.encode('utf-8'))

app.exec()
```

### 62.5 小技巧——检查QML文件（字符串）的错误

前面说过，如果QML文件不存在、路径错误，程序不会自动退出。检查文件是否存在倒还好说，Python中的方法有很多。但是，如果QML文件（字符串）存在错误，Python代码不会上报异常，程序同样不会自动退出，这个就不太好解决。

因此，为了避免这种异常，建议在代码中（运行`app.exec()`之前）增加检查QML字符串错误的相关代码：

```python
# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()
```

其中的`engine`可以是`QQmlApplicationEngine`控件，也可以是`QQuickView`控件、`QQuickWidget`控件的`engine`控件属性。

至于QML文件，则额外添加一个读取QML文件的过程：

```python
# 检查QML文件是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
with open('main.qml') as f:
    comp.setData(
        ''.join(f.readlines()).encode(),
        ''
    )
if comp.isError():
    sys.exit()
```

### 62.6 总结

前面介绍了三种使用QML文件（字符串）的控件，综合对比使用难度之后，笔者决定在后续示例中优先通过`QQmlApplicationEngine`控件使用QML字符串，理由如下：

- `QQmlApplicationEngine`控件的窗口内容完全由QML字符串定义，代码简洁。
- 使用QML字符串的话，可以实现单个Python文件直接运行。

当然，可能会存在需要通过`QQuickView`控件、`QQuickWidget`控件使用QML文件（字符串）的情况，或者读者更倾向于另外两种控件、QML文件，笔者也会在适当的时候介绍相关示例，并非局限一种方法，笔者的选择也只是出于简洁、方便的需求。

## 63 QML基础——语法

### 63.1 导入QML模块

相关文档：https://doc.qt.io/qt-6/zh/qtqml-syntax-imports.html

先看QML字符串：

```json
import QtQuick
import QtQuick.Controls

Window {
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    Rectangle {
        anchors.fill: parent
        color: 'green'
        Button {
            text: 'Hello World'
            palette.buttonText: 'black'
            anchors.centerIn: parent
        }
    }
}
```

熟悉Python的读者肯定下意识以为前三行和Python的导入一样，其实不然。和Python类似，QML中，想要使用相关控件、功能，需要先导入QML模块。虽然用的`import`这个关键字，但QML的导入语法不是Python的导入语法，其语法规则如下：

```json
import <ModuleIdentifier> [<Version.Number>] [as <Qualifier>]
```

`<ModuleIdentifier>`是模块名，不可省略。

`<Version.Number>`是模块版本，可以省略。版本号可以包含主要版本号、次要版本号（比如`2.11`），也可以只有主要版本号（比如`2`）。如果只有主要版本号，相当于使用次要版本号最新的版本。

`as <Qualifier>`用于定义模块别名，适用于模块名重复的情况，按需使用。注意，模块别名必须以大写字母开头。

不同于Python中导入模块之后，想要使用模块提供的功能，还要带上模块名，QML中导入QML模块之后，如果没有模块别名，可以直接使用模块提供的所有功能；若是有别名，则必须采用`{别名}.{功能}`的格式。

QML字符串示例如下：

```json
import QtQuick 2 as Q
import QtQuick.Controls as C

Q.Window {
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    Q.Rectangle {
        anchors.fill: parent
        color: 'green'
        C.Button {
            text: 'Hello World'
            palette.buttonText: 'black'
            anchors.centerIn: parent
        }
    }
}
```

完整示例如下：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick 2 as Q
import QtQuick.Controls as C

Q.Window {
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    Q.Rectangle {
        anchors.fill: parent
        color: 'green'
        C.Button {
            text: 'Hello World'
            palette.buttonText: 'black'
            anchors.centerIn: parent
        }
    }
}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

除了导入QML模块，QML中的导入语法还支持导入QML目录、JavaScript资源，相关用法将在后续涉及时介绍，这里不做展开。

### 63.2 创建对象

还是先看QML字符串：

```json
import QtQuick
import QtQuick.Controls

Window {
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    Rectangle {
        anchors.fill: parent
        color: 'green'
        Button {
            text: 'Hello World'
            palette.buttonText: 'black'
            anchors.centerIn: parent
        }
    }
}
```

导入模块之后，就是使用模块提供的功能。对于QtQuick程序而言，不管是控件还是形状，都是对象。就和控件通过明确的父子关系定义了一棵控件树一样，QML中的对象也有类似的对象树。对象之间的父子关系，就是通过是否包含来体现。

创建对象的语法很简单，类似CSS，只是QML中的格式是这样的：

```json
对象 {
    属性: 属性值
}
```

在具体示例中，创建窗口的话，是这样的：

```json
Window {
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
}
```

想要在窗口中添加控件（创建子对象），直接与其属性并列即可：

```json
Window {
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    Rectangle {
        anchors.fill: parent
        color: 'green'
    }
}
```

### 63.3 注释

QML中使用的功能简单易懂倒还好，若是功能复杂、经常修改，就需要添加注释，辅助说明。

在QML中，有两种注释方式：

- 单行注释：以`//`开头，至换行之前的部分。
- 多行注释：以`/*`开头，以`*/`结尾，二者之间的部分。

示例如下：

```json
import QtQuick
import QtQuick.Controls
/*
这里是多行注释，
一时想不出写点什么。
*/
Window {
    visible: true
    title: '易森-PySide6'//窗口的标题
    width: 400
    height: 300
    Rectangle {
        anchors.fill: parent
        color: 'green'
        Button {
            text: 'Hello World'
            palette.buttonText: 'black'
            anchors.centerIn: parent
        }
    }
}
```

注意，如果为了减小QML文件（字符串）的大小而去掉换行、空格，单行注释则会导致`//`之后的所有QML代码失效。因此，在这种情况下，需要将单行注释改为多行注释。

## 64 QML基础——定位

### 64.0 前言

相关文档：https://doc.qt.io/qt-6/zh/qtquick-positioning-topic.html

控件不能简单堆砌，需要用合适的方式找到合适的位置，才能更好发挥出控件的作用。

之前的示例中，直接给出了配置好的完整QML代码。为了更好理解定位，本节将去掉一些配置和控件，让代码更清晰一些：

```json
import QtQuick

Window {
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    Rectangle {
        width: 200
        height: 100
        color: 'green'
    }
}
```

完整代码如下：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick

Window {
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    Rectangle {
        width: 200
        height: 100
        color: 'green'
    }
}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_64.0_1](pyside6_pro.assets/2027_64.0_1.png)

示例中只有一个绿色的矩形，但没用任何定位方法。接下来，将以上述示例为基础，介绍四种定位方法：坐标定位、锚点定位、排列定位、布局定位。

### 64.1 坐标定位

顾名思义，坐标定位就是在坐标系中，使用具体坐标确定控件的位置。

不管是窗口还是控件，其左上角都是坐标原点，向右为X轴正方向，向下为Y轴正方向。因此，可以使用坐标值（`x`属性、`y`属性）表示子对象相对父对象的位置：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick

Window {
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    Rectangle {
        x: 100
        y: 50
        width: 200
        height: 100
        color: 'green'
        Rectangle {
            x: 20
            y: 10
            width: 100
            height: 50
            color: 'red'
        }
    }
}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_64.1_1](pyside6_pro.assets/2027_64.1_1.png)

### 64.2 锚点定位

坐标定位简单、直接、自由，但缺乏弹性，有时候想准确对齐时，还要单独计算坐标，比较麻烦。

因此，使用锚点定位，可以让对齐的操作更简单。

这里先说一下什么是锚点，以下图为例：

![2027_64.2_1](pyside6_pro.assets/2027_64.2_1.png)

一个对象的边界是矩形（如果对象的形状不是矩形，则过四个方向的极限坐标做坐标轴的平行线，最终围成正好覆盖对象的矩形，算作对象的边界），则矩形的四个边和两个方向的对称轴，一共六条线，就是对象的锚点，其名称如图所示。

锚点定位，就是让子对象的锚点与特定对象的锚点重合。注意，锚点定位仅支持直接父对象、兄弟对象，且只能是相同方向的锚点（水平的锚点不能与垂直的锚点对齐）。

锚点定位的语法如下：

```json
anchors.{锚点}: {目标ID}.{目标的锚点}
```

特别的，`parent`表示直接父对象。

因此，如果想要让子对象与父对象中心对齐，需要这样写：

```json
anchors.verticalCenter: parent.verticalCenter
anchors.horizontalCenter: parent.horizontalCenter
```

完整示例如下：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick

Window {
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    Rectangle {
        x: 100
        y: 50
        width: 200
        height: 100
        color: 'green'
        Rectangle {
            anchors.verticalCenter: parent.verticalCenter
            anchors.horizontalCenter: parent.horizontalCenter
            width: 100
            height: 50
            color: 'red'
        }
    }
}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_64.2_2](pyside6_pro.assets/2027_64.2_2.png)

### 64.3 排列定位

排列定位类似于布局，但不是QML中的布局，因为布局是单独的QML模块。可用的排列定位参见下表：

| 排列定位                                                    | 含义                             |
| ----------------------------------------------------------- | -------------------------------- |
| [Column](https://doc.qt.io/qt-6/zh/qml-qtquick-column.html) | 将子对象排列成一列               |
| [Flow](https://doc.qt.io/qt-6/zh/qml-qtquick-flow.html)     | 将子对象并排排列，必要时自动换行 |
| [Grid](https://doc.qt.io/qt-6/zh/qml-qtquick-grid.html)     | 将子对象以网格形式排列           |
| [Row](https://doc.qt.io/qt-6/zh/qml-qtquick-row.html)       | 将子对象排列成行                 |

使用排列定位的方式很简单，就和使用普通对象一样，当作容器使用即可：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick

Window {
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    Row {
        x: 100
        y: 100
        Rectangle {
            width: 100
            height: 50
            color: 'green'
        }
        Rectangle {
            width: 100
            height: 50
            color: 'red'
        }
    }
}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_64.3_1](pyside6_pro.assets/2027_64.3_1.png)

### 64.4 布局定位

布局定位用法与排列定位相同，效果与排列定位类似，只不够布局定位用到的功能来自于`QtQuick.Layouts`模块（QML模块），使用时需要导入该模块。可用的布局参见下表：

| 布局                                                         | 效果                     |
| ------------------------------------------------------------ | ------------------------ |
| [ColumnLayout](https://doc.qt.io/qt-6/zh/qml-qtquick-layouts-columnlayout.html) | 排成一列                 |
| [GridLayout](https://doc.qt.io/qt-6/zh/qml-qtquick-layouts-gridlayout.html) | 网格布局                 |
| [RowLayout](https://doc.qt.io/qt-6/zh/qml-qtquick-layouts-rowlayout.html) | 排成一列                 |
| [StackLayout](https://doc.qt.io/qt-6/zh/qml-qtquick-layouts-stacklayout.html) | 堆栈，只显示最上面的内容 |

不同于排列定位不调整子对象的宽度、高度，布局定位可以影响子对象的宽度、高度，比如让子对象始终填满布局：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Layouts

Window {
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    RowLayout {
        x: 100
        y: 100
        spacing: 0
        width: 200
        height: 100
        Rectangle {
            Layout.fillWidth: true
            Layout.fillHeight: true
            color: 'green'
        }
        Rectangle {
            Layout.fillWidth: true
            Layout.fillHeight: true
            color: 'red'
        }
    }
}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_64.4_1](pyside6_pro.assets/2027_64.4_1.png)

## 65 QML基础——文档（以`QtQuick`模块为例）

`QtQuick`模块提供了非常多的对象（功能），全部都讲不太现实。本章就以具体对象为例，介绍一下查阅文档的方法，以及对象的基础知识，更多对象的学习就交给读者自己或者后续的章节。

### 65.0 如何查阅文档

相关文档：https://doc.qt.io/qt-6/zh/qtquick-qmlmodule.html

访问上面相关文档的链接，可以看到如下内容：

![2027_65.0_1](pyside6_pro.assets/2027_65.0_1.png)

当前页面的下面就有该模块提供的对象，右侧的目录取决于具体模块，其他模块不一定相同。

子模块可以看作独立的模块，因为使用子模块也要单独导入一次，仅少数子模块会被默认导入。

向下滑动，可以看到模块提供的对象以表格形式呈现：

![2027_65.0_2](pyside6_pro.assets/2027_65.0_2.png)

点击对象对应的超链接（绿色文字），即可跳转到该对象的详细文档。以`Rectangle`对象为例（`ctrl+f`键搜索），点击之后可以看到如下内容：

![2027_65.0_3](pyside6_pro.assets/2027_65.0_3.png)

和模块页面类似，右边有目录，中间展示具体内容。

大多数情况下，遵循上述的查询路径，可以很快找到所使用对象的官方文档。当然，文档是机器翻译，更新也可能不及时，部分术语存在偏差，示例代码也不一定完整，具体用法还要以英文原文和实际运行结果为准。

### 65.1 属性、子属性

相关文档：https://doc.qt.io/qt-6/zh/qml-qtquick-rectangle.html

一个对象最常用的就是属性，以`Rectangle`对象为例：

![2027_65.1_1](pyside6_pro.assets/2027_65.1_1.png)

可以看到，`Rectangle`对象提供的属性不多，也都比较直观，但从格式看明显分成了两类：

- 只有一个属性名。
- 一个属性名有子属性，同时子属性的名字中带有英文句号。

只有一个属性名的属性用起来很简单，直接设置属性即可：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick

Window {
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    Rectangle {
        x: 100
        y: 100
        width: 100
        height: 50
        color: 'green'
    }

}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

不过，带有子属性的属性，就让人有点摸不着头脑。

简单来说，带有子属性的属性，有两种表示方法：

1. 类似对象树的格式。父属性按对象处理，子属性按属性处理，子属性的属性名是去掉英文句号及其前面的部分。
2. 直接使用带英文句号的子属性。这种用法简单直接，**推荐**使用。

表示方法1的示例如下：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick

Window {
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    Rectangle {
        x: 100
        y: 100
        width: 100
        height: 50
        color: 'green'
        border {
            color: 'red'
            width: 2
        }
    }

}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

表示方法2的示例如下：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick

Window {
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    Rectangle {
        x: 100
        y: 100
        width: 100
        height: 50
        color: 'green'
        border.color: 'red'
        border.width: 2
    }

}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_65.1_2](pyside6_pro.assets/2027_65.1_2.png)

### 65.2 关联属性

相关文档：https://doc.qt.io/qt-6/zh/qml-qtquick-window.html

`Rectangle`对象的属性简单，只是子属性有两种表达方式，稍微有点难度。不过，有的对象还有一种关联属性，这种属性的用法稍微有点特殊。

以`Window`对象为例，访问相关文档，可以看到其支持的属性、关联属性如下：

![2027_65.2_1](pyside6_pro.assets/2027_65.2_1.png)

为了更好理解关联属性的用法，先看一下普通属性在子对象中怎么用。

以下为基础模板，后面的修改都是基于以下代码：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick

Window {
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    Rectangle {
        x: 100
        y: 100
        width: 100
        height: 50
        color: 'green'
    }

}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_65.2_2](pyside6_pro.assets/2027_65.2_2.png)

假如，想要设定矩形的颜色在默认时为绿色，在特定条件时为红色，那就要用到三元表达式——`逻辑判断?值1:值2`（用法同C语言的同名三元表达式）。

很显然，只需将矩形的`color`属性的值改成三元表达式即可实现。

情况1，特定条件为窗口激活。窗口激活的情况可以通过`Window`对象的`active`属性判断，而`Rectangle`对象**没有同名属性**。因此，可以直接使用`active`属性作为判断条件：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick

Window {
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    Rectangle {
        x: 100
        y: 100
        width: 100
        height: 50
        //满足特定条件时矩形为红色
        color: active?'red':'green'
    }

}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_65.2_3](pyside6_pro.assets/2027_65.2_3.png)

情况2，特定条件为窗口宽度大于400。窗口宽度对应`Window`对象的`width`属性，`Rectangle`对象同样有该属性，因此不能直接使用该属性名，需要一个可以明确为`Window`对象`width`属性的表达。因为`Rectangle`对象的**直接父对象**就是`Window`对象，所以，可以通过`parent`这个特殊的对象访问`Window`对象：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick

Window {
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    Rectangle {
        x: 100
        y: 100
        width: 100
        height: 50
        //满足特定条件时矩形为红色
        color: parent.width>400?'red':'green'
    }

}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_65.2_4](pyside6_pro.assets/2027_65.2_4.png)

情况2，特定条件为窗口宽度大于400，但目标矩形的**直接父对象**不是`Window`对象。

此时代码如下：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick

Window {
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    Rectangle {
        x: 100
        y: 100
        width: 150
        height: 100
        color: 'yellow'
        Rectangle {
            x: 10
            y: 20
            width: 100
            height: 50
            //满足特定条件时矩形为红色
            color: parent.width>400?'red':'green'
        }
    }
}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_65.2_5](pyside6_pro.assets/2027_65.2_5.png)

绿色矩形的直接父对象变成了黄色矩形，因此`parent`对象不是`Window`对象，想要判断窗口宽度的话，需要采用其他方法。

QML中，每个对象都有`id`属性，表示每个对象的ID。ID具有唯一性，并且可以直接通过**ID**访问任意对象。

这样的话，就可以使用ID代替`Window`对象：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick

Window {
    //指定窗口的ID
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    Rectangle {
        x: 100
        y: 100
        width: 150
        height: 100
        color: 'yellow'
        Rectangle {
            x: 10
            y: 20
            width: 100
            height: 50
            //满足特定条件时矩形为红色
            color: w.width>400?'red':'green'
        }
    }
}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_65.2_6](pyside6_pro.assets/2027_65.2_6.png)

到这里为止，还只是普通属性的用法，那么，关联属性有什么特殊之处？

如上个示例所写，想要准确判断窗口宽度且不受层级影响，似乎只能通过ID访问。但是，`Window`对象的**关联属性**中也有`width`属性，因此，可以直接使用`Window.width`访问窗口宽度，**无需**`Window`对象的**ID**：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick

Window {
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    Rectangle {
        x: 100
        y: 100
        width: 150
        height: 100
        color: 'yellow'
        Rectangle {
            x: 10
            y: 20
            width: 100
            height: 50
            //满足特定条件时矩形为红色
            color: Window.width>400?'red':'green'
        }
    }
}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

如果将ID比作Python中类的实例，通过ID访问的属性就是实例属性，无需ID即可访问的关联属性就是类属性。

除了堪比Python中类属性的便捷，关联属性还**支持信号**（大部分支持，但也存在不支持的关联属性），可以使用类似`Window.onWidthChanged`的格式定义属性值变化信号的响应操作：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick

Window {
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    Rectangle {
        x: 100
        y: 100
        width: 150
        height: 100
        color: 'yellow'
        Rectangle {
            x: 10
            y: 20
            width: 100
            height: 50
            //满足特定条件时矩形为红色
            color: Window.width>400?'red':'green'
        }
        Window.onWidthChanged:console.log("窗口宽度为：",Window.width)
    }
}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_65.2_7](pyside6_pro.assets/2027_65.2_7.png)

### 65.3 信号

相关文档：https://doc.qt.io/qt-6/zh/qml-qtquick-window.html

上一节提到了信号，这一节正好看一下如何。

以`Window`对象为例，支持的信号如下：

![2027_65.3_1](pyside6_pro.assets/2027_65.3_1.png)

有两种使用信号的方式：

1. 定义信号的响应操作。
2. 将信号与槽连接。

定义信号的响应操作，有以下要求：

- 只能在对象内部定义。
- 定义时的属性名为“on{大驼峰写法的信号名}”。比如，定义`closing`信号的响应操作，需要设置`onClosing`属性的值。

示例如下：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick

Window {
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    //只能在对象内部定义响应操作
    onClosing:(e) => console.log(e)
    Rectangle {
        x: 100
        y: 100
        width: 100
        height: 50
        color: 'green'
    }
}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

这样的话，关闭窗口就能在终端看到输出：

```python
qml: QQuickCloseEvent(0x7fca4db390)
```

信号只能连接可执行对象，因此需要先定义函数或者传入lambda表达式（JavaScript的箭头函数）：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    //先定义函数
    function onClose(e) {
        console.log(e)
    }
    //通过onCompleted执行连接操作
    Component.onCompleted: w.closing.connect(onClose)
    //直接连接lambda表达式
    //Component.onCompleted: w.closing.connect((e) => console.log(e))
    Rectangle {
        x: 100
        y: 100
        width: 100
        height: 50
        color: 'green'
    }
}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

注意，QML是声明式语言，对于信号连接这种过程式操作，需要通过响应操作间接执行。因此，在下面的示例中，如果不点击按钮，关闭窗口时，终端不会有相关输出：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'
    Button {
        x: 100
        y: 100
        width: 100
        height: 50
        palette.buttonText: 'black'
        text: '连接信号'
        onClicked: w.closing.connect((e) => console.log(e))
    }
}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_65.3_2](pyside6_pro.assets/2027_65.3_2.png)

### 65.4 方法

相关文档：

- https://doc.qt.io/qt-6/zh/qml-qtquick-window.html
- https://doc.qt.io/qt-6/zh/qml-qtquick-controls-button.html

以`Window`对象为例，其支持的方法如下：

![2027_65.4_1](pyside6_pro.assets/2027_65.4_1.png)

对象支持的方法只能通过ID调用：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'
    Button {
        x: 100
        y: 100
        width: 100
        height: 50
        palette.buttonText: 'black'
        text: '关闭窗口'
        onClicked:w.close()
    }
}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_65.4_2](pyside6_pro.assets/2027_65.4_2.png)

点击按钮即可关闭窗口。

## 66 QML控件——初识控件（以`QtQuick.Controls`模块的`Button`控件为例）

### 66.0 前言

上一章虽然是以`QtQuick`模块为例，但还是用了`QtQuick.Controls`模块提供的QML控件。

之前笔者说QML模块时，说的是模块提供的功能、对象，但这里说`QtQuick.Controls`模块，却用的是“提供的QML控件”。恰如模块名，`QtQuick.Controls`模块表明该模块就是控件（常用的QML控件）的合集。可以说，`QtQuick.Controls`模块对于QtQuick程序，相当于`PySide6.QtWidgets`模块对于QWidgets程序。

因此，本章就以其中的`Button`控件为例，了解一下QML控件的用法。

### 66.1 控件的属性不简单

相关文档：

- https://doc.qt.io/qt-6/zh/qml-qtquick-controls-button.html
- https://doc.qt.io/qt-6/zh/qml-qtquick-controls-abstractbutton.html

之前介绍过不少QWidgets控件，参数是其最常用的。但对于QML控件而言，属性相当于参数，因此了解一个控件的基本用法，实际上就是了解这个控件支持的属性。

本节开头提供了两个文档，看起来有点多余，其实很有必要。因为只看第一个文档的话，少得可怜的属性可能会让想要使用`Button`控件的读者误以为该控件的功能很简单：

![2027_66.1_1](pyside6_pro.assets/2027_66.1_1.png)

可能会因为属性较少而窃喜，以为不用深入学习。也可能会担心功能较少而放弃使用，甚至放弃使用所有QML控件。

不管是哪种想法，都是掉入了陷阱。因为控件的功能远比看上去强大，其继承的父类早已为其打下了扎实的基础。

因此，想要真正了解`Button`控件，还要向上追溯，看一看`AbstractButton`控件为`Button`控件提供了哪些属性（打开第二个文档链接，受限于篇幅，只展示部分）：

![2027_66.1_2](pyside6_pro.assets/2027_66.1_2.png)

当然，`AbstractButton`控件依然可以向上追溯，笔者就不再啰嗦，请读者自行探索。

### 66.2 控件的交互不简单

之前介绍QML基础时，不使用控件的话，只能使用形状展示界面，并不能交互。不过，形状并非不能交互，只是默认没有交互相关的属性，想要添加交互，需要费点功夫（相关功能不是本章重点，故仅提供示例，不做详细解释）：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'
    Rectangle {
        x: 100
        y: 100
        width: 100
        height: 50
        Text {
            text: '关闭窗口'
            anchors.verticalCenter: parent.verticalCenter
            anchors.horizontalCenter: parent.horizontalCenter
        }
        MouseArea {
            anchors.fill: parent
            onClicked:w.close()
        }
    }
}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_66.2_1](pyside6_pro.assets/2027_66.2_1.png)

注意，虽然示例看上去和按钮类似，但没有导入`QtQuick.Controls`模块，因此功能全部来自`QtQuick`模块。

相比之下，使用`QtQuick.Controls`模块的`Button`控件，代码就简单不少，交互效果也更多（鼠标悬停时有样式变化）：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'
    Button {
        x: 100
        y: 100
        width: 100
        height: 50
        palette.buttonText: 'black'
        text: '关闭窗口'
        onClicked:w.close()
    }
}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_66.2_2](pyside6_pro.assets/2027_66.2_2.png)

![2027_66.2_3](pyside6_pro.assets/2027_66.2_3.png)

既然代码更简单了，为何本节标题说控件的交互不简单？这就不得不说一下控件的属性。控件的属性中，有相当一部分属性用于控制控件的交互行为。比如`checkable`属性，表示按钮的选择状态是否可以切换，可以将一个可点击的按钮变成一个可以切换选择状态的按钮。

示例如下：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'
    Button {
        x: 100
        y: 100
        width: 100
        height: 50
        palette.buttonText: checked?'red':'black'
        text: '交互测试'
        checkable: true
    }
}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_66.2_4](pyside6_pro.assets/2027_66.2_4.gif)

### 66.3 控件的信号不简单

与控件交互，除了能看到控件的状态变化，还会触发一些相关的信号。不同于形状支持的信号较少甚至没有，控件通常定义了一些与交互相关的信号：

![2027_66.3_1](pyside6_pro.assets/2027_66.3_1.png)

比如，其中的`clicked`信号，就是点击按钮时触发的信号，可用于定义点击按钮后执行的操作。

### 66.4 控件的方法不简单

和信号类似，控件的方法也会根据需求内置，以便于使用：

![2027_66.4_1](pyside6_pro.assets/2027_66.4_1.png)

比如，`click`方法用于模拟点击按钮，无需用户真的去点击。

### 66.5 总结

总的来说，QML控件的用法并不复杂，如果读者熟悉QWidgets控件，很多相似控件的用法很好理解。不过，QML控件没有参数，属性和参数类似，同时属性的功能也比较丰富，这一点需要理解。

QML控件是状态优先，而非QWidgets控件的过程优先。所谓状态优先，即控件的状态是互相关联，进而实现预定的交互效果。而QWidgets控件的过程优先，则是通过执行具体方法的过程实现交互效果，有个明显的“执行方法-展示结果”代码。这一思维模式的转变，需要读者适应。

## 67 QML控件——按钮控件

相关文档：https://doc.qt.io/qt-6/zh/qtquickcontrols-index.html#button-controls

上一章在介绍QML控件的同时顺便简单介绍了`Button`控件。虽然`Button`控件用法简单，没必要详细介绍，但与`Button`控件所属的按钮控件还是有必要说一下：

![2027_67_1](pyside6_pro.assets/2027_67_1.png)

注意，按钮控件的用法都比较简单，因此本章不会详细介绍控件的用法，只会简单点明按钮用途、提供基本用法示例。如果是遇到实际使用中需要注意的地方，笔者还是会稍微展开说说。

### 67.1 `AbstractButton`控件

相关文档：https://doc.qt.io/qt-6/zh/qml-qtquick-controls-abstractbutton.html

`AbstractButton`控件是其他按钮的基类，因此一般不会单独使用。不过，`AbstractButton`控件提供了大量按钮类控件的基本功能，如果想要自定义按钮，可以使用该控件。但是，`AbstractButton`控件的文本并非`text`属性，而是`contentItem`属性，该属性为对象类型，建议使用文本对象或者其他控件。`AbstractButton`控件的默认背景也没有，需要设置`background`属性，该属性同样为对象类型。

示例如下：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'
    AbstractButton {
        x: 100
        y: 100
        width: 100
        height: 50
        contentItem: Text {
            text: '按钮'
            horizontalAlignment: Text.AlignHCenter
            verticalAlignment: Text.AlignVCenter
        }
        background: Rectangle {}
    }
}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_67.1_1](pyside6_pro.assets/2027_67.1_1.png)

如代码所示，想要显示出来的话，需要设置的属性不少。因此，仅建议想要高度自定义按钮外观的情况使用，这种自定义按钮不用单独定义按钮常用的其他属性，相比于完全使用形状来自定义按钮简单一些。

### 67.2 `Button`控件

相关文档：https://doc.qt.io/qt-6/zh/qml-qtquick-controls-button.html

`Button`控件就是可以点击的普通按钮，功能较为丰富，可定制性也比较强，相比于`AbstractButton`控件容易使用，是开发中常用的按钮控件：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'
    Button {
        x: 100
        y: 100
        width: 100
        height: 50
        palette.buttonText: 'black'
        text: '按钮'
    }
}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_67.2_1](pyside6_pro.assets/2027_67.2_1.png)

### 67.3 `CheckBox`控件

相关文档：https://doc.qt.io/qt-6/zh/qml-qtquick-controls-checkbox.html

`CheckBox`控件虽然归属于按钮控件，但其功能却是常见的复选框：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'
    CheckBox {
        x: 100
        y: 100
        text: '复选框'
    }
}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_67.3_1](pyside6_pro.assets/2027_67.3_1.png)

相比于使用`Button`控件模拟选择状态的切换，`CheckBox`控件的选择状态看上去更直观，甚至有三种类型：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'
    CheckBox {
        x: 100
        y: 100
        text: '复选框1'
        palette.buttonText:'white'
        tristate: true
    }
    CheckBox {
        x: 100
        y: 120
        text: '复选框2'
        palette.buttonText:'white'
        tristate: true
        checkState: Qt.Checked
    }
    CheckBox {
        x: 100
        y: 140
        text: '复选框3'
        palette.buttonText:'white'
        tristate: true
        checkState: Qt.PartiallyChecked
    }
}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_67.3_2](pyside6_pro.assets/2027_67.3_2.png)

### 67.4 `DelayButton`控件

相关文档：https://doc.qt.io/qt-6/zh/qml-qtquick-controls-delaybutton.html

相比于`Button`控件点击即触发，`DelayButton`控件提供了一种长按指定时长之后才会触发的模式：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'
    DelayButton {
        x: 100
        y: 100
        text: '长按按钮3秒来关闭窗口'
        palette.buttonText:'black'
        delay: 3000
        onActivated:w.close()
    }
}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_67.4_1](pyside6_pro.assets/2027_67.4_1.png)

### 67.5 `RadioButton`控件

相关文档：https://doc.qt.io/qt-6/zh/qml-qtquick-controls-radiobutton.html

`RadioButton`控件是单选按钮，如果多个控件在同一父对象内，则只能同时选择一个：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'
    RadioButton {
        x: 100
        y: 100
        text: '单选框1'
        palette.buttonText: 'black'
    }
    RadioButton {
        x: 100
        y: 120
        text: '单选框2'
        palette.buttonText: 'black'
    }
}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_67.5_1](pyside6_pro.assets/2027_67.5_1.png)

### 67.6 `RoundButton`控件

相关文档：https://doc.qt.io/qt-6/zh/qml-qtquick-controls-roundbutton.html

`RoundButton`控件就和它的名字一样，是个圆形的按钮：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'
    RoundButton {
        x: 100
        y: 100
        width: 50
        height: 50
        text: '按钮'
    }
}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_67.6_1](pyside6_pro.assets/2027_67.6_1.png)

### 67.7 `Switch`控件

相关文档：https://doc.qt.io/qt-6/zh/qml-qtquick-controls-switch.html

`Switch`控件则是开关：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'
    Switch {
        x: 100
        y: 100
        width: 100
        height: 50
        text: '开关'
    }
}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_67.7_1](pyside6_pro.assets/2027_67.7_1.png)

### 67.8 `ToolButton`控件

相关文档：https://doc.qt.io/qt-6/zh/qml-qtquick-controls-toolbutton.html

`ToolButton`控件的功能和`Button`控件类似，但其外观看上去有明显不同，通常用在`ToolBar`控件中：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Layouts

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'
    ToolBar {
        background: Rectangle {
            color: 'yellow'
        }
        RowLayout {
            anchors.fill: parent
            spacing: 10
            ToolButton {
                width: 100
                height: 50
                text: '工具按钮1'
            }
            ToolButton {
                width: 100
                height: 50
                text: '工具按钮2'
            }
        }
    }
}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_67.8_1](pyside6_pro.assets/2027_67.8_1.png)

## 68 QML控件——主题

### 68.0 前言

相关文档：https://doc.qt.io/qt-6/zh/qml-qtquick-controls-delaybutton.html

原定本章是继续讲其他QML控件的，之前讲完按钮控件之后，有的读者向笔者反馈，`DelayButton`控件的示例看起来和官网文档不太一样：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'
    DelayButton {
        x: 100
        y: 100
        text: '长按按钮3秒来关闭窗口'
        palette.buttonText:'black'
        delay: 3000
        onActivated:w.close()
    }
}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

这是笔者示例代码的结果：

![2027_68.0_1](pyside6_pro.assets/2027_68.0_1.png)

而官网文档中显示如下：

![2027_68.0_2](pyside6_pro.assets/2027_68.0_2.gif)

笔者在查了相关资料之后，终于找到了问题所在，只加一行，即可让按钮变换模样：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Basic

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'
    DelayButton {
        x: 100
        y: 100
        text: '长按按钮3秒来关闭窗口'
        palette.buttonText:'black'
        delay: 3000
        onActivated:w.close()
    }
}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_68.0_3](pyside6_pro.assets/2027_68.0_3.png)

于是，笔者决定临时打断一下节奏，讲一下其中的奥秘。

### 68.1 认识主题

相关文档：https://doc.qt.io/qt-6/zh/qtquickcontrols-styles.html

所谓主题，即成套的控件默认样式。相比于单独调整每个控件的样式，使用主题更快捷，一次使用、全部生效。因此，对于想要美化QML控件但又嫌弃挨个调整控件麻烦的情况，主题无疑是最好的选择。

对于QtQuick程序而言，有两种具备主题效果方式：

- QML模块内定义控件样式。
- Python端的配色盘（`PySide6.QtGui.QPalette`，仅能定义颜色）。

第二种方式在QtWidgets程序也能用，因此，QtWidgets程序而言，也有两种具备主题效果方式：

- QSS内定义控件样式。
- Python端的配色盘（`PySide6.QtGui.QPalette`，仅能定义颜色）。

考虑到本章主要介绍QML控件的主题，并且如何创建自定义主题不是本章的重点，使用主题才是；而Python端的配色盘属于QtQuick程序、QtWidgets程序通用方式且只能自定义颜色，因此本章不介绍配色盘的用法，配色盘的用法将在单独章节专门介绍。

### 68.2 内置主题

相关文档：https://doc.qt.io/qt-6/zh/qtquickcontrols-styles.html

想要使用主题，需要先有主题，而如何创建自定义主题不是本章的重点，按照之前的习惯， 笔者在应该本节开头提供一个现成的主题。不过，笔者看了一下创建自定义主题的步骤和代码量，发现步骤比较繁琐且代码较多，不适合用作示例。于是，笔者在查找资料之后，决定使用Qt的内置主题作为本节示例中使用的主题。

内置主题有哪些和具体外观可以参考本节相关文档，网页右侧有可以快速跳转的链接：

![2027_68.2_1](pyside6_pro.assets/2027_68.2_1.png)

Qt官方将其翻译为“款”、“风格”，其实就是本章所讲的主题。不过，翻译为中文反而给各位带来了阻碍，因为主题名看不出来了。因此，这里建议访问英文版文档（ https://doc.qt.io/qt-6/qtquickcontrols-styles.html#using-styles-in-qt-quick-controls ）：

![2027_68.2_2](pyside6_pro.assets/2027_68.2_2.png)

可以看到，红框中的英文都是“{主题名} Style”的格式，其中的主题名，就是使用主题的各种方法中用到的主题名。

这里简单说一下其中几个主题。

`Windows`主题，Windows系统下Qt程序的默认主题，仅限Windows系统使用，这也是前面很多控件看起来和官方文档不一致的原因：

![2027_68.2_3](pyside6_pro.assets/2027_68.2_3.png)

`Basic`主题，这是一个多系统均支持且性能较好的主题，对于希望不同系统下控件样式表现一致的情况，推荐使用该主题：

![2027_68.2_4](pyside6_pro.assets/2027_68.2_4.png)

`Fusion`主题，这是也一个多系统均支持的主题，这里之所以要说一下，是因为QtWidgets程序也支持，对于希望QtQuick程序的控件外观与QtWidgets程序一致的情况，推荐使用该主题：

![2027_68.2_5](pyside6_pro.assets/2027_68.2_5.png)

所需的主题已经准备就绪，接下来就是使用主题的方法。

### 68.3 使用主题

#### 68.3.1 导入QML模块

使用主题的方法有时候很简单，本章前言的示例中，就有一个简单到不能再简单的方法——导入QML模块。

`QtQuick.Controls`模块的子模块中，就有对应主题的同名模块，其实就是相关控件的主题样式。因此，可以直接导入`QtQuick.Controls.{主题名}`模块，让QML控件使用该主题。

注意，导入主题对应的模块必须放在最后导入才能覆盖QML控件的默认样式。

示例如下：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Fusion

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'
    DelayButton {
        x: 100
        y: 100
        text: '长按按钮3秒来关闭窗口'
        palette.buttonText:'black'
        delay: 3000
        onActivated:w.close()
    }
}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_68.3.1_1](pyside6_pro.assets/2027_68.3.1_1.png)

#### 68.3.2 使用`setStyle`方法

在Python端，可用的方法就多了，`PySide6.QtQuickControls2`模块的`QQuickStyle`类提供了静态方法——`setStyle`方法，在加载QML之前执行该方法，即可切换主题：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine
from PySide6.QtQuickControls2 import QQuickStyle

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'
    DelayButton {
        x: 100
        y: 100
        text: '长按按钮3秒来关闭窗口'
        palette.buttonText:'black'
        delay: 3000
        onActivated:w.close()
    }
}
'''
engine = QQmlApplicationEngine()

# 在加载QML之前执行
QQuickStyle.setStyle('Fusion')

engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_68.3.1_1](pyside6_pro.assets/2027_68.3.1_1.png)

注意，该方法的优先级低于导入QML模块。

#### 68.3.3 设置环境变量`QT_QUICK_CONTROLS_STYLE`

设置环境变量`QT_QUICK_CONTROLS_STYLE`同样可以切换主题：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine
import os

# 设置环境变量
os.environ['QT_QUICK_CONTROLS_STYLE'] = 'Fusion'

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'
    DelayButton {
        x: 100
        y: 100
        text: '长按按钮3秒来关闭窗口'
        palette.buttonText:'black'
        delay: 3000
        onActivated:w.close()
    }
}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_68.3.1_1](pyside6_pro.assets/2027_68.3.1_1.png)

注意，该方法的优先级低于使用`setStyle`方法。

#### 68.3.4 增加配置文件`qtquickcontrols2.conf`

除了用环境变量直接指定主题，还可以用环境变量`QT_QUICK_CONTROLS_CONF`指定配置文件`qtquickcontrols2.conf`（本质上是ini文件），在配置文件中指定主题（ini文件的语法）。

配置文件`qtquickcontrols2.conf`内容如下：

```ini
[Controls]
Style=Fusion
```

示例如下：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine
import os

# 指定配置文件为同目录下的qtquickcontrols2.conf
os.environ['QT_QUICK_CONTROLS_CONF'] = './qtquickcontrols2.conf'

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'
    DelayButton {
        x: 100
        y: 100
        text: '长按按钮3秒来关闭窗口'
        palette.buttonText:'black'
        delay: 3000
        onActivated:w.close()
    }
}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_68.3.1_1](pyside6_pro.assets/2027_68.3.1_1.png)

看起来该方法还是需要设置环境变量，只是环境变量的值变成了配置文件的路径，似乎与上一节介绍的方法大同小异。但是，该方法还是有点不同。

比如环境变量的值并不限定文件名，可以将配置文件的文件名改为`main.conf`，示例代码同步修改：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine
import os

# 指定配置文件为同目录下的main.conf
os.environ['QT_QUICK_CONTROLS_CONF'] = './main.conf'

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'
    DelayButton {
        x: 100
        y: 100
        text: '长按按钮3秒来关闭窗口'
        palette.buttonText:'black'
        delay: 3000
        onActivated:w.close()
    }
}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

结果是相同的，这就是将主题写在配置文件中与直接使用环境变量指定主题的区别。

当然，本节开头处指定的配置文件名并非随意编造，如果将其打包、编译为资源文件，该文件对应的资源路径必须是`/qtquickcontrols2.conf`。

`main.qrc`内容如下：

```xml
<RCC>
    <qresource prefix='/'>
        <file alias='qtquickcontrols2.conf'>main.conf</file>
    </qresource>
</RCC>
```

用`pyside6-rcc .\main.qrc -o main_qrc.py`命令，将资源集合文件编译为Python文件。

`main_qrc.py`的内容如下：

```python
from PySide6 import QtCore

qt_resource_data = b"\
\x00\x00\x00\x18\
[\
Controls]\x0d\x0aStyle\
=Fusion\
"

qt_resource_name = b"\
\x00\x15\
\x08\x1e\x16f\
\x00q\
\x00t\x00q\x00u\x00i\x00c\x00k\x00c\x00o\x00n\x00t\x00r\x00o\x00l\x00s\x002\x00.\
\x00c\x00o\x00n\x00f\
"

qt_resource_struct = b"\
\x00\x00\x00\x00\x00\x02\x00\x00\x00\x01\x00\x00\x00\x01\
\x00\x00\x00\x00\x00\x00\x00\x00\
\x00\x00\x00\x00\x00\x00\x00\x00\x00\x01\x00\x00\x00\x00\
\x00\x00\x01\xa1Y\xc5\xfa\xb9\
"

def qInitResources():
    QtCore.qRegisterResourceData(0x03, qt_resource_struct, qt_resource_name, qt_resource_data)

def qCleanupResources():
    QtCore.qUnregisterResourceData(0x03, qt_resource_struct, qt_resource_name, qt_resource_data)

qInitResources()
```

将`main_qrc.py`的内容添加开头到或者导入`main_qrc`，主题切换即生效：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine
import main_qrc

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'
    DelayButton {
        x: 100
        y: 100
        text: '长按按钮3秒来关闭窗口'
        palette.buttonText:'black'
        delay: 3000
        onActivated:w.close()
    }
}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

这就是使用配置文件的独特之处。

注意，该方法的优先级低于设置环境变量`QT_QUICK_CONTROLS_STYLE`。

#### 68.3.5 命令行参数`-style`

如果将命令行参数传给应用程序类，还可以通过命令行参数`-style`指定程序主题。

示例如下：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine
import sys

# python main.py -style Fusion 相当于 app = QGuiApplication([__file__,'-style', 'Fusion'])
app = QGuiApplication(sys.argv)

qml_string = '''
import QtQuick
import QtQuick.Controls

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'
    ComboBox {
        x: 100
        y: 100
        model: ['a','b','c']
    }
}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

注意，该方法QtWidgets程序、QtQuick程序均可使用。

在QtQuick程序中，该方法的优先级等于使用`setStyle`方法。

## 69 QML控件——输入控件

相关文档：https://doc.qt.io/qt-6/zh/qtquickcontrols-index.html#input-controls

通过输入控件，用户将数据提供给程序，程序才能将其处理，得到用户所需的结果。因此，输入控件就是程序的获取信息的重要来源，也是用户控制程序的主要途径。

### 69.1 `ComboBox`控件

相关文档：https://doc.qt.io/qt-6/zh/qml-qtquick-controls-combobox.html

`ComboBox`控件是下拉选择框，通过弹出下拉框为用户提供选项，供用户选择：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Fusion

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'
    ComboBox {
        x: 100
        y: 100
        model: ['a','b','c']
    }
}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_69.1_1](pyside6_pro.assets/2027_69.1_1.png)

### 69.2 `Dial`控件

相关文档：https://doc.qt.io/qt-6/zh/qml-qtquick-controls-dial.html

`Dial`控件是旋钮，提供了类似真实旋钮的操作手感，可以看作滑块的一种变形：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Fusion

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'
    Dial {
        x: 100
        y: 100
    }
}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_69.2_1](pyside6_pro.assets/2027_69.2_1.png)

### 69.3 `DoubleSpinBox`控件和`SpinBox`控件

相关文档：

- https://doc.qt.io/qt-6/zh/qml-qtquick-controls-doublespinbox.html
- https://doc.qt.io/qt-6/zh/qml-qtquick-controls-spinbox.html

`DoubleSpinBox`控件和`SpinBox`控件的用法完全相同，唯一区别就是二者存储的数据类型不同：前者为小数，后者为整数。

`DoubleSpinBox`控件和`SpinBox`控件看上去是个额外有调整按钮的输入框，实际功能确实如此：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Fusion

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'
    DoubleSpinBox {
        x: 100
        y: 100
        value: 2
        editable: true
    }
    SpinBox {
        x: 100
        y: 140
        value: 2
        editable: true
    }
}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_69.3_1](pyside6_pro.assets/2027_69.3_1.png)

### 69.4 `Slider`控件和`RangeSlider`控件

相关文档：

- https://doc.qt.io/qt-6/zh/qml-qtquick-controls-slider.html
- https://doc.qt.io/qt-6/zh/qml-qtquick-controls-rangeslider.html

`Slider`控件是一般滑块，`RangeSlider`控件是范围滑块，二者外观相似，只不过后者同时有两个滑块：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Fusion

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'
    Slider {
        x: 100
        y: 100
        value: 0.2
    }
    RangeSlider {
        x: 100
        y: 140
        first.value: 0.2
        second.value: 0.5
    }
}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_69.4_1](pyside6_pro.assets/2027_69.4_1.png)

### 69.5 `TextField`控件和`TextArea`控件

相关文档：

- https://doc.qt.io/qt-6/zh/qml-qtquick-controls-textfield.html
- https://doc.qt.io/qt-6/zh/qml-qtquick-controls-textfield.html

说起输入控件，可能会有读者想起基础的文本输入框——`TextInput`，相比于输入控件——`TextField`控件和`TextArea`控件，文本输入框还是有些简陋。输入控件基于文本输入框实现了更多功能，也让默认外观更具辨识度：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Fusion

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'
    TextInput {
        x: 100
        y: 100
        text: 'Hello\nWorld'
    }
    TextField {
        x: 100
        y: 120
        text: 'Hello\nWorld'
    }
    TextArea {
        x: 100
        y: 160
        text: 'Hello\nWorld'
    }
}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_69.5_1](pyside6_pro.assets/2027_69.5_1.png)

### 69.6 `SearchField`控件

相关文档：https://doc.qt.io/qt-6/zh/qml-qtquick-controls-searchfield.html

`SearchField`控件是一个搜索框，支持搜索输入的内容，还自带与之相关的按钮（搜索、清除），还能弹出建议、搜索结果。

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Fusion

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'
    SearchField {
        x: 100
        y: 100
        text: 'Hello'
        live: true
        onSearchTriggered: suggestionModel = [text]
    }
}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_69.6_1](pyside6_pro.assets/2027_69.6_1.png)

### 69.7 `Tumbler`控件

相关文档：https://doc.qt.io/qt-6/zh/qml-qtquick-controls-tumbler.html

`Tumbler`控件提供了一种通过滚轮选择选项的体验：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Fusion

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'
    Tumbler {
        x: 100
        y: 100
        height: 100
        model: ['a','b','c']
        wrap: true
    }
}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_69.7_1](pyside6_pro.assets/2027_69.7_1.png)

## 70 QML控件——容器控件

相关文档：https://doc.qt.io/qt-6/zh/qtquickcontrols-index.html#container-controls

虽然大部分控件可以当作容器使用，在里面嵌入其他控件，但很多控件本身有内容，嵌入其他控件会导致内容重叠，且不方便管理。

于是，一种本身没有内容或者没有太多内容的专门控件应运而生。此类控件有的可以提供额外的内容，大部分可以为嵌入的其他控件提供布局方案，最终目的都是为了更好地展示嵌入的控件。这类甘为绿叶的控件就是容器控件。

### 70.1 `ApplicationWindow`控件和`Page`控件

相关文档：

- https://doc.qt.io/qt-6/zh/qml-qtquick-controls-applicationwindow.html
- https://doc.qt.io/qt-6/zh/qml-qtquick-controls-page.html

`ApplicationWindow`控件说是控件，但初次接触的话，基本用法与`Window`对象相比没有区别，一时让人分辨不清。不信？请看下面的示例：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Fusion

ApplicationWindow {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'
    Tumbler {
        x: 100
        y: 100
        height: 100
        model: ['a','b','c']
        wrap: true
    }
}
'''
engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_69.7_1](pyside6_pro.assets/2027_69.7_1.png)

代码来自之前`Tumbler`控件的示例，笔者将代表窗口的`Window`对象直接换成了`ApplicationWindow`控件（只替换了一处），外观却没有任何改变。

当然，只是简单用一下，很难看出区别，`ApplicationWindow`控件的不同之处需要深入挖掘，要不然二者没有区别，何必单独创造该控件？

`ApplicationWindow`控件的独特在于其属性，比如下面示例中的`menuBar`属性、`header`属性、`footer`属性：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Fusion

ApplicationWindow {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'
    
    menuBar: ToolBar {
        Button {
            text: '菜单栏'
        }
    }

    header: ToolBar {
        Button {
            text: '工具栏'
        }
    }

    footer: ToolBar {
        Button {
            text: '状态栏'
        }
    }
}
'''

engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_70.1_1](pyside6_pro.assets/2027_70.1_1.png)

运行结果直观地展现了这三个属性的作用：

- `menuBar`属性，表示菜单栏，紧挨着窗口的标题栏，常用于放置菜单。
- `header`属性，表示窗口内容的页眉，在窗口内容区域中，除了菜单栏之外，页眉是最上面的。
- `footer`属性，表示窗口内容的页脚，窗口内容区域中最下面的。

这三个属性对应区域都有固定的位置，并且始终填充可用宽度。

有的读者看到了页眉、页脚，很喜欢这种自带固定区域的控件。但是，`ApplicationWindow`控件只能当作窗口使用，没法嵌入其他控件之中。好在具备相同属性（页眉、页脚）的`Page`控件弥补了无法嵌入的不足：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Fusion

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'
    
    Page {
        x: 10
        y: 12
        width: 300
        height: 200
        header: Button {
            text: '页眉'
        }

        footer: Button {
            text: '页脚'
        }
    }
}
'''

engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_70.1_2](pyside6_pro.assets/2027_70.1_2.png)

### 70.2 `Frame`控件、`GroupBox`控件和`Pane`控件

相关文档：

- https://doc.qt.io/qt-6/zh/qml-qtquick-controls-frame.html
- https://doc.qt.io/qt-6/zh/qml-qtquick-controls-groupbox.html
- https://doc.qt.io/qt-6/zh/qml-qtquick-controls-pane.html

`Frame`控件的效果很简单，就是提供一个边框：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Fusion

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'
    
    Frame {
        x: 100
        y: 120
        width: 140
        height:50
        TextField {
            text: 'Hello\nWorld'
        }
    }
}
'''

engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_70.2_1](pyside6_pro.assets/2027_70.2_1.png)

`GroupBox`控件的效果和`Frame`控件类似，直接替换的话，甚至看不出区别：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Fusion

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'
    
    GroupBox {
        x: 100
        y: 120
        width: 140
        height:50
        TextField {
            text: 'Hello\nWorld'
        }
    }
}
'''

engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_70.2_2](pyside6_pro.assets/2027_70.2_2.png)

有眼尖的读者可能会发现：边框的圆角不同！

虽然细微，但这确实是一处区别。不过，`GroupBox`控件相比于`Frame`控件，更明显的区别，在于其多了可以显示内容的标题区域（控件的左上角外侧或附近，样式、位置取决于主题）。

如果内容只是字符串，可以设置为`title`属性：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Fusion

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'
    
    GroupBox {
        x: 100
        y: 120
        width: 140
        height:80
        title: '标题'
        TextField {
            text: 'Hello\nWorld'
        }
    }
}
'''

engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_70.2_3](pyside6_pro.assets/2027_70.2_3.png)

如果内容是控件，只能设置为`label`属性：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Fusion

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'
    
    GroupBox {
        x: 100
        y: 120
        width: 140
        height:80
        label: Button {
            text: '按钮'
        }
        TextField {
            text: 'Hello\nWorld'
        }
    }
}
'''

engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_70.2_4](pyside6_pro.assets/2027_70.2_4.png)

`Frame`控件提供了边框，但背景是透明的，`Pane`控件则与之不同，背景默认使用主题颜色：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Fusion

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'
    
    Pane {
        x: 100
        y: 120
        width: 140
        height:50
        TextField {
            text: 'Hello\nWorld'
        }
    }
}
'''

engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_70.2_5](pyside6_pro.assets/2027_70.2_5.png)

### 70.3 `ToolBar`控件和`TabBar`控件

相关文档：

- https://doc.qt.io/qt-6/zh/qml-qtquick-controls-toolbar.html
- https://doc.qt.io/qt-6/zh/qml-qtquick-controls-tabbar.html

`ToolBar`控件用法简单，前面介绍`ApplicationWindow`控件时有相关示例，这里简单回顾一下：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Fusion

ApplicationWindow {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'
    
    menuBar: ToolBar {
        Button {
            text: '菜单栏'
        }
    }

    header: ToolBar {
        Button {
            text: '工具栏'
        }
    }

    footer: ToolBar {
        Button {
            text: '状态栏'
        }
    }
}
'''

engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_70.1_1](pyside6_pro.assets/2027_70.1_1.png)

从表面上看，`ToolBar`控件似乎只是一个简单的容器，没有什么特别之处，但这里还是有必要单独说一下该控件的`position`属性。

注意，调整`position`属性并不是修改控件的位置，而是修改部分样式，并且该控件用在`ApplicationWindow`控件和`Page`控件中时，系统会自动设置该属性的值，无法单独指定。

`position`属性的示例如下：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Fusion

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'

    ToolBar {
        x: 10
        y: 20
        width: 100
        height: 40
        position: ToolBar.Header
        Button {
            text: '菜单栏'
        }
    }
    
    ToolBar {
        x: 10
        y: 80
        width: 100
        height: 40
        position: ToolBar.Footer
        Button {
            text: '菜单栏'
        }
    }
}
'''

engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_70.3_1](pyside6_pro.assets/2027_70.3_1.png)

读者可以在上图中看到`position`属性为不同值时的轻微差异。

`TabBar`控件用法与`ToolBar`控件类似，但其只能嵌入`TabButton`控件，并且`TabButton`控件默认为自动填充可用宽度，因为该控件从名字上看，常用于充当选项卡的标签栏：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Fusion

ApplicationWindow {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'
    
    menuBar: TabBar {
        TabButton {
            text: '菜单栏1'
        }
        TabButton {
            text: '菜单栏2'
        }
    }

    header: TabBar {
        TabButton {
            text: '工具栏1'
        }
        TabButton {
            text: '工具栏2'
        }
        TabButton {
            text: '工具栏3'
        }
    }

    footer: TabBar {
        TabButton {
            text: '状态栏1'
        }
        TabButton {
            text: '状态栏2'
        }
    }
}
'''

engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_70.3_2](pyside6_pro.assets/2027_70.3_2.png)

### 70.4 `ScrollView`控件

相关文档：https://doc.qt.io/qt-6/zh/qml-qtquick-controls-scrollview.html

窗口再大，也没法完整展示尺寸过大的控件。在QtWidgets程序中，使用`QScrollArea`滚动区域控件，让有限的区域滚动起来，可以得到理论上无限大的实际区域，堪称空间魔法。而在QtQuick程序中，对应的QML控件——`ScrollView`控件也有同样的效果：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Fusion

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'

    ScrollView {
        x: 10
        y: 20
        width: 150
        height: 50
        Column {
            Button {
                width: 200
                height: 100
                palette.buttonText: 'black'
                text: '按钮'
            }
        }
    }
}
'''

engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_70.4_1](pyside6_pro.assets/2027_70.4_1.png)

### 70.5 `SplitView`控件

相关文档：https://doc.qt.io/qt-6/zh/qml-qtquick-controls-splitview.html

`ScrollView`控件的空间魔法是滚动显示更多，`SplitView`控件的空间魔法则是自由调整分隔区域的大小。

如果想要让用户自由调整分隔区域的大小，`SplitView`控件无疑是最好的选择：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Fusion

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'

    SplitView {
        x: 10
        y: 20
        width: 300
        height: 50
        Button {
            SplitView.preferredWidth: 50
            palette.buttonText: 'black'
            text: '按钮1'
        }
        Button {
            SplitView.preferredWidth: 100
            palette.buttonText: 'black'
            text: '按钮2'
        }
        Button {
            SplitView.preferredWidth: 150
            palette.buttonText: 'black'
            text: '按钮3'
        }
    }
}
'''

engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_70.5_1](pyside6_pro.assets/2027_70.5_1.gif)

如上图所示，拖动分隔线，即可自由分配每个区域的大小。

### 70.6 `SwipeView`控件

相关文档：https://doc.qt.io/qt-6/zh/qml-qtquick-controls-swipeview.html

`SwipeView`控件的空间魔法同样别具一格：看上去只能显示一个子控件，一旦用鼠标拖动、滚动子控件，就能看到子控件滑动的过程，发现隐藏的空间：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Fusion

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'

    SwipeView {
        x: 10
        y: 20
        width: 100
        height: 50
        clip: true
        Button {
            palette.buttonText: 'black'
            text: '按钮1'
        }
        Button {
            palette.buttonText: 'black'
            text: '按钮2'
        }
        Button {
            palette.buttonText: 'black'
            text: '按钮3'
        }
    }
}
'''

engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_70.6_1](pyside6_pro.assets/2027_70.6_1.gif)

## 71 QML基础——`Item`类

### 71.1 初识`Item`类——可视对象的基类

之前介绍过不少控件，也在示例中用到了不少可视对象（四边形等非控件对象）。有的读者在看完相关文档之后，难免好奇：位置属性如`x`，大小属性如`width`，这些属性笔者几乎时刻在用，为什么不介绍？

当然，属性从名字上看简单直观是笔者不介绍的原因之一，另一个原因就是这些属性其实都源自可视对象的基类——`Item`类，如果读者熟悉`Item`类，这些属性的用法自然手到擒来。

简单来说，所有可视对象都是`Item`类的子类，因此，对于简单的可视对象而言，直接将其替换为`Item`类，差别不大：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Fusion

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'

    Rectangle {
        x: 100
        y: 100
        width: 150
        height: 100
        Rectangle {
            x: 0
            y: 0
            width: 100
            height: 50
            color: 'red'
        }
        Rectangle {
            x: 10
            y: 10
            width: 100
            height: 50
            color: 'blue'
        }
    }
}
'''

engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_71.1_1](pyside6_pro.assets/2027_71.1_1.png)

将最外层的`Rectangle`替换为`Item`之后，位置不变，只是最外层的背景颜色没了：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Fusion

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'

    Item {
        x: 100
        y: 100
        width: 150
        height: 100
        Rectangle {
            x: 0
            y: 0
            width: 100
            height: 50
            color: 'red'
        }
        Rectangle {
            x: 10
            y: 10
            width: 100
            height: 50
            color: 'blue'
        }
    }
}
'''

engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_71.1_2](pyside6_pro.assets/2027_71.1_2.png)

因此，如果需要一个隐形容器放置控件，`Item`类是个不错的选择。

### 71.2 `Item`类的属性——可视对象的通用属性

相关文档：https://doc.qt.io/qt-6/zh/qml-qtquick-item.html

上一节说所有可视对象都是`Item`类的子类，替换操作侧面证实了此事：部分属性在`Item`类中依然可用，因为这些属性就是从`Item`类继承过来的。

不过，替换操作也导致矩形失去了背景颜色，这是因为背景颜色是子类额外定义的属性，`Item`类默认没有相关属性。

从`Item`类继承过来的属性会变成可视对象的通用属性。因此，只要掌握`Item`类的属性，可视对象的常用属性就掌握了大部分。

`Item`类的属性可以参考 https://doc.qt.io/qt-6/zh/qml-qtquick-item.html#properties ，基本都很简单，这里就不详细展开，只挑几个重点说一下。

`opacity`属性表示透明度，该属性为小数类型，范围为`0`到`1`，对应透明度的百分数：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Fusion

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'

    Item {
        x: 100
        y: 100
        width: 150
        height: 100
        opacity: 0.5
        Rectangle {
            x: 0
            y: 0
            width: 100
            height: 50
            color: 'red'
        }
        Rectangle {
            x: 10
            y: 10
            width: 100
            height: 50
            color: 'blue'
        }
    }
}
'''

engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_71.2_1](pyside6_pro.assets/2027_71.2_1.png)

另一个值得一说的就是三大容器属性：

- `children`属性，列表类型，表示放置在其中的可视对象。
- `resources`属性，列表类型，表示放置在其中的非可视对象。
- `data`属性，列表类型，表示放置在其中的对象（含可视对象、非可视对象）。

为什么说这三个属性是容器属性？

先说一下什么是容器。恰如前面示例中所写的那样，直接在可视对象中添加其他可视对象，被添加的可视对象就像放在一个容器内一样，随同容器一起显示，透明度也会一同改变。

如果不是直接添加，而是将其添加到属性对应列表中，能够实现同样效果的话，该属性就是容器属性。

将两个矩形添加到`children`属性，效果相同：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Fusion

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'

    Item {
        x: 100
        y: 100
        width: 150
        height: 100
        opacity: 0.5
        children: [
            Rectangle {
                x: 0
                y: 0
                width: 100
                height: 50
                color: 'red'
            },
            Rectangle {
                x: 10
                y: 10
                width: 100
                height: 50
                color: 'blue'
            }
        ]
    }
}
'''

engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_71.2_1](pyside6_pro.assets/2027_71.2_1.png)

`resources`属性虽然也是容器属性，但该属性即使放置可视对象也不会显示，因此常用于放置非可视对象：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Fusion

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'
    property bool is_blue: false
    Item {
        x: 100
        y: 100
        width: 150
        height: 100
        opacity: 0.5
        Rectangle {
            id: 'rect'
            x: 0
            y: 0
            width: 100
            height: 50
            color: 'red'
        }
        resources: [
            Timer {
                id: 'timer'
                interval: 1000
                repeat: true
                running: true
                onTriggered: {
                    rect.color = (is_blue?'red':'blue')
                    is_blue = !is_blue
                }
            }
        ]
    }
}
'''

engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_71.2_2](pyside6_pro.assets/2027_71.2_2.gif)

无论是不是可视对象都可以直接添加。而直接添加，实际上是添加到`data`属性中（遵循先后顺序）。因此，`data`属性堪称最万能的容器属性：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Fusion

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'

    Item {
        x: 100
        y: 100
        width: 150
        height: 100
        opacity: 0.5
        data: [
            Rectangle {
                x: 0
                y: 0
                width: 100
                height: 50
                color: 'red'
            },
        ]
        Rectangle {
            x: 10
            y: 10
            width: 100
            height: 50
            color: 'blue'
        }
    }
}
'''

engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_71.2_1](pyside6_pro.assets/2027_71.2_1.png)

不过，虽然本节介绍了三个容器属性，但在实际编程中不需要考虑具体属性的区别，直接添加即可，简单且不会出错。

### 71.3 `Item`类的属性——实际使用时因地制宜

虽然三个容器属性是`Item`类的属性，但不代表着所有继承了`Item`类的可视对象都适合使用。在部分可视对象中，会使用自定义属性管理容器内的可视对象，使用自定义属性才能获取到预期的可视对象，盲目使用这三个容器属性反而不合适。

`ScrollView`控件使用`contentChildren`属性管理容器内的可视对象，因此该属性对应的可视对象就是`Column`对象：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Fusion

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'

    ScrollView {
        id: 'sv'
        x: 10
        y: 20
        width: 150
        height: 50
        Column {
            Button {
                width: 150
                height: 50
                palette.buttonText: 'black'
                text: '按钮'
                onClicked: console.log(sv.contentChildren)
            }
        }
    }
    
}
'''

engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

点击按钮，终端将输出如下内容：

```python
qml: [QQuickColumn(0x29a92a028c0)]
```

如果将`contentChildren`替换为`children`或者`data`，点击按钮，终端将输出如下内容：

```python
qml: [QQuickFlickable(0x2adb3f8ab80),ScrollBar_QMLTYPE_4(0x2adb04709d0),ScrollBar_QMLTYPE_4(0x2adb0470d90)]
```

明显与源代码中的层级对不上。

## 72 QML控件——弹出控件

相关文档：https://doc.qt.io/qt-6/zh/qtquickcontrols-index.html#popup-controls

### 72.1 `Popup`类——弹出控件的基类

相关文档：https://doc.qt.io/qt-6/zh/qml-qtquick-controls-popup.html

在介绍其他弹出控件之前，需要先简单了解一下`Popup`类，它是其他弹出控件的基类，弹出控件涉及到的方法、属性都源于该类。

一说起弹出控件，弹出操作是绕不过的坎。在`Popup`类中，有两种弹出操作：

- `visible`属性，布尔类型，内容可见与不可见切换开关，内容可见的另一个意思就是弹出。
- `open`方法，可以主动显示想要弹出的内容，本质上和修改`visible`属性一样，但调用方法更适合联动信号。

与弹出相反的就是关闭，修改的属性依然是`visible`属性，若是调用方法，则是`close`方法。默认情况下，点击控件外的空白处也能关闭，但该行为依赖关闭策略，并非子类全部适用。

注意，虽然弹出操作和关闭操作在子类中都有效，但部分弹出控件有自动弹出、关闭的特殊设计，使用具体控件时，需要根据控件的实际行为灵活选用相关操作，避免破坏控件原本设计好的操作逻辑。

示例如下：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Fusion

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'

    Popup {
        id:'popup'
        width: 200
        height: 200
        anchors.centerIn: parent
        Button {
            anchors.right: parent.right
            anchors.bottom: parent.bottom
            text: '关闭'
            onClicked: popup.close()
        }
    }

    Button {
        text:'打开弹出内容'
        anchors.centerIn: parent
        onClicked: popup.open()
    }
}
'''

engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_72.1_1](pyside6_pro.assets/2027_72.1_1.gif)

### 72.2 `Dialog`类——对话框

相关文档：https://doc.qt.io/qt-6/zh/qml-qtquick-controls-dialog.html

上一节的示例看上去很像弹出了对话框，那本节就介绍一下Qt提供的对话框。

相比于上一节中的高仿对话框，Qt提供的对话框不管是外观还是功能，都丰富不少：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Fusion

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'

    Dialog {
        id:'dialog'
        title: '对话框'
        anchors.centerIn: parent
        standardButtons: Dialog.Ok
    }

    Button {
        text:'打开对话框'
        anchors.centerIn: parent
        onClicked: dialog.open()
    }
}
'''

engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_72.2_1](pyside6_pro.assets/2027_72.2_1.png)

从运行结果可以看到，对话框有标题、标准按钮，无需复杂的代码，只需设置指定属性即可。在`Dialog`类中，常用的属性如下：

- `header`属性，表示对话框内容的页眉。注意，页眉会优先顶替对话框的标题。
- `footer`属性，表示对话框内容的页脚。注意，页脚会优先顶替对话框的标准按钮。
- `title`属性，表示对话框的标题。
- `standardButtons`属性，表示对话框的标准按钮。

`standardButtons`属性是枚举类型，可以使用合并运算符（`|`）同时设置多个按钮（按钮顺序固定）：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Fusion

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'

    Dialog {
        id:'dialog'
        title: '对话框'
        anchors.centerIn: parent
        standardButtons: Dialog.Ok | Dialog.Yes | Dialog.YesToAll
    }

    Button {
        text:'打开对话框'
        anchors.centerIn: parent
        onClicked: dialog.open()
    }
}
'''

engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_72.2_2](pyside6_pro.assets/2027_72.2_2.png)

### 72.3 `Drawer`类——抽屉

相关文档：https://doc.qt.io/qt-6/zh/qml-qtquick-controls-drawer.html

常见的抽屉就是各种移动设备上通过手势滑动弹出的侧边面板，可以放置一些通常情况下隐藏的控件，避免界面上常驻太多控件。

除了常规的弹出方法，抽屉可以通过滑动抽屉所在边缘的方式弹出：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Fusion

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'

    Drawer {
        id:'drawer'
        width: 100
        height: w.height
    }

    Button {
        text:'打开抽屉'
        anchors.centerIn: parent
        onClicked: drawer.open()
    }
}
'''

engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_72.3_1](pyside6_pro.assets/2027_72.3_1.gif)

抽屉的呼出位置可以通过`edge`属性定义：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Fusion

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'

    Drawer {
        id:'drawer'
        width: 100
        height: w.height
        edge: Qt.RightEdge
    }

    Button {
        text:'打开抽屉'
        anchors.centerIn: parent
        onClicked: drawer.open()
    }
}
'''

engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

如果想要禁用手势呼出抽屉，可以设置`interactive`属性为`false`。注意，点击空白处关闭抽屉也是手势，禁用手势之后最好在额外添加一个关闭抽屉的按钮。

示例如下：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Fusion

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'

    Drawer {
        id:'drawer'
        width: 100
        height: w.height
        interactive: false
        Button {
            text:'关闭抽屉'
            anchors.centerIn: parent
            onClicked: drawer.close()
        }
    }

    Button {
        text:'打开抽屉'
        anchors.centerIn: parent
        onClicked: drawer.open()
    }
}
'''

engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_72.3_2](pyside6_pro.assets/2027_72.3_2.png)

或者只设置`dragMargin`属性为`0`，这样就能变相禁用呼出抽屉的手势，但是保留关闭抽屉的手势。

### 72.4 `ToolTip`类——工具提示

相关文档：https://doc.qt.io/qt-6/zh/qml-qtquick-controls-tooltip.html

工具提示可以显示提示性文字，用于解释说明控件。不同于其他弹出控件创建、添加没有限制，工具提示因为一般显示在被说明控件的附近，因此，必须在被说明控件内创建：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Fusion

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'
    
    Button {
        ToolTip {
            id: 'tooltip'
            text: '工具提示'
        }
        id: 'button'
        text:'打开工具提示'
        anchors.centerIn: parent
        onClicked: tooltip.open()
    }
}
'''

engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_72.4_1](pyside6_pro.assets/2027_72.4_1.png)

不过，上面的工具提示只在点击按钮时才会显示，正常应该只需鼠标悬停即可。其实，想要解决该问题很简单，甚至用法上也更简洁——只需在被说明控件内设置`ToolTip`类的类属性`text`即可：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Fusion

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'

    Button {
        text:'打开工具提示'
        anchors.centerIn: parent
        ToolTip.text: '工具提示'
    }
}
'''

engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_72.4_2](pyside6_pro.assets/2027_72.4_2.png)

类属性的用法让工具提示变得更简单，类方法`show`则让按需显示工具提示的操作同样变得简单。同样时点击按钮显示工具提示，直接调用类方法的话，无需事先创建工具提示，创建、显示一步到位：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Fusion

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'

    Button {
        text:'打开工具提示'
        anchors.centerIn: parent
        onClicked: ToolTip.show('工具提示')
    }
}
'''

engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_72.4_2](pyside6_pro.assets/2027_72.4_2.png)

`ToolTip`类常用的类属性如下：

- `text`属性，字符串类型，表示工具提示的内容。
- `delay`属性，整数类型，单位毫秒，表示工具提示的显示延迟。
- `timeout`属性，整数类型，单位毫秒，表示工具提示的持续时长。
- `toolTip`属性，表示通过类属性创建的工具提示实例。如果想要控制通过类属性创建的工具提示，则必须通过该属性使用相应的方法。

示例如下：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Fusion

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'

    Button {
        text:'打开工具提示'
        anchors.centerIn: parent
        ToolTip.delay: 0
        ToolTip.timeout: 3000
        ToolTip.text: '工具提示'
        onClicked: ToolTip.toolTip.open()
    }
}
'''

engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

鼠标悬停时会显示工具提示3秒，点击按钮同样能显示3秒。

## 73 QML控件——菜单控件

相关文档：https://doc.qt.io/qt-6/zh/qtquickcontrols-index.html#menu-controls

菜单虽然也是弹出控件，但菜单相关的用法比较多且常用，故单独开一章介绍。

### 73.1 `Menu`类——普通菜单

相关文档：https://doc.qt.io/qt-6/zh/qml-qtquick-controls-menu.html

不管是左键点击弹出的一般菜单，还是右键点击弹出的上下文菜单（也叫右键菜单），亦或是以下拉形式弹出的下拉菜单，万变不离其宗，其本质都是弹出普通菜单。因此，本节就先从基础入手，看一下普通菜单的用法，至于其他弹出形式，都不过是将普通菜单放在不同的位置。

依照惯例，先来个简单的示例：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Fusion

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'

    Button {
        id: 'button'
        text: '打开菜单'
        anchors.centerIn: parent
        onClicked: menu.open()
        Menu {
            id: 'menu'
            y: 50
            width: 100
            MenuItem {
                text: '菜单项'
            }
        }
    }
}
'''

engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_73.1_1](pyside6_pro.assets/2027_73.1_1.png)

示例使用`open`方法弹出菜单，菜单弹出位置则取决于菜单创建时定义的坐标（相对于父控件）。

除了`open`方法，还可以使用`popup`方法弹出菜单。相比于`open`方法的弹出位置取决于菜单创建时定义的坐标，`popup`方法在调用时默认使用鼠标当前位置作为菜单的弹出位置，也可以额外传入坐标用作菜单的弹出位置。示例如下：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Fusion

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'

    Button {
        id: 'button'
        text: '打开菜单'
        anchors.centerIn: parent
        onClicked: menu.popup(0,50)
        Menu {
            id: 'menu'
            y: 50
            width: 100
            MenuItem {
                text: '菜单项'
            }
        }
    }
}
'''

engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

简单总结一下：

| 弹出方法    | 弹出位置                 | 用途                                     |
| ----------- | ------------------------ | ---------------------------------------- |
| `open`方法  | 创建时定义的坐标         | 固定位置弹出菜单                         |
| `popup`方法 | 鼠标位置或者传入指定坐标 | 鼠标处弹出右键菜单或者菜单弹出位置不固定 |

除了菜单的弹出方法，要说对菜单而言最重要的，就是如何构建菜单。

上面的示例直观地展示了菜单的基本结构，就和一般QML的结构一样，都是树形结构，最终显示出来的菜单层级也和代码一致。

不过，对于菜单的内容而言，并不局限于`MenuItem`类，还有其他类型。

`MenuSeparator`类，表示分隔线，用于分隔某些功能差别较大的菜单内容，使其看起来与其他内容之间有较为明显的分界。

`Action`类，表示动作。动作不是可见的控件，但将其放在菜单中时，菜单控件会根据动作生成相应的菜单项。动作的具体用法之后会单独介绍，这里可以将其等同于`MenuItem`类。

`Menu`类，表示子菜单。没错，如果将一个普通菜单当作菜单内容的话，这个菜单内容就会变成可以弹出二级菜单的子菜单。需要注意的是，`Menu`类的`title`属性表示菜单标题，一般情况下不会显示；但菜单作为子菜单显示时，标题则会显示为上级菜单中对应该子菜单的菜单项。

示例如下：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Fusion

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'

    Button {
        id: 'button'
        text: '打开菜单'
        anchors.centerIn: parent
        onClicked: menu.open()
        Menu {
            id: 'menu'
            y: 50
            width: 100
            MenuItem {
                text: '菜单项'
            }
            MenuSeparator {}
            Action {
                text: '动作'
            }
            Menu {
                title: '子菜单'
                width: 100
                MenuItem {                    
                    text: '子菜单项'
                }
            }
        }
    }
}
'''

engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_73.1_2](pyside6_pro.assets/2027_73.1_2.png)

构建菜单通常会使用`MenuItem`类——菜单项作为菜单内容，这里也顺便说一下如何定义菜单项的文本以及点击之后的操作。

`MenuItem`类继承自`AbstractButton`控件，本质上和按钮类似，因此，其`text`属性表示显示的文本，点击之后的操作则要通过连接信号实现：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Fusion

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'

    Button {
        id: 'button'
        text: '打开菜单'
        anchors.centerIn: parent
        onClicked: menu.open()
        Menu {
            id: 'menu'
            y: 50
            width: 100
            MenuItem {
                text: '退出程序'
                onClicked: Qt.quit()
            }
        }
    }
}
'''

engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

### 73.2 `ContextMenu`类——右键菜单

相关文档：https://doc.qt.io/qt-6/zh/qml-qtquick-controls-contextmenu.html

虽然上一节介绍普通菜单的弹出方法时，表明`popup`方法可用于在鼠标处弹出右键菜单，但在实际开发中，使用右键菜单并不需要这么麻烦，只需为`ContextMenu`类的类属性——`menu`属性定义菜单，即可让其通过右键弹出：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Fusion

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'

    Button {
        id: 'button'
        text: '右键打开菜单'
        anchors.centerIn: parent
        ContextMenu.menu: Menu {
            width: 100
            MenuItem {
                text: '菜单项'
            }
        }
    }
}
'''

engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_73.2_1](pyside6_pro.assets/2027_73.2_1.png)

### 73.3 `MenuBar`类——下拉菜单

相关文档：https://doc.qt.io/qt-6/zh/qml-qtquick-controls-menubar.html

虽然可以巧妙设置菜单弹出的位置，模拟下拉菜单的效果：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Fusion

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'

    Button {
        id: 'button'
        text: '模拟下拉菜单'
        anchors.centerIn: parent
        onClicked: menu.open()
        Menu {
            id: 'menu'
            y: button.height
            width: 100
            MenuItem {
                text: '菜单项'
            }
        }
    }
}
'''

engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_73.3_1](pyside6_pro.assets/2027_73.3_1.png)

但是，使用`MenuBar`类的话，不仅代码更简单（无需额外写弹出菜单的代码），视觉效果和交互效果还更好：

```python
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

app = QGuiApplication()

qml_string = '''
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Fusion

Window {
    id: 'w'
    visible: true
    title: '易森-PySide6'
    width: 400
    height: 300
    color: 'green'

    MenuBar {
        anchors.centerIn: parent
        Menu {
            title: '下拉菜单1'
            width: 100
            MenuItem {
                text: '菜单项'
            }
        }
        Menu {
            title: '下拉菜单2'
            width: 100
            MenuItem {
                text: '菜单项'
            }
        }
    }
}
'''

engine = QQmlApplicationEngine()
engine.loadData(qml_string.encode('utf-8'))

# 检查QML字符串是否有错误
from PySide6.QtQml import QQmlComponent
import sys
comp = QQmlComponent(engine)
comp.setData(qml_string.encode(),'')
if comp.isError():
    sys.exit()

app.exec()
```

![2027_73.3_2](pyside6_pro.assets/2027_73.3_2.png)

## 7x 自定义QML控件（QtQuick控件）（更新中）



自定义QML控件（QtQuick控件）。



自定义现有控件，创建新的控件。







## 7x QML控件——自定义主题（更新中）

相关文档：https://doc.qt.io/qt-6/zh/qtquickcontrols-customize.html





## 7x 调色盘（待定）（更新中）

相关文档：https://doc.qt.io/qtforpython-6/PySide6/QtGui/QPalette.html









## 7x 自定义QWidgets控件（更新中）



自定义QWidgets控件。







## 7x 控件故事——故事的标题（更新中）

相关文档：



以故事的形式介绍控件的相关用法，主要介绍思路和实际代码，通过营造悬念吸引读者兴趣。



```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget
)

app = QApplication()
window = QWidget(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)



window.show()
app.exec()
```









## 7x 控件故事——故事的标题（更新中）

相关文档：



以故事的形式介绍控件的相关用法，主要介绍思路和实际代码，通过营造悬念吸引读者兴趣。



```python
from PySide6.QtWidgets import (
    QApplication,
    QWidget
)

app = QApplication()
window = QWidget(
    windowTitle='易森-PySide6',
)
window.resize(400, 300)



window.show()
app.exec()
```







## x 创作灵感（非正式内容）

灵感来源（官方）：

- `QtWidgets`模块：https://doc.qt.io/qtforpython-6/overviews/qtwidgets-widget-classes.html
- `QtGui`模块：https://doc.qt.io/qtforpython-6/overviews/qtwidgets-widget-classes.html#widgets-classes
- `QtCore`模块：https://doc.qt.io/qtforpython-6/PySide6/QtCore/index.html#list-of-classes-by-function

模块一览表（Qt 6.10.x）：

| 模块名                 | 主要用途                         | 文档链接                                                     |
| ---------------------- | -------------------------------- | ------------------------------------------------------------ |
| `Qt3DAnimation`        | 处理3D动画                       | https://doc.qt.io/qtforpython-6/PySide6/Qt3DAnimation/index.html#module-PySide6.Qt3DAnimation |
| `Qt3DCore`             | 3D相关的基础功能                 | https://doc.qt.io/qtforpython-6/PySide6/Qt3DCore/index.html#module-PySide6.Qt3DCore |
| `Qt3DExtras`           | 3D相关的额外功能                 | https://doc.qt.io/qtforpython-6/PySide6/Qt3DExtras/index.html#module-PySide6.Qt3DExtras |
| `Qt3DInput`            | 3D相关的输入功能                 | https://doc.qt.io/qtforpython-6/PySide6/Qt3DInput/index.html#module-PySide6.Qt3DInput |
| `Qt3DLogic`            | 3D相关的逻辑功能                 | https://doc.qt.io/qtforpython-6/PySide6/Qt3DLogic/index.html#module-PySide6.Qt3DLogic |
| `Qt3DRender`           | 渲染3D模型                       | https://doc.qt.io/qtforpython-6/PySide6/Qt3DRender/index.html#module-PySide6.Qt3DRender |
| `QtAsyncio`            | 相当于Qt版asyncio框架            | https://doc.qt.io/qtforpython-6/PySide6/QtAsyncio/index.html#module-PySide6.QtAsyncio |
| `QtBluetooth`          | 操作蓝牙设备                     | https://doc.qt.io/qtforpython-6/PySide6/QtBluetooth/index.html#module-PySide6.QtBluetooth |
| `QtConcurrent`         | 并行编程相关的功能               | https://doc.qt.io/qtforpython-6/PySide6/QtConcurrent/index.html#module-PySide6.QtConcurrent |
| `QtCore`               | Qt相关的基础功能                 | https://doc.qt.io/qtforpython-6/PySide6/QtCore/index.html#module-PySide6.QtCore |
| `QtDBus`               | D-Bus相关的功能                  | https://doc.qt.io/qtforpython-6/PySide6/QtDBus/index.html#module-PySide6.QtDBus |
| `QtDesigner`           | 可视化设计工具                   | https://doc.qt.io/qtforpython-6/PySide6/QtDesigner/index.html#module-PySide6.QtDesigner |
| `QtGraphs`             | 二维、三维图表                   | https://doc.qt.io/qtforpython-6/PySide6/QtGraphs/index.html#module-PySide6.QtGraphs |
| `QtGraphsWidgets`      | 三维图表                         | https://doc.qt.io/qtforpython-6/PySide6/QtGraphsWidgets/index.html#module-PySide6.QtGraphsWidgets |
| `QtGui`                | GUI相关的基础功能                | https://doc.qt.io/qtforpython-6/PySide6/QtGui/index.html#module-PySide6.QtGui |
| `QtHelp`               | 集成在线文档                     | https://doc.qt.io/qtforpython-6/PySide6/QtHelp/index.html#module-PySide6.QtHelp |
| `QtHttpServer`         | 创建HTTP服务器                   | https://doc.qt.io/qtforpython-6/PySide6/QtHttpServer/index.html#module-PySide6.QtHttpServer |
| `QtLocation`           | 定位、地图相关功能               | https://doc.qt.io/qtforpython-6/PySide6/QtLocation/index.html#module-PySide6.QtLocation |
| `QtMultimedia`         | 处理多媒体文件                   | https://doc.qt.io/qtforpython-6/PySide6/QtMultimedia/index.html#module-PySide6.QtMultimedia |
| `QtMultimediaWidgets`  | 处理多媒体文件的额外功能         | https://doc.qt.io/qtforpython-6/PySide6/QtMultimediaWidgets/index.html#module-PySide6.QtMultimediaWidgets |
| `QtNetwork`            | 网络功能                         | https://doc.qt.io/qtforpython-6/PySide6/QtNetwork/index.html#module-PySide6.QtNetwork |
| `QtNetworkAuth`        | 网络授权                         | https://doc.qt.io/qtforpython-6/PySide6/QtNetworkAuth/index.html#module-PySide6.QtNetworkAuth |
| `QtNfc`                | 操作NFC设备                      | https://doc.qt.io/qtforpython-6/PySide6/QtNfc/index.html#module-PySide6.QtNfc |
| `QtOpenGL`             | 与OpenGL库交互                   | https://doc.qt.io/qtforpython-6/PySide6/QtOpenGL/index.html#module-PySide6.QtOpenGL |
| `QtOpenGLWidgets`      | 显示OpenGL内容的控件             | https://doc.qt.io/qtforpython-6/PySide6/QtOpenGLWidgets/index.html#module-PySide6.QtOpenGLWidgets |
| `QtPdf`                | 处理PDF文件                      | https://doc.qt.io/qtforpython-6/PySide6/QtPdf/index.html#module-PySide6.QtPdf |
| `QtPdfWidgets`         | 显示PDF文件的控件                | https://doc.qt.io/qtforpython-6/PySide6/QtPdfWidgets/index.html#module-PySide6.QtPdfWidgets |
| `QtPositioning`        | 实时定位                         | https://doc.qt.io/qtforpython-6/PySide6/QtPositioning/index.html#module-PySide6.QtPositioning |
| `QtPrintSupport`       | 打印文件相关的功能               | https://doc.qt.io/qtforpython-6/PySide6/QtPrintSupport/index.html#module-PySide6.QtPrintSupport |
| `QtQml`                | 处理QML文件                      | https://doc.qt.io/qtforpython-6/PySide6/QtQml/index.html#module-PySide6.QtQml |
| `QtQuick`              | QtQuick程序的基础功能            | https://doc.qt.io/qtforpython-6/PySide6/QtQuick/index.html#module-PySide6.QtQuick |
| `QtQuick3D`            | 在QtQuick程序中显示3D内容        | https://doc.qt.io/qtforpython-6/PySide6/QtQuick3D/index.html#module-PySide6.QtQuick3D |
| `QtQuickControls2`     | QtQuick程序的配套控件            | https://doc.qt.io/qtforpython-6/PySide6/QtQuickControls2/index.html#module-PySide6.QtQuickControls2 |
| `QtQuickTest`          | QtQuick程序的测试框架            | https://doc.qt.io/qtforpython-6/PySide6/QtQuickTest/index.html#module-PySide6.QtQuickTest |
| `QtQuickWidgets`       | 在QtWidgets程序中显示QtQuick控件 | https://doc.qt.io/qtforpython-6/PySide6/QtQuickWidgets/index.html#module-PySide6.QtQuickWidgets |
| `QtRemoteObjects`      | 提供进程间通信使用的对象         | https://doc.qt.io/qtforpython-6/PySide6/QtRemoteObjects/index.html#module-PySide6.QtRemoteObjects |
| `QtScxml`              | 从SCXML文件创建状态机            | https://doc.qt.io/qtforpython-6/PySide6/QtScxml/index.html#module-PySide6.QtScxml https://www.w3.org/TR/scxml/ |
| `QtSensors`            | 操作传感器硬件                   | https://doc.qt.io/qtforpython-6/PySide6/QtSensors/index.html#module-PySide6.QtSensors |
| `QtSerialBus`          | 串行总线相关功能                 | https://doc.qt.io/qtforpython-6/PySide6/QtSerialBus/index.html#module-PySide6.QtSerialBus |
| `QtSerialPort`         | 串口通讯相关功能                 | https://doc.qt.io/qtforpython-6/PySide6/QtSerialPort/index.html#module-PySide6.QtSerialPort |
| `QtSpatialAudio`       | 空间音频相关功能                 | https://doc.qt.io/qtforpython-6/PySide6/QtSpatialAudio/index.html#module-PySide6.QtSpatialAudio |
| `QtSql`                | SQL、数据库相关功能              | https://doc.qt.io/qtforpython-6/PySide6/QtSql/index.html#module-PySide6.QtSql |
| `QtStateMachine`       | 状态机相关功能                   | https://doc.qt.io/qtforpython-6/PySide6/QtStateMachine/index.html#module-PySide6.QtStateMachine |
| `QtSvg`                | 处理SVG文件                      | https://doc.qt.io/qtforpython-6/PySide6/QtSvg/index.html#module-PySide6.QtSvg |
| `QtSvgWidgets`         | 显示SVG文件的控件                | https://doc.qt.io/qtforpython-6/PySide6/QtSvgWidgets/index.html#module-PySide6.QtSvgWidgets |
| `QtTest`               | GUI测试和基准测试                | https://doc.qt.io/qtforpython-6/PySide6/QtTest/index.html#module-PySide6.QtTest |
| `QtTextToSpeech`       | 文本转语音                       | https://doc.qt.io/qtforpython-6/PySide6/QtTextToSpeech/index.html#module-PySide6.QtTextToSpeech |
| `QtUiTools`            | 加载UI文件                       | https://doc.qt.io/qtforpython-6/PySide6/QtUiTools/index.html#module-PySide6.QtUiTools |
| `PySide6.QtWebChannel` | 服务器、客户端之间的点对点通讯   | https://doc.qt.io/qtforpython-6/PySide6/QtWebChannel/index.html#module-PySide6.QtWebChannel |
| `QtWebEngineCore`      | WebEngine的基础功能              | https://doc.qt.io/qtforpython-6/PySide6/QtWebEngineCore/index.html#module-PySide6.QtWebEngineCore |
| `QtWebEngineQuick`     | 在QtQuick程序中嵌入WebEngine     | https://doc.qt.io/qtforpython-6/PySide6/QtWebEngineQuick/index.html#module-PySide6.QtWebEngineQuick |
| `QtWebEngineWidgets`   | 在QtWidgets程序中嵌入WebEngine   | https://doc.qt.io/qtforpython-6/PySide6/QtWebEngineWidgets/index.html#module-PySide6.QtWebEngineWidgets |
| `QtWebSockets`         | 处理WebSocket协议                | https://doc.qt.io/qtforpython-6/PySide6/QtWebSockets/index.html#module-PySide6.QtWebSockets |
| `QtWebView`            | 显示网页内容                     | https://doc.qt.io/qtforpython-6/PySide6/QtWebView/index.html#module-PySide6.QtWebView |
| `QtWidgets`            | QtWidgets程序的基础功能          | https://doc.qt.io/qtforpython-6/PySide6/QtWidgets/index.html#module-PySide6.QtWidgets |
| `QtXml`                | 处理XML文件                      | https://doc.qt.io/qtforpython-6/PySide6/QtXml/index.html#module-PySide6.QtXml |

