Android应用的内容分享,官方提供training课程包含三个专题:①通过Intent分享简单数据或有限字符串.②通过FileProvider分享整个文件.③通过NFC协议在设备间分享文件.详细参考[构建应用的内容分享](https://developer.android.com/reference/android/support/v4/content/FileProvider.html)

Plaid应用使用了FileProvider, 以下结合官方两个文档[FileProvider](https://developer.android.com/reference/android/support/v4/content/FileProvider.html)和[安全文件分享](https://developer.android.com/training/secure-file-sharing/index.html),谈谈FileProvider在Plaid中的使用.

FileProvider是安卓官方出品的兼容库support-v4的一个类,派生自ContentProvider,一个应用通过它为文件生成形如content://的URI(不是我们以前常用file:///的uri), 然后使用这个安全的uri进行分享内容. content://使文件发送者可以通过临时授权读或写,通过Intent.setFlag(),直到指定接收app的Activity或Service激活运行,被认为比file:///安全(file:///要控制权限必须通过修改底层文件的权限,对所有应用都一样,文件权限在下次再修改前一直保持,所以基本被认为没有安全性可言).

FileProvider涉及到文件提供者和文件接收者两个app, 和以下几个点

①定义一个FileProvider

②指定可用的文件

③获得一个文件的content URI

④临时授权给URI

⑤为其他应用提供content URI