支持不同系统语言下的文本替换

### 一、新建多个语言支持

**1. `PROJECT -> Info -> Localization -> 点击 +` 新建语言支持**
![Localizations](https://upload-images.jianshu.io/upload_images/1929662-c0125579df6bea5d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![Click 'Finish' Button](https://upload-images.jianshu.io/upload_images/1929662-d0615cdbfbd3ada1.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

**2. `Command + N` 新建 Strings File**

![Strings File](https://upload-images.jianshu.io/upload_images/1929662-a62c67ff4bc66366.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

这里对 **Strings File** 有命名要求
 - App 内文本替换，**Strings File** 的名字为 **Localizable.strings**
- App info.plist 字段替换，例如 App 名字替换，Strings File 的名字为 **InfoPlist.strings**

**3. 新建完 .strings 文件后，点击右边的选项卡，点击 Localize...**
![Localization](https://upload-images.jianshu.io/upload_images/1929662-d8cc39bde0ad94c8.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![Localize](https://upload-images.jianshu.io/upload_images/1929662-c9e52d0e0759cea4.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

**4. 勾选支持的语言**
![Choose](https://upload-images.jianshu.io/upload_images/1929662-ba029d4f4b877393.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### 二、App 名称替换

**1. 新建一个名为 InfoPlist.strings 的文件（如果是其他名字无法生效）**

![InfoPlist.strings](https://upload-images.jianshu.io/upload_images/1929662-e54310991c819022.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

**2. 分别在不同语言文件中，添加分别对应 CFBundleName 的文本**

![Chinese](https://upload-images.jianshu.io/upload_images/1929662-74eef5e192855958.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![English](https://upload-images.jianshu.io/upload_images/1929662-36a1fa18b323d63f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### 二、APP 中的文本替换

**1. 新建一个名为 Localizable.strings 的文件（如果是其他名字无法生效）**

**2. 分别在不同语言文件中，添加分别对应所需的文本**
![image.png](https://upload-images.jianshu.io/upload_images/1929662-a2320a2bf6896922.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


**3. 在上例子中在简体中文的 .strings 中将 'Test' 替换为 '测试'**

**4. 对于多行字符串，我们在代码中会使用 `""" ` 表示多行字符串**

```Objective-C
/// 在源代码中使用多行字符串显示

"""
123
123
"""

/// 在 ***.strings 中

"123
123"

```

**5. 分别在不同语言的 .strings 的中添加不同语言环境下的文本**

**6. 最后在代码中对 Test 进行国际化处理**

`let testString =  NSLocalizedString("Test", comment: "")`



