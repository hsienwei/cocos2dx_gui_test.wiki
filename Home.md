本篇資料基本上來自以下連結:
[cocos2dx 3.3 + QT5.3制作游戏编辑器](http://www.cnblogs.com/marisa/p/4141862.html)    
這裡主要寫出嘗試的過程    

由於個人使用的是express版無法使用qt的工具，所以產生vc專案是使用qmake來生成    
### 1. 先用qtCreator建立一個qt專案    
###2. 由於專案中需要使用opengl  開啟.pro檔, 作以下修改    

    QT       += core gui opengl    

參考:[[提问]错误:LNK2019: 无法解析的外部符号](http://www.qtcn.org/bbs/read-htm-tid-48984-fpage-44.html)   
###3. 再用以下指令建立vc專案    

    qmake -r -spec win32-msvc2013 -tp vc    

參考:[[原]QMake 生成VS2013的工程文件](http://m.blog.csdn.net/blog/yjz1409276/40867307)    
  
###4. 參考cocos2d-x專案屬性###
這裡基本上同[cocos2dx 3.3 + QT5.3制作游戏编辑器](http://www.cnblogs.com/marisa/p/4141862.html)的部分實作即可

    $(EngineRoot)cocos\audio\include    
    $(EngineRoot)external    
    $(EngineRoot)external\chipmunk\include\chipmunk    
    $(EngineRoot)extensions    
    $(ProjectDir)..\..\Classes    
    $(_COCOS_HEADER_WIN32_BEGIN)    
    $(_COCOS_HEADER_WIN32_END)    
    $(EngineRoot)cocos\editor-support    
    $(EngineRoot)cocos    
    $(EngineRoot)cocos\platform    
    $(EngineRoot)cocos\platform\desktop    
    $(EngineRoot)external\glfw3\include\win32    
    $(EngineRoot)external\win32-specific\gles\include\OGLES    
    
    _DEBUG    
    _USE_MATH_DEFINES    
    GL_GLEXT_PROTOTYPES    
    CC_ENABLE_CHIPMUNK_INTEGRATION=1    
    COCOS2D_DEBUG=1    
    _CRT_SECURE_NO_WARNINGS    
    _SCL_SECURE_NO_WARNINGS    
    _VARIADIC_MAX=10    
    _USING_V110_SDK71_    
    _UNICODE    
    UNICODE    
    
    $(_COCOS_LIB_PATH_WIN32_BEGIN)    
    $(_COCOS_LIB_PATH_WIN32_END)    
    $(SolutionDir)$(Configuration).win32\    
    
    
    $(_COCOS_LIB_WIN32_BEGIN)    
    $(_COCOS_LIB_WIN32_END)    
    opengl32.lib..    
    glew32.lib    
    libzlib.lib    
    libpng.lib    
    libjpeg.lib    
    libtiff.lib    
    libwebp.lib    
    libiconv.lib    
    glfw3.lib    
    freetype250.lib    
    winmm.lib    
    ws2_32.lib    
    libchipmunk.lib    
    libbox2d.lib    
    libSpine.lib    
    kernel32.lib    
    user32.lib..    
    gdi32.lib..    
    winspool.lib    
    comdlg32.lib    
    advapi32.lib    
    shell32.lib..    
    ole32.lib    
    oleaut32.lib    
    uuid.lib    
    odbc32.lib    
    odbccp32.lib    


    if not exist "$(OutDir)" mkdir "$(OutDir)"    
    xcopy /Y /Q "$(EngineRoot)external\websockets\prebuilt\win32\*.*" "$(OutDir)"    


    
[在VS2008中使用Qt编程之信号与槽](http://liangbing8612.blog.51cto.com/2633208/596269)    

[不使用 qmake 建置 Qt Designer 產生的程式：手動建置](https://kheresy.wordpress.com/2010/09/10/%E4%B8%8D%E4%BD%BF%E7%94%A8-qmake-%E5%BB%BA%E7%BD%AE-qt-designer-%E7%94%A2%E7%94%9F%E7%9A%84%E7%A8%8B%E5%BC%8F%EF%BC%9A%E6%89%8B%E5%8B%95%E5%BB%BA%E7%BD%AE/)    

錯誤	1146	error LNK1120: 6 個無法解析的外部符號	D:\SimpleProject34\proj.qt2\untitled\Debug.win32\\untitled.exe	untitled
錯誤	1142	error LNK2001: 無法解析的外部符號 "public: virtual int __thiscall cocos2d::CCQApplication::qt_metacall(enum QMetaObject::Call,int,void * *)" (?qt_metacall@CCQApplication@cocos2d@@UAEHW4Call@QMetaObject@@HPAPAX@Z)	D:\SimpleProject34\proj.qt2\untitled\CCQApplication.obj	untitled
錯誤	1145	error LNK2001: 無法解析的外部符號 "public: virtual int __thiscall cocos2d::CCQGLWidget::qt_metacall(enum QMetaObject::Call,int,void * *)" (?qt_metacall@CCQGLWidget@cocos2d@@UAEHW4Call@QMetaObject@@HPAPAX@Z)	D:\SimpleProject34\proj.qt2\untitled\CCQGLWidget.obj	untitled
錯誤	1140	error LNK2001: 無法解析的外部符號 "public: virtual struct QMetaObject const * __thiscall cocos2d::CCQApplication::metaObject(void)const " (?metaObject@CCQApplication@cocos2d@@UBEPBUQMetaObject@@XZ)	D:\SimpleProject34\proj.qt2\untitled\CCQApplication.obj	untitled
錯誤	1143	error LNK2001: 無法解析的外部符號 "public: virtual struct QMetaObject const * __thiscall cocos2d::CCQGLWidget::metaObject(void)const " (?metaObject@CCQGLWidget@cocos2d@@UBEPBUQMetaObject@@XZ)	D:\SimpleProject34\proj.qt2\untitled\CCQGLWidget.obj	untitled
錯誤	1141	error LNK2001: 無法解析的外部符號 "public: virtual void * __thiscall cocos2d::CCQApplication::qt_metacast(char const *)" (?qt_metacast@CCQApplication@cocos2d@@UAEPAXPBD@Z)	D:\SimpleProject34\proj.qt2\untitled\CCQApplication.obj	untitled
錯誤	1144	error LNK2001: 無法解析的外部符號 "public: virtual void * __thiscall cocos2d::CCQGLWidget::qt_metacast(char const *)" (?qt_metacast@CCQGLWidget@cocos2d@@UAEPAXPBD@Z)	D:\SimpleProject34\proj.qt2\untitled\CCQGLWidget.obj	untitled

> moc CCQApplication.h -o moc_CCQApplication.cpp    
> moc CCQGLWidget.h -o moc_CCQGLWidget.cpp    

產出檔案需要添加NS_CC_BEGIN  NS_CC_END

---
###6. log當機問題    
塞個假的給他    
> HWND CCQGLView::getWin32Window()    
> {    
> 	static HWND dummyHWND = ::CreateWindowA("STATIC", "dummy", WS_DISABLED, 0, 0, 100, 100, NULL, NULL, NULL, NULL);    
> 	::SetWindowTextA(dummyHWND, "Dummy Window!");    
> 	return dummyHWND;    
> }     
    
---
###7.
0xC0000005: Access violation reading location    
http://mfctips.com/2012/10/29/cfiledialogdomodal-causes-access-violation/    
https://support.microsoft.com/en-us/kb/2718841    
修正檔